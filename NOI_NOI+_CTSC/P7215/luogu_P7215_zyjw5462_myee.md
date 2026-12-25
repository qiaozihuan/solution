### 思路

显然答案可以认为是将若干个城市拼成一个城市后会联通。

考虑如果一个城市被选入答案中，则其对应所有节点构成的**虚树**上的所有城市均需被选择。

我们把这种关系连有向边，然后缩点，那么**无出度的最小 SCC 即为答案**；注意还要减 $1$。

直接连边是 $O(n^2)$ 的，怎么优化？

我们考虑直接倍增优化建图，从而点数、边数均为 $O(n\log n)$ 级别的。

注意倍增优化建图时的虚点贡献不能被计入答案中。

总复杂度 $O(n\log n)$。

### Code

这份实现的常数很大。

```cpp
const uint B=17;
uint F[B+1][200005],Dfn[200005],Dep[200005],n,k;
std::vector<uint>Way[200005],P[200005];
uint To[28000005],Last[28000005],End[4000005],REnd[4000005],cnt;
inline voi insert(uint u,uint v)
{
    Last[cnt]=End[u],To[cnt]=v,End[u]=cnt++;
    Last[cnt]=REnd[v],To[cnt]=u,REnd[v]=cnt++;
}
voi dfs(uint p,uint f)
{
    static uint cnt=0;Dfn[p]=cnt++,F[0][p]=f;
    for(uint i=1;(1u<<i)<=Dep[p]+1;i++)
        F[i][p]=F[i-1][F[i-1][p]],insert(i*n+k+p,(i-1)*n+k+p),insert(i*n+k+p,(i-1)*n+k+F[i-1][p]);
    for(auto s:Way[p])if(s!=f)Dep[s]=Dep[p]+1,dfs(s,p);
}
uint lca(uint u,uint v)
{
    if(Dep[u]<Dep[v])std::swap(u,v);
    for(uint i=B;~i;i--)if(Dep[u]-Dep[v]>=(1u<<i))u=F[i][u];
    if(u==v)return u;
    for(uint i=B;~i;i--)if(F[i][u]!=F[i][v])u=F[i][u],v=F[i][v];
    return F[0][u];
}
bol G[4000005];uint S[4000005],Id[4000005],Cnt[4000005];
voi dfs1(uint p)
{
    static uint cnt=0;
    G[p]=true;
    for(uint e=End[p];~e;e=Last[e])if(!G[To[e]])dfs1(To[e]);
    S[cnt++]=p;
}
voi dfs2(uint p,uint c)
{
    G[p]=false,Cnt[Id[p]=c]+=p<k;
    for(uint e=REnd[p];~e;e=Last[e])if(G[To[e]])dfs2(To[e],c);
}
int main()
{
#ifdef MYEE
    freopen("QAQ.in","r",stdin);
    freopen("QAQ.out","w",stdout);
#endif
    scanf("%u%u",&n,&k);
    for(uint i=0;i<n*B+k;i++)End[i]=REnd[i]=-1;
    for(uint i=1,u,v;i<n;i++)scanf("%u%u",&u,&v),Way[--u].push_back(--v),Way[v].push_back(u);
    for(uint i=0,v;i<n;i++)scanf("%u",&v),P[--v].push_back(i),insert(i+k,v);
    dfs(0,0);
    for(uint i=0;i<k;i++)
    {
        std::sort(P[i].begin(),P[i].end(),[&](uint a,uint b){return Dfn[a]<Dfn[b];});
        for(uint j=1,u,v,r;j<P[i].size();j++)
        {
            r=lca(u=P[i][j-1],v=P[i][j]);
            for(uint t=B;~t;t--)if(Dep[u]-Dep[r]>=(1u<<t))insert(i,t*n+k+u),u=F[t][u];
            for(uint t=B;~t;t--)if(Dep[v]-Dep[r]>=(1u<<t))insert(i,t*n+k+v),v=F[t][v];
            insert(i,k+r);
        }
    }
    for(uint i=0;i<n*B+k;i++)if(!G[i])dfs1(i);
    uint c=0;
    for(uint i=n*B+k-1;~i;i--)if(G[S[i]])dfs2(S[i],c++);
    for(uint i=0;i<cnt;i+=2)if(Id[To[i]]!=Id[To[i|1]])Cnt[Id[To[i|1]]]=0;
    uint ans=-1;
    while(c--)_min(ans,Cnt[c]-1);
    printf("%u\n",ans);
    return 0;
}
```
