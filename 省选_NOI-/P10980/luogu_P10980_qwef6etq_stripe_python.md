复习斜率优化 DP & 李超线段树，板子差点没做明白，大了。

设 $a_i$ 为 $T_i$ 的前缀和，$b_i$ 为 $C_i$ 的前缀和。容易列得朴素 DP
$$
f_i \gets f_{j-1}+a_i(b_i-b_{j-1})+s(b_n-b_{j-1}) ,\quad j\le i
$$
其中 $f_i$ 表示仅考虑前 $i$ 个任务的最小代价，枚举上一个划分点 $j$。最后 $+s(b_n-b_{j-1})$ 提前计算后面所有任务的代价。

不妨令 $j \gets j-1$ 开始推式子
$$
\begin{aligned}
f_i &\gets f_{j}+a_i(b_i-b_{j})+s(b_n-b_{j})\\
&= f_j+a_ib_i-a_ib_j+b_ns-b_js\\
&= -b_ja_i+(f_j-b_js)+(a_ib_i+b_ns)
\end{aligned}
$$
问题可以视作，插入直线 $-b_jx+(f_j-b_js)$，在 $i$ 处查询 $x=a_i$ 的 $y_{\min}$。

离散化后使用李超线段树优化，复杂度 $O(n \log n)$。

:::::info[李超线段树]

[P4097 【模板】李超线段树 / [HEOI2013] Segment](https://www.luogu.com.cn/problem/P4097)。

> 维护平面坐标系，支持 $q$ 次操作：
>
> - 给定 $k,b,l,r$，插入线段 $f(x)=kx+b,x \in [l,r]$。
> - 给定 $x_0$，求 $x_0 \in [l_i,r_i]$ 的 $f_i(x_0)$ 取到 $\max$ 的 $i$。
>
> **强制在线。**
>
> $n \le 10^5$，$x_0,l,r \le 4 \times 10^4$，1 秒，128 MB。

插入线段，查询单点最值可以使用**李超线段树**维护。

对 $x$ 轴维护线段树。称区间 $[l,r]$ 内的最优线段为，定义域 $\subseteq [l,r]$ 且与 $m=\frac{l+r}{2}$ 交点取 $y_{\max}$ 的线段。李超树维护每个节点的最优线段，查询时直接递归即可。

对于修改，我们将插入线段 $[l_0,r_0]$ 和最优线段进行讨论：

- 若 $[l_0,r_0] \cap [l,r] =\varnothing$，拒绝这条线段，终止递归。

- 若 $[l_0,r_0] \nsubseteq [l,r]$，递归左右儿子即可。

- 若 $[l_0,r_i] \subseteq[l,r]$，画图进行分讨：

  ![](https://cdn.luogu.com.cn/upload/image_hosting/bzp01hdi.webp)

  **Case 1** 插入线段在 $[l,r]$ 内始终不优，终止递归。

  **Case 2** 插入线段在 $[l,r]$ 内始终不劣，更新最优线段后终止递归。

  **Case 3** 插入线段与最优线段在 $[l,r]$ 内有交点。根据 $m$ 处取值更新最优线段。若交点在 $[l,m]$ 则递归左子树，在 $(m,r]$ 则递归右子树。

修改时李超树始终保持单侧递归，复杂度 $O(q \log^2 n)$。

李超树可以视作一种特殊的单侧递归线段树，最优线段是标记永久化的体现。

最优线段构成线段集合的包络线，对偶后维护的就是点集的凸包。

:::::

:::::info[代码]
```cpp line-numbers
const int N = 3e5 + 5, M = 8e7;
const i64 inf = 1e18;
int n, s, m, a[N], b[N], d[N];
i64 f[N];

struct line {
    i64 k, b;
    line(i64 _a = 0, i64 _b = inf) : k(_a), b(_b) {}
    i64 operator() (int x) const {return 1LL * k * x + b;}
};

struct segtree {
    #define ls (rt << 1)
    #define rs (rt << 1 | 1)
    line tag[4*N];
    void insert(line f, int l = 1, int r = m, int rt = 1) {
        line &g = tag[rt];
        int mid = (l + r) >> 1;
        bool vl = f(d[l]) < g(d[l]), vm = f(d[mid]) < g(d[mid]);
        if (vm) swap(f, g);
        if (l == r) return;
        if (vl ^ vm) insert(f, l, mid, ls);
        else insert(f, mid+1, r, rs);
    }
    i64 ask(int x, int l = 1, int r = m, int rt = 1) {
        i64 res = tag[rt](d[x]);
        if (l == r) return res;
        int mid = (l + r) >> 1;
        if (x <= mid) chkmin(res, ask(x, l, mid, ls));
        else chkmin(res, ask(x, mid+1, r, rs));
        return res;
    }
} T;

void _main() {
    cin >> n >> s;
    for (int i = 1; i <= n; i++) {
        cin >> a[i] >> b[i];
        a[i] += a[i - 1], b[i] += b[i - 1];
    }
    copy(a + 1, a + n + 1, d + 1);
    sort(d + 1, d + n + 1), m = unique(d + 1, d + n + 1) - d - 1;
    fill(f + 1, f + n + 1, inf);
    T.insert(line(0, 0));
    for (int i = 1; i <= n; i++) {
        f[i] = T.ask(lower_bound(d + 1, d + m + 1, a[i]) - d);
        // for (int j = 0; j < i; j++) 
        //     chkmin(f[i], -b[j]*a[i] + f[j] - b[j]*s);
        f[i] += 1LL * a[i] * b[i] + 1LL * s * b[n];
        T.insert(line(-b[i], f[i] - 1LL*b[i]*s));
    }
    cout << f[n];
}
```
:::::
