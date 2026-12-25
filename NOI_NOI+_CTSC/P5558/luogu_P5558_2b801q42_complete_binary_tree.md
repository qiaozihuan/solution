> 夜半无人处 对月展卷时
>
> 忽然看懂这相思
>
> 落款谁提了名字
>
> ——《心上秋》

[原题传送门](https://www.luogu.com.cn/problem/P5558)

500AC 没想到是道这么有诗意的题目。

### 题目大意

给定一棵树，边有边权，求 $S \to T$ 路径中经过的边的最长不降子序列长度。

### 题解

首先我们想到，边权可以转换为点权，把一个点连向父亲的边权当作它的点权。这样就好做多了。

再来看看数据范围：$1 \le leaf_i \le 5$（~~眼瞎的我瞪了这题半天才发现~~），那么可以考虑 dp。

设 $f_{i,j}$ 为到序列第 $i$ 个点末尾为 $j$ 的最长上升子序列个数，那么有转移：

$$f_{i,j} \leftarrow f_{i,j}$$

$$f_{i,leaf_i} \leftarrow \max_{j = 1}^{leaf_i} \{f_{i - 1, j}\} + 1$$

这样我们可以进行暴力 dp，时间复杂度 $O(nm)$，带个 $5$ 的常数。

但是这样的复杂度不足以通过这题。怎么办呢？

#### 矩阵优化

我们发现 $f$ 的转移与 $i$ 无关，所以考虑矩阵优化（ddp）。

首先，我们有广义矩阵乘法：

$$c_{i,j} = \max \{a_{i,k} + b_{k,j}\}$$

那么上述第一个转移方程就可以写成

$$\left [\begin{matrix}0&-\infin&-\infin&-\infin&-\infin \\ -\infin&0&-\infin&-\infin&-\infin \\ -\infin&-\infin&0&-\infin&-\infin \\ -\infin&-\infin&-\infin&0&-\infin \\ -\infin&-\infin&-\infin&-\infin&0\end{matrix} \right ]$$

很好理解，$f_{i-1,j}$ 对 $f_{i,j}$ 贡献是 $0$；其它都没有贡献，所以是 $-\infin$。

那么考虑加入 $leaf_i$。加入以后就是每一列的 $0$ 之上（含 $0$）变成 $1$，如 $leaf_i = 3$ 的矩阵：

$$\left [\begin{matrix}0&-\infin&1&-\infin&-\infin \\ -\infin&0&1&-\infin&-\infin \\ -\infin&-\infin&1&-\infin&-\infin \\ -\infin&-\infin&-\infin&0&-\infin \\ -\infin&-\infin&-\infin&-\infin&0\end{matrix} \right ]$$

这列变成 $1$ 很好理解，因为它对最长不降序列的贡献是 $1$；而 $0$ 以下部分不改变，是因为不能从大的往小的贡献。

---

这样我们在每个点上都建好了矩阵。接下来我们考虑怎么转移。

我们可以倍增预处理矩阵们的乘积，然后像求 $\text{LCA}$ 一样乘矩阵，结果因为矩阵乘法满足结合律也对。

不过由于矩阵乘法不满足交换律，我们要预处理出从前往后和从后往前乘的两个倍增。除此之外，统计答案的时候也要分开算，最后再合并。

然后由于最长不降子序列也不满足交换律（倒过来答案不一样），所以不能偷懒（$dep_v > dep_u$ 的时候不能 `swap`）。

这样就做完了。时间复杂度 $O(m \log n)$，带个 $5^3$ 的常数。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 30005;

int n, m;

//链式前向星存边
struct edge {
    int to, leaf, nxt;
    edge() {}
    edge( int to, int leaf, int nxt ) : to( to ), leaf( leaf ), nxt( nxt ) {}
} e[N << 1];
int head[N], cnt;
void add( int u, int v, int leaf ) { e[++cnt] = edge( v, leaf, head[u] ), head[u] = cnt; }

//矩阵
struct mat {
    int a[6][6];

    //构建单位矩阵：让对角线变成0。
    inline void build1() { for( int i = 1; i <= 5; ++i ) a[i][i] = 0; }

    //leaf=i时的构造。
    inline void csh( int i ) { for( int j = 1; j <= i; ++j ) a[j][i] = 1; }

    //矩阵乘
    friend inline mat operator* ( const mat& a, const mat& b ) {
        mat c;
        for( int i = 1; i <= 5; ++i ) {
            for( int j = 1; j <= 5; ++j ) {
                for( int k = 1; k <= 5; ++k ) {
                    c.a[i][j] = max( c.a[i][j], a.a[i][k] + b.a[k][j] );
                }
            }
        }
        return c;
    }

    //构造即初始化，省去麻烦。（记得初始化是-inf）
    inline mat() { memset( a, -0x3f, sizeof a ); build1(); }
};

int fa[N][16], dep[N];
mat pre[N][16], suf[N][16];

//找出树形结构
void dfs( int u, int leaf ) {
    dep[u] = dep[fa[u][0]] + 1;
    pre[u][0].build1(), suf[u][0].build1();
    pre[u][0].csh( leaf ), suf[u][0].csh( leaf );
    for( int i = head[u]; i; i = e[i].nxt ) {
        int v = e[i].to, leaf = e[i].leaf;
        if( v == fa[u][0] ) continue;
        fa[v][0] = u;
        dfs( v, leaf );
    }
}

//预处理倍增
inline void prest() {
    for( int i = 1; i <= 15; ++i ) {
        for( int j = 1; j <= n; ++j ) {
            fa[j][i] = fa[fa[j][i - 1]][i - 1];

            //注意这里pre和suf处理要反过来。
            pre[j][i] = pre[j][i - 1] * pre[fa[j][i - 1]][i - 1];
            suf[j][i] = suf[fa[j][i - 1]][i - 1] * suf[j][i - 1];
        }
    }
}

//倍增
inline int solve( int u, int v ) {
    //初始矩阵记得构造单位矩阵。
    mat ansf, ansb; ansf.build1(), ansb.build1();

    //其实没有这行应该也可以（？）
    if( u == v ) return 0;

    //if( dep[v] > dep[u] ) swap( u, v );//这句万万不能有！！！不能交换！！！

    //往上跳
    int dis = dep[u] - dep[v];
    if( dis > 0 ) { 
        for( int i = 0; ( 1 << i ) <= dis; ++i ) 
            if( dis & ( 1 << i ) ) ansf = ansf * pre[u][i], u = fa[u][i];
    }//<-作者由于不想写这个大括号导致else if判成里面的了调了1h
    else if( dis < 0 ) {
        dis = -dis;
        for( int i = 0; ( 1 << i ) <= dis; ++i ) 
            if( dis & ( 1 << i ) ) ansb = suf[v][i] * ansb, v = fa[v][i];
    }

    if( u == v ) {
        int ans = 0;

        //由于分开来算，所以统计的时候两个都要统计。
        for( int i = 1; i <= 5; ++i ) for( int j = 1; j <= 5; ++j ) ans = max( ans, max( ansf.a[i][j], ansb.a[i][j] ) );

        return ans;
    }

    //开始倍增，注意乘的顺序。
    for( int i = 15; i >= 0; --i ) {
        int j = i;
        while( fa[u][j] == fa[v][j] && j >= 0 ) --j;
        if( j < 0 ) break;
        ansf = ansf * pre[u][j], ansb = suf[v][j] * ansb;
        u = fa[u][j], v = fa[v][j];
        i = j;
    }

    //还要乘上它到它父亲的贡献
    if( u != v ) ansf = ansf * pre[u][0] * suf[v][0] * ansb;

    //统计答案
    int ans = 0;
    for( int i = 1; i <= 5; ++i ) for( int j = 1; j <= 5; ++j ) ans = max( ans, ansf.a[i][j] );
    return ans;
}

int main() {
    ios::sync_with_stdio( 0 ), cin.tie( 0 ), cout.tie( 0 );
    cin >> n;
    for( int i = 1; i < n; ++i ) {
        int u, v, leaf;
        cin >> u >> v >> leaf;
        add( u, v, leaf ), add( v, u, leaf );
    }
    dfs( 1, 0 );
    prest();
    cin >> m;
    while( m-- ) {
        int u, v;
        cin >> u >> v;
        cout << solve( u, v ) << endl;
    }
    return 0;
}
```

---

> 画师看着长为 $10000$ 的链陷入了沉思……
>
> “我当年可没画那么多片枫叶啊……”
