## 问候

闹麻尔，这个咋想得到线段树？

其实这道题实在佳妙至极，希望大家都去做做。

荣获最劣解。

## 析

::::success[Hint 1]

看到数据这么小直接想到 Bellman-Ford 算法。然后在这上面做动态规划。

具体的设 $f_{i ,s ,t}$ 表示 $k = i$ 时由 $s$ 到 $t$ 的详细最佳路信息。这个不会转移可以直接考虑换题。

::::

::::success[Hint 2]

$k$ 咋这么大喃？一定要有办法才行！

这个可以用广义矩阵乘法（倍增）优化。然后复杂度里的一个 $k$ 就变成了 $\log k$。

::::

::::success[Hint 3]

我们发现状态里面的边权串长麻了，这个咋办？

:::success[Hint 3-1]

其实我们发现每一次矩阵乘就是把两个源矩阵里面选 $n ^ 2$ 对边权串然后拼到一起放进结果矩阵。

于是我们可以想到复用这些拼好的边权串以避免大量拷贝。而且这个数据结构应该可以动态维护合并和前缀哈希值才行。

:::

:::success[Hint 3-2]

于是使用线段树。

具体的，我们先把叶矩阵的边权存起来变成线段树森林的叶子。每个线段树结点维护：哈希值，左儿子，右儿子，自己长度，若为叶的边权，然后合并的时候相当于先把候选位置建一个父亲点，然后用这个新建父亲点连接两个源矩阵的对应位置在线段树上的根，比较结果矩阵的已有值和当前候选位置合并值，这个可以二分极长相等前缀，然后比较下一位解决。最终输了的那个点我们把它回收到内存池里面即可。矩阵里面最后存的是这个位置对当前 $k$ 在线段树森林上的对应子树根结点。

:::

::::

## 码

这个不懂的其实可以看代码。思路其实很清晰。

::::info[Code.]

```cpp
#include<bits/stdc++.h>
#define int long long
#define y1 qht_yjx
#define hash ZhaoAk
#define maxn 2000005
#define endl "\n"
#define nullptr 0
#define mod 1000000007ll
#define rep(i ,a ,b) for (int i = a ;i <= b ;i ++)
#define per(i ,a ,b) for (int i = b ;i >= a ;i --)
#define vt vector
#define pb push_back
#define pii pair <int ,int>
#define I ios :: sync_with_stdio (nullptr);
#define AK cin.tie (nullptr);
#define CSP cout.tie (nullptr);


using namespace std;


int n ,m ,s ,t ,x ,k;


int ksm (int d ,int z)
{
    if (z == 0)
        return 1;
    if (z == 1)
        return d;
    int t = ksm (d ,(z >> 1));
    if (z & 1)
        return t * t % mod * d % mod;
    return t * t % mod;
}


struct tr
{
    priority_queue <int ,vt <int> ,greater <int> > pool; // 内存池
    int tp = 0;
    
    struct node
    {
        int lsc ,lc ,rc ,hsh ,w;
        
    } tr[150005];

    int create (int lsc ,int lc ,int rc ,int w) // 新建点
    {
        int idx = (pool.empty ()) ? (++ tp) : pool.top (); // 用池内结点还是新开
        
        if (! pool.empty ())
            pool.pop ();
        if (lsc == 1)
            tr[idx] = {lsc ,lc ,rc ,w ,w};
        else
            tr[idx] = {lsc ,lc ,rc ,(tr[lc].hsh * ksm (x ,tr[rc].lsc) + tr[rc].hsh) % mod ,w};
        
        return idx;
    }

    void recycle (int idx) // 回收这个点
    {
        if (idx == tp)
            tp --;
        else
            pool.push (idx);

        return ;
    }

    bool less_than (int x ,int y) // 编号为 x 的点是不是比编号为 y 的点对应的字符串小些
    {
        if (x == y) return false;
        if (tr[x].lsc == 1 && tr[y].lsc == 1)
            return tr[x].w < tr[y].w;
        if (tr[tr[x].lc].hsh != tr[tr[y].lc].hsh)
            return less_than(tr[x].lc, tr[y].lc);
        return less_than(tr[x].rc, tr[y].rc);
    }

    void chkmnm (int &x ,int y) // 在 x 选择性插入 y，若 x 空则直接赋值，若 x 更小就把 y 回收，否则把 x 赋值成 y 然后把 y 回收
    {
        if (x == - 1)
        {
            x = y;
            return ;
        }
        
        if (less_than (x ,y))
            recycle (y);
        else
            tr[x] = tr[y] ,recycle (y);
        
        return ;
    }
    
} t_;


struct Matrix
{
    int a[55][55]; // 维护 s -> t 对应最佳边权串对应的线段树森林结点

    friend Matrix operator * (Matrix a ,Matrix b)
    {
        Matrix c;
        rep (i ,1 ,n)
            rep (j ,1 ,n)
                c.a[i][j] = - 1;
        
        rep (i ,1 ,n)
            rep (j ,1 ,n)
                rep (k ,1 ,n)
                {
                    if (a.a[i][k] == - 1 || b.a[k][j] == - 1)
                        continue ;
                    int idx = t_.create (t_.tr[a.a[i][k]].lsc + t_.tr[b.a[k][j]].lsc ,a.a[i][k] ,b.a[k][j] ,0);
                    t_.chkmnm (c.a[i][j] ,idx);
                }
        
        return c;
    }
    
} g;


Matrix kasumi (Matrix d ,int z) // 矩阵快速幂
{
    if (z == 1)
        return d;
    Matrix t = kasumi (d ,(z >> 1));
    if (z & 1)
        return t * t * d;
    return t * t;
}


signed main()
{
	I AK CSP

    cin >> n >> m >> s >> t >> x >> k;
    rep (i ,1 ,n)
        rep (j ,1 ,n)
            g.a[i][j] = - 1;
    rep (i ,1 ,m)
    {
        int u ,v, w;
        cin >> u >> v >> w;
        g.a[u][v] = t_.create (1 ,0 ,0 ,w);
    } // 叶矩阵（底数矩阵）

    Matrix qaq = kasumi (g ,k);

    if (qaq.a[s][t] == - 1) // 莫有路径
        cout << - 1 << endl;
    else // 有路径
        cout << t_.tr[qaq.a[s][t]].hsh << endl;
        
	return !!!!! ("ShZhao" && "SHzhao");
}
//Code by Lyyq.
//wage.



```


::::

时间复杂度是矩阵快速幂主导的 $O (n ^ 3 \log ^ 2 k)$。空间复杂度是动态运维森林主导的 $O (n ^ 2 \log k)$。
