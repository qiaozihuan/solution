考虑序列合法的充要条件，手玩一下不难发现是选到的序列中每个点都在至少一对逆序对中。先考虑对于 $b_i \ge 0$ 的 $i$，如果存在另一个 $b_j \ge 0$ 的 $j$ 可以和 $i$ 形成逆序对，即 $i < j \land a_i > a_j$ 或 $i > j \land a_i < a_j$，那么将 $i$ 选上一定是优的。这一部分对答案的贡献是固定的，记为 $sum$。

然后考虑剩下的点，第一类为 $b_i \ge 0$ 的点但无法与其他 $b_i \ge 0$ 的点匹配成逆序对，将他们从左到右下标记为 $(p_1, p_2, \dots, p_m)$，$a$ 的值记为 $(t_1, t_2, \dots, t_m)$，不难发现 $t$ 单调不降，因为显然如果 $t$ 内存在逆序对他们就可以互相匹配了。那么 $t$ 中的点就只能与 $b_i < 0$ 的 $i$ 进行匹配。我们预处理所有 $b_i < 0$ 的点，对于每个 $i$ 不难发现 $p$ 中能和他们匹配的点是一个区间，可以二分求。

考虑求出这一部分匹配的最大贡献，可以 dp，设 $dp_i$ 表示从 $p_1$ 考虑到 $p_i$ 能匹配到的最大贡献。考虑转移，首先对于 $p_i$ 不匹配，有贡献 $dp_{i - 1}$。对于一个 $b_i < 0$ 的点，假设他们能与 $[l, r]$ 的点匹配，那么这一部分的贡献就应为：

$$
\max_{k = l} ^ {r} dp_{k - 1} + b_i + s_r - s_{k - 1} 
$$

这里记 $s_i = \sum_{k = 1} ^ i t_k$。那么 $dp_i$ 就应为 $dp_{i - 1}$ 和上述转移的最大值。直接做是 $O(n ^ 2)$，使用树状数组或线段树优化做到 $O(n \log n)$。

计算答案就是把两部分贡献加起来，为 $sum + dp_m$。做完了。

:::success[code]

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int ll
#define ll long long
#define usd unsigned
#define el putchar('\n')
#define lowbit(x) (x & (-x))
#define AC return 
#define AK return 0
#define YS cout << "YES"
#define NO cout << "NO"
#define Ys cout << "Yes"
#define No cout << "No"
#define ys cout << "yes"
#define no cout << "no"
#define ls(i) ch[i][0]
#define rs(i) ch[i][1]
#define debug(num) cerr << #num << ' ' << num << '\n'
#define void inline void
#define il inline
#define Mod(x) (((x) % mod + mod) % mod)
#define pii pair <int, int>
#define pll pair <ll, ll>
il char gc() { char c; while((c = getchar()) <= ' ') ; return c; }
il int rd() {
	char c; int x, f = 1;
	while(!isdigit(c = getchar())) if(c == '-') f *= -1;
	x = c ^ 48;
	while(isdigit(c = getchar())) x = (x << 3) + (x << 1) + (c ^ 48);
	return x * f;
}
void ACehomoxue();
signed main() {
	srand(time(0));
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	int t = 1;
	rd(), t = rd();
	while(t--) ACehomoxue();
	AK;
}
const int mod = 998244353, maxn = 1e6 + 18;

int n, m, a[maxn], b[maxn], sum = 0, dp[maxn], s[maxn], t[maxn], p[maxn];
bool vis[maxn];
vector <pii> upd[maxn]; 
class BIT {
    int c[maxn];
public:
    void clr() { for(int i = 0; i <= n + 1; i++) c[i] = -1e18; }
    void modify(int i, int x) { for(i = n - i + 1; i < maxn; i += lowbit(i)) c[i] = max(c[i], x); }
    il int query(int i) { int res = -1e18; for(i = n - i + 1; i; i -= lowbit(i)) res = max(res, c[i]); return res; }
} ds;

void ACehomoxue() {
    n = rd(), sum = m = 0, ds.clr();
    for(int i = 1; i <= n + 1; i++) dp[i] = s[i] = t[i] = vis[i] = 0, upd[i].clear();
    for(int i = 1; i <= n; i++) a[i] = rd();
    for(int i = 1; i <= n; i++) b[i] = rd();
    for(int i = 1, mx = 0; i <= n; i++) {
        if(b[i] < 0) continue;
        if(a[i] < mx) sum += b[i], vis[i] = true;
        mx = max(mx, a[i]);
    }
    for(int i = n, mn = 1e18; i; i--) {
        if(b[i] < 0) continue;
        if(a[i] > mn && !vis[i]) sum += b[i], vis[i] = true;
        mn = min(mn, a[i]);
    }
    for(int i = 1; i <= n; i++) {
        if(b[i] >= 0) {
            if(!vis[i]) t[++m] = a[i], s[m] = s[m - 1] + b[i];
            continue;
        }
        p[i] = m;
    }
    for(int i = 1, l, r; i <= n; i++) {
        if(b[i] >= 0) continue;
        l = upper_bound(t + 1, t + m + 1, a[i]) - t, r = p[i];
        if(l > r) l = p[i] + 1, r = lower_bound(t + 1, t + m + 1, a[i]) - t - 1;
        if(l <= r) upd[r].push_back({l, b[i]});
    }
    dp[0] = 0, ds.modify(0, 0);
    for(int i = 1; i <= m; i++) {
        dp[i] = dp[i - 1];
        for(auto [l, x] : upd[i]) dp[i] = max(dp[i], ds.query(l - 1) + x + s[i]);
        ds.modify(i, dp[i] - s[i]);
    }
    cout << sum + dp[m];
    el;
}
```

:::
