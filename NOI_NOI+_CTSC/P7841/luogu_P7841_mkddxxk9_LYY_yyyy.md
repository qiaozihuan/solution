选定第一条边后变为两棵树的独立游戏。我们考虑如何计算定根之后的答案。考虑计算每个点的 sg 函数，对于每个点 $u$，枚举其所有后代 $o$，由于链的 sg 函数为链长除以二的余数（归纳简单证明），有转移 $sg_u=\operatorname{mex}(sg_{o}\oplus (dep_o-dep_u-1)\operatorname{mod}2)$，具体操作为选择 $o$ 的父亲边，就分为了 $o$ 子树以及 $u$ 到 $o$ 的父亲的链两个独立游戏。

直接实现这个是 $O(n^2)$ 的，难以优化。考察这个转移的性质。考虑 $u$ 的一个儿子 $v$，设 $sg_v=2k/2k+1$。若 $sg_v=2k+1$，那么对于所有 $0\le s \le 2k-1$，在 $v$ 的后代中一定存在一个点 $o$ 满足 $sg_o\oplus (dep_o-dep_v-1)\operatorname{mod}2=s$。此时有 $sg_o\oplus(dep_o-dep_u-1)\operatorname{mod}2=s\oplus 1$，由于 $0\le s\le 2k-1$ 内的 $s$ 与 $s\oplus 1$ 两两配对，所以 $u$ 也有 $[0,2k-1]$ 的后继状态。如果 $u$ 在该子树内有 $2k$ 的后继状态，那么 $v$ 选择这个点就可以得到 $2k+1$，与 $sg_v=2k+1$ 矛盾。若 $sg_v=2k$ 是类似的。于是一个 $v$ 能给 $u$ 带来 $[0,2k-1]\cup sg_v$ 的后继状态。由于这个性质，我们可以得到 $\lfloor\frac{sg_u}{2}\rfloor\ge \lfloor\frac{sg_v}{2}\rfloor$，所以 $v$ 不可能带来 $\ge 2(k+1)$ 的后继状态。

根据这个观察，可以发现 $sg_u$ 的值只与其儿子的 sg 函数最大值 $mx$ 以及严格次大值 $dx$ 相关。若两者分别为 $2k+1$ 与 $2k$，那么 $sg_u=2(k+1)$，否则 $sg_u=mx\oplus 1$。这样就解决了定根的情况。这个形式换根是容易的，记录一下每个点只考虑前缀后缀的儿子时的 $mx$ 和 $dx$，换根时合并一下即可。时间复杂度 $O(n)$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define ll long long
#define sz(x) ((int)x.size())
#define all(x) x.begin(),x.end()
using namespace std;
const int N=5e5+10;
int n,sg[N],ans=0;
vector<int> g[N];
struct node
{
    int mx,dx;
    friend node operator + (const node &a,const node &b)
    {
        if(a.mx>b.mx) return {a.mx,max(b.mx,a.dx)};
        else if(a.mx==b.mx) return {b.mx,max(a.dx,b.dx)};
        else return {b.mx,max(a.mx,b.dx)};
    }
};
vector<node> p[N],h[N];
void dfs(int now,int fa)
{
    node op={-1,-1};
    for(auto to:g[now])
    {
        if(to==fa) continue;
        dfs(to,now);
        op=op+(node){sg[to],-1};
        p[now].pb(op);
    }
    op={-1,-1};
    for(int i=sz(g[now])-1;i>=0;i--)
    {
        int to=g[now][i];
        if(to==fa) continue;
        op=op+(node){sg[to],-1};
        h[now].pb(op);
    }
    if(op.mx==-1) sg[now]=0;
    else if(op.dx==-1) sg[now]=op.mx^1;
    else if(op.mx/2==op.dx/2) sg[now]=op.mx+1;
    else sg[now]=op.mx^1;
}
void dfs1(int now,int fa)
{
    int d1=-1,d2=sz(h[now])-2;
    for(auto to:g[now])
    {
        if(to==fa) continue;
        node op={-1,-1};
        if(d1>=0) op=op+p[now][d1];
        if(d2>=0) op=op+h[now][d2];
        d1++,d2--;
        op=op+(node){sg[fa],-1};
        int w;
        if(op.mx==-1) w=0;
        else if(op.dx==-1) w=op.mx^1;
        else if(op.mx/2==op.dx/2) w=op.mx+1;
        else w=op.mx^1;
        if((w^sg[to])==0) ans=1;
        int re=sg[now];
        sg[now]=w;
        dfs1(to,now);
        sg[now]=re;
    }
}
void solve()
{
    cin>>n;
    ans=0;
    for(int i=1;i<=n;i++) g[i].clear(),p[i].clear(),h[i].clear();
    int u,v,x,y;
    typedef pair<int,int> pii;
    for(int i=1;i<n;i++) cin>>u>>v,g[u].pb(v),g[v].pb(u),x=u,y=v;
    dfs(x,y),dfs(y,x);
    if((sg[x]^sg[y])==0) ans=1;
    dfs1(x,y),dfs1(y,x);
    if(ans) cout<<"Play now\n";
    else cout<<"Restart\n";
}
int main()
{
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    int t;cin>>t;
    while(t--) solve();
    return 0;
}
```
