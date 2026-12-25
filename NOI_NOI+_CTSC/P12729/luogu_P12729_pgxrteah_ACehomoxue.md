首先对于找合法序列是简单的，将 `(` 换为 $1$ 将 `)` 换为 $-1$，那么对于区间 $(l, r]$ 合法的条件有 $sum_l = sum_r$ 且 $\forall i \in (l, r]$ 有 $sum_i \le sum_l$。现在我们考虑要为两个的字串，我们建出广义 sam，对于节点 $i$ 在 $A$ 和 $B$ 中都出现过，那么我们记其在 $A$ 中出现的位置 $pos_i$，由于这个节点存了一个后缀，那么当 $r = pos_i$ 时，显然有 $l \in [r - len_i, r)$，那么我们直接二分找最远的符合条件的 $l$ 即可。做完了。 

:::success[code]

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int int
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
	t = rd();
	while(t--) ACehomoxue();
	AK;
}
const int mod = 998244353, maxn = 2 * 1e6 + 18, maxk = 25;

int n, m, a[maxn], Log[maxn], nxt[maxn][maxk], ans = 0;
il int get(int l, int r) {
    int k = Log[r - l + 1];
    return min(nxt[l][k], nxt[r - (1 << k) + 1][k]);
}
vector <int> pos[maxn];
string aa, bb;

int tot = 0, from = 0, to = 0;
struct state {
    int link, len, pos;
    bool has1, has2;
    map <int, int> ch;
    void clr() { has1 = false, has2 = false; link = len = 0; ch.clear(); }
} s[maxn * 2];
vector <int> vec[maxn];
int ask[maxn];
void init() { for(; tot + 1; tot--) s[tot].clr(), vec[tot].clear(); tot = 0, from = 0, to = 0; s[0].link = -1; }
void insert(char c, int type, int id) {
    int i;
    if(c == '(') i = 0;
    else if(c == ')') i = 1;
    else i = 2;
    to = ++tot;
    s[to].pos = id;
    s[to].len = s[from].len + 1;
    int q = 0, clone = 0;
    for(int p = from; p != -1; p = s[p].link) {
        if(q) {
            if(s[p].ch[i] == q) { s[p].ch[i] = clone; continue; }
            else break;
        }
        if(!s[p].ch[i]) { s[p].ch[i] = to; continue; }
        q = s[p].ch[i];
        if(s[p].len + 1 == s[q].len) { s[to].link = q; break; }
        clone = ++tot;
        s[clone] = s[q];
        s[clone].len = s[p].len + 1;
        s[to].link = s[q].link = clone;
        s[p].ch[i] = clone;
    }
    from = to;
    if(type == 1) s[to].has1 = true;
    if(type == 2) s[to].has2 = true;
}
void dfs(int x) {
    for(int to : vec[x]) {
        dfs(to);
        s[x].has1 |= s[to].has1;
        s[x].has2 |= s[to].has2;
    }
}
void solve() {
    for(int i = 0; i <= tot; i++) {
        if(s[i].link != i) {
            vec[s[i].link].push_back(i);
        }
    }
    dfs(0);
    for(int p = 1; p <= tot; p++) {
        if(!s[p].has1 || !s[p].has2) continue;
        int i = s[p].pos, len = s[p].len;
        ask[i] = max(ask[i], len);
    }
}

void ACehomoxue() {
	init(), ans = 0;
    cin >> aa >> bb;
    n = aa.length(), m = bb.length();
    Log[0] = -1;
    nxt[0][0] = 1e6;
    for(int i = 1; i <= n; i++) {
        Log[i] = Log[i / 2] + 1;
        if(aa[i - 1] == '(') a[i] = 1;
        else a[i] = -1;
        nxt[i][0] = nxt[i - 1][0] + a[i];
    }
    for(int k = 1; k < maxk; k++) {
        for(int i = 0; i + (1 << k) <= n + 1; i++) {
            nxt[i][k] = min(nxt[i][k - 1], nxt[i + (1 << k - 1)][k - 1]);
        }
    }
    for(int i = 1; i <= n; i++) insert(aa[i - 1], 1, i);
    insert('+', 0, 0);
    for(int i = 1; i <= m; i++) insert(bb[i - 1], 2, i);
    solve();
    pos[nxt[0][0]].push_back(0);
    for(int i = 1, sum, l, r; i <= n; i++) {
        sum = nxt[i][0];
        r = pos[sum].size() - 1, l = lower_bound(pos[sum].begin(), pos[sum].end(), i - ask[i]) - pos[sum].begin();
        ask[i] = 0;
        while(l <= r) {
            int mid = l + r >> 1, p = pos[sum][mid];
            if(get(p, i) >= sum) {
                ans = max(ans, i - p);
                r = mid - 1;
            } else l = mid + 1;
        }
        pos[sum].push_back(i);
    }
    for(int i = 0; i <= n; i++) pos[nxt[i][0]].clear();
    cout << ans;
    el;
}
```

:::
