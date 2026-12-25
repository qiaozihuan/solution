不是很难想的题。

考虑把路径拉出来，在序列上 DP。设 $f(u,0/1)$ 表示当前到达了结点 $u$，不在（在）船上的最小时间。

设当前点是 $u$，下一个点是 $v$，这个 DP 的转移是简单的（其中 $w'$ 是水流速度）：
$$
f(v,0)=\max(f(u, 0)+w, f(u, 1)+w)\\
f(v,1)=\max(f(u, 0)+L+w', f(u, 1)+w')
$$
写成矩阵形式（矩阵乘法是广义的）：
$$
\begin{pmatrix}
f(u, 0) & f(u, 1)
\end{pmatrix}
\begin{pmatrix}
w & L+w' \\
w & w' \\
\end{pmatrix}
=
\begin{pmatrix}
f(v, 0) & f(v, 1)
\end{pmatrix}
$$
搬到树上，可以使用树上倍增维护向上、向下两个方向的矩阵乘积。

```cpp
// P7359 「JZOI-1」旅行
#include <cstdio>
#include <iostream>
#define ll long long
#define rep(i, s, t) for(int i=s; i<=t; ++i)
#define debug(x) cerr<<#x<<":"<<x<<endl;
const int N=200010, lg=18; ll inf=0x3f3f3f3f3f3f3f3f;
using namespace std;
char buf[1<<23], *p1=buf, *p2=buf;
#define gc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline int read()
{
    int x=0, f=1; char c=gc();
    while(c<'0' || c>'9') c=='-' && (f=-1), c=gc();
    while('0'<=c && c<='9') x=(x<<3)+(x<<1)+c-'0', c=gc();
    return x*f;
}

int n, L, T;
struct edge {int v, w, x, n;} e[N+N]; int hd[N], tot;
void add(int u, int v, int w, int x)
{
    e[++tot]={v, w, x, hd[u]}, hd[u]=tot;
}
struct mat
{
    ll a[2][2];
    mat() {a[0][0]=a[0][1]=a[1][0]=a[1][1]=inf;}
    void E() {a[0][0]=a[1][1]=0;}
    ll *operator[] (int i) {return a[i];}
} up[N][20], dn[N][20];
mat operator *(mat a, mat b)
{
    mat c;
    rep(i, 0, 1) rep(j, 0, 1) rep(k, 0, 1)
        c[i][j]=min(c[i][j], a[i][k]+b[k][j]);
    return c;
}
int d[N], f[N][20];
void dfs(int u, int fa)
{
    d[u]=d[fa]+1; f[u][0]=fa;
    rep(i, 1, lg)
    {
        f[u][i]=f[f[u][i-1]][i-1];
        dn[u][i]=dn[f[u][i-1]][i-1]*dn[u][i-1];
        up[u][i]=up[u][i-1]*up[f[u][i-1]][i-1];
    }
    for(int i=hd[u]; i; i=e[i].n) if(e[i].v!=fa)
    {
        int v=e[i].v, w=e[i].w, x=e[i].x;
        dn[v][0][0][0]=w, dn[v][0][0][1]=L+w+x;
        dn[v][0][1][0]=w, dn[v][0][1][1]=w+x;
        up[v][0][0][0]=w, up[v][0][0][1]=L+w-x;
        up[v][0][1][0]=w, up[v][0][1][1]=w-x;
        dfs(v, u);
    }
}
mat lca(int u, int v)
{
    mat Up, Dn; Up.E(), Dn.E();
    for(int i=lg; i>=0; i--) if(d[f[u][i]]>=d[v])
    {
        Up=Up*up[u][i];
        u=f[u][i];
    }
    for(int i=lg; i>=0; i--) if(d[f[v][i]]>=d[u])
    {
        Dn=dn[v][i]*Dn;
        v=f[v][i];
    }
    if(u==v) return Up*Dn;
    for(int i=lg; i>=0; i--) if(f[u][i]!=f[v][i])
    {
        Up=Up*up[u][i];
        Dn=dn[v][i]*Dn;
        u=f[u][i], v=f[v][i];
    }
    Up=Up*up[u][0];
    Dn=dn[v][0]*Dn;
    return Up*Dn;
}

int main()
{
#ifdef Jerrywang
    freopen("in.txt", "r", stdin);
#endif
    n=read(), L=read(), T=read();
    rep(i, 1, n-1)
    {
        int u=read(), v=read(), w=read(), x=read(), op=read();
        add(u, v, w, op?-x:x);
        add(v, u, w, op?x:-x);
    }
    dfs(1, 0);
    while(T--)
    {
        int u=read(), v=read();
        mat ret=lca(u, v);
        mat ori; ori[0][0]=0, ori[0][1]=L;
        ori=ori*ret;
        printf("%lld\n", min(ori[0][0], ori[0][1]));
    }

    return 0;
}
```
