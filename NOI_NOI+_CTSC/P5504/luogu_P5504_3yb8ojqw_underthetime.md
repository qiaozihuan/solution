## 题意

> 给定一个长度为 $n$ 的序列 $a$，你需要将其划分成若干个连续的区间。对于区间 $[l,r]$，你先选择一个 $i\in[l,r]$，设 $a_i$ 在 $a[l:r]$ 中的出现次数为 $t$，则区间 $[l,r]$ 的价值就是 $a_it^2$，求最大价值。
>
> $n,a_i\le 10^5$。

## 解法

对于一个区间 $[l,r]$，假设选定了 $i\in[l,r]$ 的 $a_it^2$ 作为价值，那么对于 $j\in[l,r]$ 且 $a_j\ne a_i$ 的 $j$ 在不在这个区间里对这个区间无影响，所以每个区间可以一直缩小，直到出现 $a_l=a_r$ 然后选择 $i=l$ 作为价值。

考虑令 $f(i)$ 表示对 $[1,i]$ 进行划分的最大价值，转移就是
$$
f(i)=\max_{j<i,a_i=a_{j+1}}f(j)+\left(\sum_{k=j+1}^i[a_k=a_i]\right)^2a_i
$$
令 $s_i=\sum_{j=1}^i[a_j=a_i]$，$t_i=\sum_{j=1}^i[a_j=a_{i+1}]$；那么就有
$$
f(i)=\max_{j<i,a_i=a_{j+1}}f(j)+a_i(s_i-t_j)^2=a_is_i^2+\max_{j<i,a_i=a_{j+1}}f(j) + a_{j+1}t_j^2-2a_is_it_j
$$
令 $k_j=-2t_j^2a_{j+1},b_j=f(j)+a_{j+1}t_j^2$，可以发现这相当于查询前面所有满足 $a_{j+1}=a_i$ 的直线 $k_jx+b_j$ 中 $x=s_i$ 处的最大值；并且满足 $a_{j+1}=a_i$ 的所有直线斜率单调下降、询问的 $x$ 单调上升（对于同一个 $a_i$），也就是说我们可以对所有 $a_{j+1}$ 相等的决策点 $j$ 放在一起做斜率优化。时间复杂度 $O(n)$。

:::info[**斜率优化的推导：**]
对于两个决策点 $j_0<j_1$ 和被决策点 $i$，$j_0$ 优于 $j_1$ 当且仅当
$$
\begin{aligned}k_{j_0}s_i+b_{j_0}&>k_{j_1}s_i+b_{j_1}\\ s_i&>\frac{b_{j_1}-b_{j_0}}{k_{j_0}-k_{j_1}}\end{aligned}
$$
当决策点 $i$ 满足 $s_i\ge \frac{b_{j_1}-b_{j_0}}{k_{j_0}-k_{j_1}}$ 时 $j_1$ 劣于 $j_0$。考虑三个决策点 $j_0<j_1<j_2$，如果
$$
\frac{b_{j_2}-b_{j_1}}{k_{j_1}-k_{j_2}}\ge\frac{b_{j_1}-b_{j_0}}{k_{j_0}-k_{j_1}}
$$
即
$$
(b_{j_2}-b_{j_1})(k_{j_0}-k_{j_1})\ge (b_{j_1}-b_{j_0})(k_{j_1}-k_{j_2})
$$
那就说明 $j_1$ 永远不会成为转移点。
:::
## 代码

```cpp
#include <bits/stdc++.h>
bool MemoryST; using namespace std;
#define ll long long
#define mk make_pair
#define open(x) freopen(#x".in", "r", stdin), freopen(#x".out", "w", stdout)
#define lowbit(x) ((x) & (-(x)))
#define lson l, mid, rt << 1
#define rson mid + 1, r, rt << 1 | 1
#define BCNT __builtin_popcount
#define cost_time (1e3 * clock() / CLOCKS_PER_SEC) << "ms"
#define cost_space (abs(&MemoryST - &MemoryED) / 1024.0 / 1024.0) << "MB"
const int inf = 0x3f3f3f3f; 
const ll linf = 1e18; 
mt19937 rnd(random_device{}());
template<typename T> void chkmax(T& x, T y) { x = max(x, y); }
template<typename T> void chkmin(T& x, T y) { x = min(x, y); }
template<typename T> T abs(T x) { return (x < 0) ? -x : x; }
const int maxn = 1e5 + 5, maxm = 1e4 + 5;
int n, a[maxn], s[maxn], t[maxn], cnt[maxn];
vector<int> st[maxm]; ll f[maxn], K[maxn], B[maxn];
bool check(int j0, int j1, int j2) {
    return (B[j2] - B[j1]) * (K[j0] - K[j1]) >= (B[j1] - B[j0]) * (K[j1] - K[j2]);
}
bool MemoryED; int main() {
    scanf("%d", &n); ll ans = -linf;
    for (int i = 1; i <= n; i ++) {
        scanf("%d", &a[i]);
        s[i] = cnt[a[i]] + 1, t[i - 1] = cnt[a[i]];
        cnt[a[i]] ++;
    } 
    // for (int i = 0; i <= n; i ++)
    //     cout << i << ' ' << s[i] << ' ' << t[i] << '\n';
    for (int i = 1; i <= n; i ++) {
        int pos = a[i]; K[i - 1] = -(2ll * t[i - 1] * a[i]), B[i - 1] = f[i - 1] + 1ll * t[i - 1] * t[i - 1] * a[i];
        while ((int)st[pos].size() > 1) {
            int j0 = st[pos][(int)st[pos].size() - 2], j1 = st[pos][(int)st[pos].size() - 1];
            if (check(j0, j1, i - 1)) st[pos].pop_back();
            else break;
        } st[pos].push_back(i - 1);
        while ((int)st[pos].size() > 1) {
            int j0 = st[pos][(int)st[pos].size() - 2], j1 = st[pos][(int)st[pos].size() - 1];
            if (K[j0] * s[i] + B[j0] >= K[j1] * s[i] + B[j1]) st[pos].pop_back();
            else break;
        } chkmax(ans, f[i] = 1ll * s[i] * s[i] * a[i] + K[st[pos].back()] * s[i] + B[st[pos].back()]);
        // cout << i << ' ' << st[pos].back() << '\n';
    } printf("%lld\n", ans);
    return 0;
}
```
