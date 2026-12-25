深刻地认识到自己根本没学会点分治。

考虑朴素的暴力怎么做：枚举一个点作为根，考虑求出令这个点的颜色全部连通所需要的最少合并次数。维护一个队列，每次将队首的父亲塞进队列，如果这使得队列里出现了一个新颜色，则将这个颜色的所有点塞进队列。记录过程中访问过的颜色个数，单次复杂度线性，总复杂度 $\mathcal{O}(n^2)$。

贪心，发现有这样一条神奇的性质：如果以 $y$ 为根时选到了颜色 $x$，则以 $x$ 为根的答案一定不会更劣。

换句话说：如果我们在统计点 $x$ 时发现要选颜色 $y$，但我们已经知道了以 $y$ 为根的答案，则无需继续统计这个 $x$。

考虑点分治。对于每个分治重心，我们只考虑它子树内的答案。如果有与根同色却不在子树内的点存在，这代表着更优的答案已经在之前的分治过程中被统计，满足上述情况，可以直接舍掉。

时间复杂度 $\mathcal{O}(n\log n)$。

```cpp
const int N=2e5+5,inf=1e9;
int n,m,col[N];
vector<int> e[N],t[N];
int S,rt,vis[N],ans=inf,siz[N],fa[N];
int in[N],mx[N],Vs[N],vc[N];
void getrt(int u,int ff)
{
    siz[u]=1,fa[u]=ff; mx[u]=0;
    for(auto v:e[u]) if((v^ff)&&!vis[v])
    {
        getrt(v,u);
        mx[u]=max(mx[u],siz[v]);
        siz[u]+=siz[v];
    }
    mx[u]=max(mx[u],S-siz[u]);
    if(mx[u]<mx[rt]) rt=u;
}
queue<int> q;
void dfs(int u,int ff,int qwq)
{
    Vs[u]=qwq,in[u]=0,fa[u]=ff;
    for(auto v:e[u]) if(v!=ff&&!vis[v]) dfs(v,u,qwq);
} 
il int calc(int u)
{
    dfs(u,0,u);
    queue<int> q; q.push(u),in[u]=1;
    int res=0;
    while(!q.empty())
    {
        int x=q.front(); q.pop();
        if(x!=u&&!in[fa[x]]) in[fa[x]]=1,q.push(fa[x]);
        if(vc[col[x]]==u) continue;
        res++,vc[col[x]]=u;
        for(auto v:t[col[x]]) 
        {
            if(Vs[v]!=u) return inf;
            if(!in[v]) in[v]=1,q.push(v);
        }
    }
    return res;
}
void solve(int u)
{
    vis[u]=1; ans=min(ans,calc(u));
    for(auto v:e[u]) if(!vis[v])
    {
        getrt(v,0),S=siz[v],rt=0; getrt(v,0);
        solve(rt);
    }
}   
int main()
{
    n=read(),m=read();
    for(int i=1;i<n;i++)
    {
        int u=read(),v=read();
        e[u].push_back(v),e[v].push_back(u);
    }
    for(int i=1;i<=n;i++) col[i]=read(),t[col[i]].push_back(i);
    S=n,mx[0]=inf,rt=0; getrt(1,0);
    solve(rt);
    printf("%d\n",ans-1);
    return 0;
}
```
