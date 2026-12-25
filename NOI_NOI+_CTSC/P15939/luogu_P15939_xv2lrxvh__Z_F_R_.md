我已经不会签子了。

将甜的团子表示为 $1$，辣的团子表示为 $-1$。那么区间合法的条件是和不小于 $k$。

于是暴力是容易的，每次相当于将当前的和加上一个数，与 $0$ 取 $\max$ 后除以 $k$ 加到答案里。

多组询问怎么办？考虑某次 $s = 0$ 的时刻，这个时候一定在一段 $-1$ 的段的开头。

如果我们处理出 $f_l$ 表示跳到的段，就可以倍增回答了。

考虑 $f_l$ 即为最左的 $-1$ 段 $t$ 满足，$(s_{t - 1} - s_{l - 1}) \bmod k \le a_t$。

从左到右扫描，那么一个 $t$ 能贡献到的是模 $k$ 意义下的一段区间，所以可以直接用 `std::set` 实现删除操作。

```cpp
// Think TWICE, code ONCE
#include <bits/stdc++.h>
#define ll long long
using namespace std;
inline ll Read() {
    int sig = 1; ll num = 0; char c = getchar();
    while(!isdigit(c)) { if(c == '-') sig = -1; c = getchar(); }
    while(isdigit(c)) num = (num << 3) + (num << 1) + (c ^ 48), c = getchar();
    return num * sig;
}
void Write(ll x) {
    if(x < 0) putchar('-'), x = -x;
    if(x > 9) Write(x / 10);
    putchar((x % 10) ^ 48);
}
const int N = 500005;
int n, q, f[20][N];
ll k, a[N], s[N], g[20][N];
int main() {
    int i, j; n = Read(), q = Read(), k = Read(), f[0][n + 1] = n + 1;
    for(i = 1; i <= n; i++) {
        a[i] = Read(), f[0][i] = n + 1;
        if(i % 2 == 0) a[i] = -a[i];
        s[i] = s[i - 1] + a[i];
    }
    set<pair<ll, int> > st;
    for(i = 0; i < n; i++) {
        ll t = (s[i] % k + k) % k;
        if(i % 2 == 0) st.emplace(t, i + 1);
        else {
            auto it = st.upper_bound(make_pair(t, n + 1));
            while(!st.empty() && it != st.begin()) {
                it--;
                if((t - it->first + k) % k < -a[i + 1]) {
                    f[0][it->second] = i + 1, st.erase(it);
                    it = st.upper_bound(make_pair(t, n + 1));
                }
                else break;
            }
            while(!st.empty()) {
                if((t - st.rbegin()->first + k) % k < -a[i + 1]) {
                    f[0][st.rbegin()->second] = i + 1, st.erase(*st.rbegin());
                }
                else break;
            } 
            f[0][i + 1] = i + 2;
        }
    }
    for(i = 1; i <= n; i++) g[0][i] = max(0ll, (s[f[0][i] - 1] - s[i - 1]) / k);
    for(i = 1; i < 20; i++) for(j = 1; j <= n + 1; j++) {
        f[i][j] = f[i - 1][f[i - 1][j]];
        g[i][j] = g[i - 1][f[i - 1][j]] + g[i - 1][j];
    }
    while(q--) {
        int l = Read(), r = Read(); ll ans = 0;
        for(i = 19; i >= 0; i--) if(f[i][l] <= r) ans += g[i][l], l = f[i][l];
        ans += max(0ll, (s[r] - s[l - 1]) / k), Write(ans), putchar('\n');
    }
}
```
