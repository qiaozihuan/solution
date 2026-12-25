### 思路

给你一棵树，每个点 $u$ 有两个权值：染红色得 $c_u$，染蓝色得 $p_u$。每次询问一条路径 $u \to v$，你需要按顺序给路径上的点染色，规则是：**任何时刻已染红色点数减去已染蓝色点数的差 $d$ 必须满足 $d \in \{-2,-1,0,1,2\}$**。目标：最大化 $\sum_{\text{红点}} c_u + \sum_{\text{蓝点}} p_u$。

因为路径是顺序的，相当于处理一个序列。设 $dp[d]$ 表示当前差值 $d$ 时能得到的最大总分，初始 $dp[0]=0$，其余 $dp[d]=-\infty$。每遇到一个点 $u$，可以：

- 染红：$d' = d+1$（需 $d+1 \le 2$），得分加 $c_u$；
- 染蓝：$d' = d-1$（需 $d-1 \ge -2$），得分加 $p_u$。

转移就是取 $\max$。但路径太长，不能一个一个做。

注意到 $d$ 只有 5 种取值，转移是线性的，可以写成矩阵形式。定义 $5\times5$ 的矩阵 $M_u$，其中
$$
(M_u)_{d,d'} = \begin{cases}
c_u, & \text{若 } d' = d+1 \le 2, \\
p_u, & \text{若 } d' = d-1 \ge -2, \\
-\infty, & \text{否则}.
\end{cases}
$$
矩阵乘法定义为 $\max$ 加法半环上的乘法：
$$
(A \cdot B)_{i,j} = \max_{k} (A_{i,k} + B_{k,j}).
$$
初始行向量 $\mathbf{v}_0 = [-\infty, -\infty, 0, -\infty, -\infty]$（对应 $d=-2,-1,0,1,2$，$d=0$ 在位置 $2$）。那么整条路径的转移就是 $\mathbf{v} = \mathbf{v}_0 \cdot M_{u_1} M_{u_2} \cdots M_{u_k}$，答案就是 $\max_j \mathbf{v}_j$。

现在要快速求树上路径的顺序矩阵乘积。用树链剖分，把每个点的矩阵放在它的 DFS 序位置上。线段树每个节点维护两个矩阵：`fwd`（从左到右乘）和 `rev`（从右到左乘）。对于一条路径 $u \to v$，先求 LCA $w$。

- 上行段 $u \to w$：每次取一段重链，区间 $[l,r]$（$l\le r$），但实际遍历方向是 $r \to l$，所以用 `rev` 矩阵。
- 下行段 $w \to v$：每次取一段重链，区间 $[l,r]$，方向是 $l \to r$，用 `fwd` 矩阵。注意下行段要跳过 $w$ 本身，且收集到的矩阵顺序是反的（从 $v$ 往 $w$ 的方向），最后需要倒序合并。

最后用 $\mathbf{v}_0$ 乘总矩阵，取最大值输出。

复杂度：预处理 $O(n\log n)$，单次询问也是 $O(\log^2 n )$ 级别的，常数也还好。

---

### AC Code 

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
struct IO
{
    char buf[1<<20],*p,*pp;
    IO():p(buf),pp(buf){}
    #define gc() (p==pp&&(pp=buf+fread(buf,1,1<<20,stdin),p=buf),p==pp?EOF:*p++)
    template<typename T>IO&operator>>(T&x){x=0;char c=gc();bool f=0;while(c<'0'||c>'9')f|=(c=='-'),c=gc();while(c>='0'&&c<='9')x=x*10+(c^48),c=gc();if(f)x=-x;return*this;}
}io;
#define cin io
const int N=1e5+5;
const ll INF=1e18;
int n,q,cnt;
int c[N],p[N];
int fa[N],dep[N],sz[N],son[N],top[N],dfn[N],rnk[N];
vector<int> G[N];
struct Mat
{
    ll a[5][5];
    Mat()
    {
        for(int i=0;i<5;i++) for(int j=0;j<5;j++) a[i][j]=-INF;
    }
    static Mat I()
    {
        Mat res;
        for(int i=0;i<5;i++) res.a[i][i]=0;
        return res;
    }
    Mat operator*(const Mat&o)const
    {
        Mat res;
        for(int i=0;i<5;i++)
            for(int k=0;k<5;k++)
                if(a[i][k]!=-INF)
                    for(int j=0;j<5;j++)
                        if(o.a[k][j]!=-INF)
                            if(a[i][k]+o.a[k][j]>res.a[i][j]) res.a[i][j]=a[i][k]+o.a[k][j];
        return res;
    }
};
Mat getMat(int u)
{
    Mat M;
    for(int d=0;d<5;d++)
    {
        if(d<4) M.a[d][d+1]=c[u];
        if(d>0) M.a[d][d-1]=p[u];  
    }
    return M;
}
Mat a[N];
struct Seg
{
    #define ls u<<1
    #define rs u<<1|1
    Mat fwd[N<<2],rev[N<<2];
    void build(int u,int l,int r)
    {
        if(l==r)
        {
            fwd[u]=rev[u]=a[l];
            return;
        }
        int mid=(l+r)>>1;
        build(ls,l,mid);
        build(rs,mid+1,r);
        fwd[u]=fwd[ls]*fwd[rs];
        rev[u]=rev[rs]*rev[ls];
    }
    Mat query_fwd(int u,int l,int r,int ql,int qr)
    {
        if(ql<=l&&r<=qr) return fwd[u];
        int mid=(l+r)>>1;
        if(qr<=mid) return query_fwd(ls,l,mid,ql,qr);
        if(ql>mid) return query_fwd(rs,mid+1,r,ql,qr);
        return query_fwd(ls,l,mid,ql,qr)*query_fwd(rs,mid+1,r,ql,qr);
    }
    Mat query_rev(int u,int l,int r,int ql,int qr)
    {
        if(ql<=l&&r<=qr) return rev[u];
        int mid=(l+r)>>1;
        if(qr<=mid) return query_rev(ls,l,mid,ql,qr);
        if(ql>mid) return query_rev(rs,mid+1,r,ql,qr);
        return query_rev(rs,mid+1,r,ql,qr)*query_rev(ls,l,mid,ql,qr);
    }
}seg;
int lca(int u,int v)
{
    while(top[u]!=top[v])
    {
        if(dep[top[u]]<dep[top[v]]) swap(u,v);
        u=fa[top[u]];
    }
    return dep[u]<dep[v]?u:v;
}
void dfs1(int u,int f)
{
    fa[u]=f; dep[u]=dep[f]+1; sz[u]=1; son[u]=0;
    for(int v:G[u])
    {
        if(v==f) continue;
        dfs1(v,u);
        sz[u]+=sz[v];
        if(sz[v]>sz[son[u]]) son[u]=v;
    }
}
void dfs2(int u,int t)
{
    top[u]=t; dfn[u]=++cnt; rnk[cnt]=u;
    if(son[u]) dfs2(son[u],t);
    for(int v:G[u]) if(v!=fa[u]&&v!=son[u]) dfs2(v,v);
}
int main()
{
    cin>>n>>q;
    for(int i=1;i<=n;i++) cin>>c[i];
    for(int i=1;i<=n;i++) cin>>p[i];
    for(int i=1;i<n;i++)
    {
        int u,v; cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    dfs1(1,0);
    dfs2(1,1);
    for(int i=1;i<=n;i++) a[dfn[i]]=getMat(i);
    seg.build(1,1,n);
    while(q--)
    {
        int u,v; cin>>u>>v;
        int w=lca(u,v);
        Mat res=Mat::I();
        int x=u;
        while(top[x]!=top[w])
        {
            int l=dfn[top[x]],r=dfn[x];
            res=res*seg.query_rev(1,1,n,l,r);
            x=fa[top[x]];
        }
        int l=dfn[w],r=dfn[x];
        if(l<=r) res=res*seg.query_rev(1,1,n,l,r);
        vector<Mat> segs;
        int y=v;
        while(top[y]!=top[w])
        {
            int l=dfn[top[y]],r=dfn[y];
            segs.push_back(seg.query_fwd(1,1,n,l,r));
            y=fa[top[y]];
        }
        if(y!=w)
        {
            int l=dfn[w]+1,r=dfn[y];
            if(l<=r) segs.push_back(seg.query_fwd(1,1,n,l,r));
        }
        for(int i=segs.size()-1;i>=0;i--) res=res*segs[i];
        ll ans=-INF;
        for(int j=0;j<5;j++) 
            if(res.a[2][j]>ans) ans=res.a[2][j];
        printf("%lld\n",ans);
    }
    return 0;
}
```
