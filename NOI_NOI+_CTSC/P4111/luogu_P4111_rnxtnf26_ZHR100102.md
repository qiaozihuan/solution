[Blog](https://www.cnblogs.com/zhr0102/p/19575404)

本题解为矩阵树定理博客节选内容，完整版详见[此处](https://www.luogu.com.cn/article/d609iava)。


# 1. 基础概念

根据图论里的知识，我们已经知道了邻接矩阵 $A$ 的定义。如果是有向图，那么边 $u_i\to v_i$ 只需要在 $A_{u_i, v_i}$ 处加上 $w_i$ 即可；如果是无向图，那么边 $u_i\leftrightarrow v_i$ 只需要在 $A_{u_i, v_i},A_{v_i, u_i}$ 处全都加上 $w_i$ 即可。


这里我们引入一个新的概念：度数矩阵 $D$。

对于无向图而言，度数矩阵的定义为 $D_{i, j} = \left\{\begin{matrix}\mathrm{deg}_i & (i=j)\\0 & (i\ne j)\end{matrix}\right.$。

而对于有向图而言，度数矩阵则分为入度矩阵和出度矩阵。具体而言，入度矩阵的定义为 $D^{\text{in}}_{\,i, j} = \left\{\begin{matrix}\mathrm{deg^{\text{in}}}_i & (i=j)\\0 & (i\ne j)\end{matrix}\right.$，出度矩阵的定义为 $D^{\text{out}}_{\,i, j} = \left\{\begin{matrix}\mathrm{deg^{\text{out}}}_i & (i=j)\\0 & (i\ne j)\end{matrix}\right.$。

而对于带权图，此处的度数定义为对应边的权值之和。

由此可以引出图的 Laplace 矩阵（拉普拉斯矩阵，又称 Kirchhoff 基尔霍夫矩阵）：
- 对于无向图，Laplace 矩阵 $L$ 定义为 $D - A$ 的值。
- 对于有向图：
    - 入度 Laplace 矩阵 $L^{\mathrm{in}} = D^{\mathrm{in}} - A$。
    - 出度 Laplace 矩阵 $L^{\mathrm{out}} = D^{\mathrm{out}} - A$。

最后还有一个矩阵：图的关联矩阵 $M$。这是一个 $e\times n$ 的矩阵，其中 $e$ 表示边数，$n$ 表示点数。它依然分为入度关联矩阵、出度关联矩阵，具体定义如下：

$$M^{\mathrm{in}}_{\,i, j} = \left\{\begin{matrix}\sqrt{w_i} & (j = v_i)\\0 & (j \ne v_i)\end{matrix}\right. \\ M^{\mathrm{out}}_{\,i, j} = \left\{\begin{matrix}\sqrt{w_i} & (j = u_i)\\0 & (j \ne u_i)\end{matrix}\right.$$

其中 $u_i, v_i$ 分别表示第 $i$ 条边 $e_i$ 的起点、终点。定义中会出现根号的原因是，我们后面需要用到平方的性质把边权还原为 $w_i$。

# 2. Matrix-Tree 定理

定理 $1$（Matrix-Tree 的无向图形式）：对于一张给定的带权无向图 $G$，其生成树个数 $t(G)$ 为 $\det L(G)_{[n]\setminus \{k\}, [n]\setminus \{k\}}$。其中 $[n] = [1, n]\cap\Z, k\in [n]$。也就是说，图 $G$ 的生成树个数等于其 Laplace 矩阵的任意一个 $n-1$ 阶主子式的值。


定理 $2$（Matrix-Tree 的根向树形图形式）：对于一张给定的带权有向图 $G$，其以 $k$ 为根的根向树形图个数 $t^{\mathrm{root}}(G, k)$ 为 $\det L^{\mathrm{out}}(G)_{[n]\setminus \{k\}, [n]\setminus \{k\}}$。其中 $[n] = [1, n]\cap\Z, k\in [n]$。也就是说，图 $G$ 以 $k$ 为根的根向树形图个数等于其出度 Laplace 矩阵删去第 $k$ 行、第 $k$ 列的 $n-1$ 阶主子式的值。

此处“根向树形图”又称内向树。同理下文中“叶向树形图”又称外向树。

定理 $3$（Matrix-Tree 的叶向树形图形式）：对于一张给定的带权有向图 $G$，其以 $k$ 为根的叶向树形图个数 $t^{\mathrm{leaf}}(G)$ 为 $\det L^{\mathrm{in}}(G)_{[n]\setminus \{k\}, [n]\setminus \{k\}}$。其中 $[n] = [1, n]\cap\Z, k\in [n]$。也就是说，图 $G$ 以 $k$ 为根的叶向树形图个数等于其入度 Laplace 矩阵删去第 $k$ 行、第 $k$ 列的 $n-1$ 阶主子式的值。

# 3. Matrix-Tree 定理证明

容易发现定理 $1$、定理 $3$ 全部都可以归纳至定理 $2$ 的情况，因此我们只需要对定理 $2$ 进行证明即可。

下文中，引理 $1\sim 4$ 是用来证明 Cauchy-Binet 公式的，引理 $5\sim 6$ 与证明 Matrix-Tree 的证明有直接关系。

引理 $1$：对于 $n\times m$ 的矩阵 $A$ 和 $m\times n$ 的矩阵 $B$，有 $|I_n - AB| = |I_m - BA|$。


> **证明：**     
> 对分块矩阵的行列式 $\begin{vmatrix} I_m & B \\ A & I_n\end{vmatrix}$ 进行变换。具体而言，分别将第一行倍加到第二行、将第二行倍加到第一行：    
> $$\begin{vmatrix} I_m & B \\ A & I_n\end{vmatrix} = \begin{vmatrix} I_m & B \\ O & I_n - AB\end{vmatrix} = \begin{vmatrix} I_m-BA & O \\ A & I_n\end{vmatrix}$$
> 
> 将该主对角型行列式算出后得 $|I_n - AB| = |I_m - BA|$。

引理 $2$：对于 $n\times m$ 的矩阵 $A$ 和 $m\times n$ 的矩阵 $B$，有 $\lambda^m|\lambda I_n - AB| = \lambda^n|\lambda I_m - BA|$。

> **证明：**     
> 对于 $\lambda = 0$ 的情况，显然是成立的。而对于 $\lambda\ne 0$ 的情况，$\lambda^{-1}$ 显然存在，因此有：     
> $$\begin{aligned}\lambda^m|\lambda I_n - AB| &= \lambda^{n+m}|I_n - \lambda^{-1}AB| \\ &= \lambda^{n+m}|I_m - \lambda^{-1}BA| \\ &= \lambda^{n}|\lambda I_m - BA|\end{aligned}$$
> 
> 其中第二个等号用到了上面引理 $1$ 换元后的结论。

引理 $3$：对于式子 $|\lambda I_m-P| = \sum_{i = 0}^m(-1)^ic_i\lambda^{m-i} $，满足 $c_i$ 为 $P$ 的所有 $i$ 阶主子式之和（当 $i = 0$ 的时候 $c_i=1$）。

> **证明：**      
> 注意到 $\lambda I_m-P$ 是形如下面的矩阵：      
> $$\begin{pmatrix} \lambda-p_{1,1} & -p_{1, 2} & \cdots & -p_{1, m}\\ -p_{2, 1} &  \lambda-p_{2,2} & \cdots & -p_{2, m}\\ \vdots & \vdots & \ddots & \vdots \\ -p_{m, 1} & -p_{m, 2} & \cdots & \lambda-p_{m, m}\end{pmatrix}$$
> 
> 考虑暴力展开行列式时行顺排的过程，钦定乘积中 $\lambda$ 的幂次为 $m-i$，那么就相当于钦定了 $m-i$ 个元素必须要在主对角线上，且乘积中选择 $\lambda$ 一项；其余元素无论在哪一列，乘积中一律选择 $-p$ 一项。那么可以得到式子：     
> $$(-1)^ic_i=\sum_{\sigma \in S_{m}}\sum_{J_i}\prod_{j = 1}^m [j\notin J_i](-p_{j,\sigma(j)})$$
> 
> 其中 $J_i$ 表示所有满足 $|J| = m-i$ 且所有元素均为排列 $\sigma$ 中的不动点的集合 $J$。     
> 交换求和顺序并化简后可得式子：     
> $$(-1)^ic_i=(-1)^{i}\sum_{J_i}\sum_{\sigma \in S_{m}}\prod_{j = 1}^m [j\notin J_i]p_{j,\sigma(j)}$$
> 
> 注意到 $\sum_{\sigma \in S_{m}}\prod_{j = 1}^m [j\notin J_i]p_{j,\sigma(j)}$ 部分很像行列式的暴力展开形式，于是可以继续化简为：     
> $$(-1)^ic_i = (-1)^{i}\sum_{t \subseteq [m] \wedge |t|=m-i}\det P_{[m]\setminus t,[m]\setminus t}$$
> 
> 得到结论：     
> $$c_i = \sum_{t\subseteq [m] \wedge |t|=m-i}\det P_{[m]\setminus t,[m]\setminus t}$$
>
> 即：
> $$c_i = \sum_{S\subseteq [m] \wedge |S|=i}\det P_{S,S}$$
> 
> 这个结论同样可以引入 Kronecker 符号更加严谨地进行证明，此处仅为简单解释一下原理。     

引理 $4$（Cauchy-Binet 公式）：对于 $n\times m$ 的矩阵 $A$ 和 $m\times n$ 的矩阵 $B$，有：

$$\det AB = \sum_{|S|\subseteq [m]\wedge |S| = n}\det A_{[n], S}\det B_{S, [n]}$$

> **证明：**     
> 根据前文的引理 $2$，有 $\lambda^m|\lambda I_n - AB| = \lambda^n|\lambda I_m - BA|$，移项后得：     
> $$\lambda^{m-n}|\lambda I_n - AB| = |\lambda I_m - BA|$$
> 
> 比较左右两侧 $\lambda^{m-n}$ 的系数。容易发现等式左侧 $\lambda^{m-n}$ 的系数相当于要求 $|\lambda I_n - AB|$ 中 $\lambda$ 的幂次为 $0$，因此等式左侧的系数为 $(-1)^n\det AB$；而等式右侧 $\lambda^{m-n}$ 的系数可以套用引理 $3$ 的结论，所以系数为 $(-1)^nc_n = (-1)^n\sum_{S\subseteq [m] \wedge |S|=i}\det P_{S,S}$。     
> 显然等式左右两侧 $\lambda $ 对应幂次的系数相等，因此有：     
> $$(-1)^n\det AB = (-1)^n\sum_{S\subseteq [m] \wedge |S|=n}\det (BA)_{S,S}$$
> 
> 化简得：     
> $$\det AB = \sum_{S\subseteq [m] \wedge |S|=n}\det (BA)_{S,S}$$
> 
> 因为留下的是主子式，所以有：     
> $$\det (BA)_{S,S} = \det{B_{S, [n]}A_{[n],S}} = \det{B_{S, [n]}} \times \det{A_{[n], S}}=\det{A_{[n], S}} \times \det{B_{S, [n]}}$$
> 
> 因此得到结论：    
> $$\det AB = \sum_{S\subseteq [m] \wedge |S|=n}\det{A_{[n], S}} \times \det{B_{S, [n]}}$$

引理 $5$：对于关联矩阵 $M$，有如下三个式子成立：

$$\begin{cases}D^{\mathrm{out}} = (M^{\mathrm{out}})^{\mathrm{T}} M^{\mathrm{out}} \\D^{\mathrm{in}} = (M^{\mathrm{in}})^{\mathrm{T}} M^{\mathrm{in}} \\A = (M^{\mathrm{out}})^{\mathrm{T}} M^{\mathrm{in}}\end{cases}$$

证明很容易，直接考虑矩阵乘法的过程，模拟就能发现两个 $\sqrt{w_i}$ 相乘还原为了 $w_i$，而不存在边的点对一定是 $0$。

根据这个结论我们还可以得出：

$$\begin{cases}L^{\mathrm{out}}=D^{\mathrm{out}}-A=(M^{\mathrm{out}})^{\mathrm{T}} M^{\mathrm{out}}-(M^{\mathrm{out}})^{\mathrm{T}} M^{\mathrm{in}}=(M^{\mathrm{out}})^{\mathrm{T}}(M^{\mathrm{out}}-M^{\mathrm{in}}) \\ L^{\mathrm{in}}=D^{\mathrm{in}}-A=(M^{\mathrm{in}})^{\mathrm{T}} M^{\mathrm{in}}-(M^{\mathrm{out}})^{\mathrm{T}} M^{\mathrm{in}}=(M^{\mathrm{in}}-M^{\mathrm{out}})^{\mathrm{T}}M^{\mathrm{in}} \\ \end{cases}$$

引理 $6$：对于有向图 $G$ 的一个子图 $(W, S)$，若满足 $|W| = |S| \le n$，则子图 $T = (W, S)$ 是一个以 $V\setminus W$ 之中任意一点作为根的根向树形图，当且仅当 $\det (M^{\mathrm{out}})^{\mathrm{T}}\det (M^{\mathrm{out}}-M^{\mathrm{in}}) \ne 0$。且当 $\det (M^{\mathrm{out}})^{\mathrm{T}}\det (M^{\mathrm{out}}-M^{\mathrm{in}}) \ne 0$ 的时候，必然有 $\det (M^{\mathrm{out}})^{\mathrm{T}}\det (M^{\mathrm{out}}-M^{\mathrm{in}}) = \prod_{e\in S}w(e)$，即行列式的值等于树的权值 $w(T)$。

> **证明：**       
> 首先我们可以将子图中所有的边权全部转化为 $1$。原因在于这两个行列式中的每一行都可以提出一个公因数 $\sqrt{w_i}$，且这些公因数的乘积等于树的权值 $w(T)$。      
> 然后先对 $\det (M^{\mathrm{out}})^{\mathrm{T}}$ 进行分析。显然里面没有任何一列全部为 $0$。但是如果存在任意一行全部为 $0$ 的时候（即一个点没有出边），该行列式的值一定为 $0$，此时一定无法组成根向树形图。但是我们无法得到其他信息了，只能得到结论：每个点的出边数为 $1$ 是形成根向树形图的必要不充分条件。      
> 又因为当 $\det (M^{\mathrm{out}})^{\mathrm{T}}\ne 0$ 的时候，每个点的出边数必然为 $1$。所以我们只需要判断图中是否存在环即可。     
> 再对 $\det (M^{\mathrm{out}}-M^{\mathrm{in}})$ 进行分析。对每一行（每条边）进行考虑，只要这条边直接指向的不是根（根不在集合 $W$ 中），那么必然存在一个数是 $1$，另一个数为 $-1$。我们考虑消掉这个 $-1$，具体而言，假设当前的边是 $a\to b$，因为 $b\ne \text{root}$，所以必然存在另一条边 $b\to c$。此时第二条边所在行的第 $b$ 列必然为 $1$，而第一条边所在行的第 $b$ 列为 $-1$，利用行列式的倍加性质，可以使得第一条边所在行的第 $b$ 列变成 $0$，而第 $c$ 列变成 $-1$。如此往复，直到“第二条边”直接指向根节点，第 $c$ 列就会变成 $0$ 了。此时这一行只有第 $a$ 列为 $1$。这个构造的过程很像不断往父亲处跳，直到跳到根节点的过程。     
> 按照这种方法模拟下去，如果某一行被完全消成了 $0$，就说明这张图存在环，行列式一定为 $0$。否则每一行只有起点所在列是 $1$，其余全部为 $0$，行列式显然为 $1$。

接下来就可以来证明 Matrix-Tree 定理了，我们以定理 $2$ 为例，来推式子：

$$\begin{aligned}\det L^{\mathrm{out}}(G)_{[n]\setminus \{k\}, [n]\setminus \{k\}} &= \det L^{\mathrm{out}}(G)_{W, W} \\ &= \det{(M^{\mathrm{out}})^{\mathrm{T}}(M^{\mathrm{out}}-M^{\mathrm{in}})} \\ & = \sum_{S\subseteq [m] \wedge |S|=n-1} \det{(M^{\mathrm{out}})^{\mathrm{T}}}_{W, S}\det{(M^{\mathrm{out}}-M^{\mathrm{in}})}_{S, W} \end{aligned}$$

其中 $W = [n] \setminus \{k\}$。第二个等号用到了引理 $5$ 的推论，第三个等号用到了引理 $4$ 的 Cauchy-Binet 公式。

根据引理 $6$，求和中的式子 $\det{(M^{\mathrm{out}})^{\mathrm{T}}}_{W, S}\det{(M^{\mathrm{out}}-M^{\mathrm{in}})}_{S, W}=w(T)$ 当且仅当子图 $(W, S)$ 构成了一个以 $k$ 为根的根向树形图，其余情况下该式子均为 $0$。所以相当于对所有以 $k$ 为根的根向树形图权值求和了。就此定理 $2$ 得证。

接下来的定理 $1$ 其实可以由定理 $2$ 证明。因为无向图的生成树并没有钦定根，所以任选一个 $n-1$ 阶主子式相当于在有向图中随便钦定一个根，得到的数目就是无向图中生成树的个数。而定理 $3$ 相当于就是把边反向了一下，用同样的方式容易证明。


# 4. 例题

## 4.1 [P4111 [HEOI2015] 小 Z 的房间](https://www.luogu.com.cn/problem/P4111)

题意转化为给定一张无向网格图（部分点被删掉），求生成树个数。

注意到数据范围很小，在满数据点下点数也只有 $9\times 9=81$，因此可以直接套用矩阵树定理求解。

时间复杂度 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 105;
const ll mod = 1e9;
const int gox[] = {0, 0, 1, -1};
const int goy[] = {1, -1, 0, 0};
int n, m, a[N][N], id[N][N], cnt;
ll b[N][N];
bool legal(int x, int y)
{
    return (1 <= x && x <= n && 1 <= y && y <= m);
}
ll Det(ll n, ll a[N][N])
{
    bool flag = 0; ll res = 1;
    auto Swap = [&] (int x, int y) -> void {
        swap(a[x], a[y]); flag ^= 1;
    };
    for(int i = 1; i <= n; i++)
    {
        for(int j = i + 1; j <= n; j++)
        {
            while(a[j][i])
            {
                ll c = a[i][i] / a[j][i];
                for(int k = i; k <= n; k++)
                    a[i][k] = (a[i][k] - c * a[j][k]) % mod;
                Swap(i, j);
            }
        }
        res = (res * a[i][i]) % mod;
    }
    if(flag) res = -res;
    return (res % mod + mod) % mod;
}
int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    for(int i = 1; i <= n; i++)
    {
        for(int j = 1; j <= m; j++)
        {
            char x;
            cin >> x;
            if(x == '.') id[i][j] = ++cnt;
        }
    }
    for(int i = 1; i <= n; i++)
    {
        for(int j = 1; j <= m; j++)
        {
            if(!id[i][j]) continue;
            int u = id[i][j];
            for(int k = 0; k < 4; k++)
            {
                int tx = i + gox[k], ty = j + goy[k];
                if(!legal(tx, ty)) continue;
                int v = id[tx][ty];
                if(!v) continue;
                if(u < v) continue;
                a[u][u]++; a[v][v]++;
                a[u][v]--; a[v][u]--;
            }
        }
    }
    for(int i = 1; i < cnt; i++)
        for(int j = 1; j < cnt; j++)
            b[i][j] = a[i + 1][j + 1];
    cout << Det(cnt - 1, b);
    return 0;
}
```

# 参考资料

- [Amidst - 计数：Matrix-Tree 定理](https://www.luogu.com/article/h6dck3k4)
- [OI wiki - 矩阵树定理](https://oi-wiki.org/graph/matrix-tree/)
