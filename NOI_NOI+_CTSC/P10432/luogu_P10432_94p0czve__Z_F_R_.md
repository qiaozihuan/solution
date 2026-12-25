考虑先不增加新的连接装置，我们可以先按 $H_i$ 排序，然后再按 $H_i$ 从小到大扫，每次贪心尽量接上原来的链。记录 $A_h$ 表示 $H_i = h$ 的 $i$ 的个数，不难发现需要 $C_i$ 产生贡献的位置，一定是 $A$ 的前缀最大值的位置（其实就是链头的位置），且产生的贡献一定是对应的 $C_i$ 的前缀最小值。

然后尝试改变 $H_i$。一个惊人的事实是，对 $H_i$ 相同的部分进行处理之后（让 $C_i$ 小的更靠前），之后点的相对位置不会改变。
::::info[证明]
反证法，我们直接开始调整。

假设 $u$ 的父亲是 $v$，且原先 $H_u < H_v$，那么如果 $C_u \le C_v$ 我们不如直接交换 $u, v$，并把挂在 $v$ 上的所有点全都挂到 $u$ 上。否则，注意到 $u$ 一开始就有一个连接装置，直接把挂到 $u$ 上的所有点挂到 $v$ 上，然后让 $v$ 成为 $u$ 唯一的儿子就可以了。
::::

这样的话 dp 难度就减小了许多。设计 $f_{i, j, k}$ 表示，当前考虑到 $H_t \le i$ 的所有 $t$，$\max_{h \le i} A_h = j$，还剩余 $k$ 个点还在调整，最小代价是多少。先加入 $A_i$ 个点，然后再分配接口就好了。复杂度 $O(n^3)$。

最后还要对 $H_i$ 离散化，把 $H_i$ 排序，令 $H_i' \gets \min(i, H_{i - 1}' + H_i - H_{i - 1})$ 即可。
::::info[代码]
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
inline ll Read() {
	ll x = 0; int sig = 1; char c = getchar();
	while(!isdigit(c)) { if(c == '-') sig = -1; c = getchar(); }
	while(isdigit(c)) x = (x << 3) + (x << 1) + (c ^ '0'), c = getchar();
	return x * sig;
}
void Write(ll x) {
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) Write(x / 10);
	putchar((x % 10) ^ 48);
}
const int N = 305;
const ll inf = 1e18;
int n, a[N], h[N];
ll k, c[N], f[2][N][N];
pair<ll, ll> p[N];
inline void Chkmin(ll &x, ll y) { x = min(x, y); }
int main() {
    int i, j, t, o = 0; n = Read(), k = Read();
    for(i = 1; i <= n; i++) p[i].first = Read() + 1, p[i].second = Read(), c[i] = inf;
    sort(p + 1, p + n + 1), c[0] = inf;
    for(i = 1; i <= n; i++) h[i] = min(h[i - 1] + p[i].first - p[i - 1].first, (ll)i), Chkmin(c[h[i]], p[i].second), a[h[i]]++;
    for(i = 1; i <= n; i++) for(j = 0; j <= n; j++) f[0][i][j] = f[1][i][j] = inf;
    for(i = 1; i <= n; i++) Chkmin(c[i], c[i - 1]);
    f[0][1][0] = 0;
    for(i = 1; i <= n + 1; i++, o ^= 1) {
        for(j = 1; j <= n; j++) for(t = 0; t <= n; t++) Chkmin(f[o ^ 1][j][max(t - j + a[i], 0)], f[o][j][t] + k * max(t - j + a[i], 0));
        for(j = 1; j <= n; j++) for(t = 0; t <= n; t++) Chkmin(f[o ^ 1][j + 1][t], f[o ^ 1][j][t] + c[i]), f[o][j][t] = inf;
    }
    ll ans = inf;
    for(i = 1; i <= n; i++) Chkmin(ans, f[o][i][0]);
    Write(ans);
}
```
::::
