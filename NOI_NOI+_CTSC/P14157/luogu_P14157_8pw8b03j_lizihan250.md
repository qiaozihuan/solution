笑点解析：求深度最大值的时候因为使用直接赋值而非取最大值喜提一发罚时并和两个队友一起瞪眼一小时。

注意到一次操作一定染的是同一层，所以不妨每一层分开来考虑。

记 $f(u)$ 表示将以 $u$ 为根的子树内目标深度的点全部染色的最小代价。转移方程很简单：要么用 $u$ 自己染掉，代价为 $a_{\Delta dep}$，要么让各个子树分别染掉，代价为 $\sum f(v)$。两者取较小的值即可。这样做是 $O(n^2)$ 的，无法通过此题。

我们考虑链上的情况。容易发现，链上只能取链底的 $f$ 以及中间的点的直接更新代价。由于这部分点的深度是连续的，因此它们与目标点的深度差也是连续的。因此，可以使用 ST 表 $O(1)$ 的完成一次链上的转移。

考虑虚树。枚举目标层，建虚树，压缩链时标记这条链上直接更新的代价的最小值。由于所有层的点数之和为 $O(n)$ 的，故虚树总点数也是 $O(n)$ 的，转移也是 $O(n)$ 的，而建虚树是 $O(n \log n)$ 的，故总时间复杂度为 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int Maxn=100000,Maxp=17;
int T,n,cnt,mxdep,p[Maxn+10],lg[Maxn+10],st[Maxp+3][Maxn+10];
vector<vector<int> > adj;
vector<vector<int> > pt;
vector<int> nw;
vector<vector<pair<int,int> > > vadj;
struct node
{
    int dep,dfn,fa[Maxp+3];
}nums[Maxn+10];
int query(int l,int r)
{
    int x=lg[r-l+1];
    return min(st[x][l],st[x][r-(1<<x)+1]);
}
void dfs(int u,int fa,int dep)
{
    cnt++;
    nums[u].dfn=cnt;
    nums[u].dep=dep;
    mxdep=max(mxdep,dep);
    pt[dep].push_back(u);
    if(dep>0) nums[u].fa[0]=fa;
    for(int i=1;i<=lg[dep];i++)
        nums[u].fa[i]=nums[nums[u].fa[i-1]].fa[i-1];
    for(int v:adj[u])
        if(v!=fa) dfs(v,u,dep+1);
    return;
}
int lca(int u,int v)
{
    if(nums[u].dep>nums[v].dep) swap(u,v);
    while(nums[v].dep>nums[u].dep)
        v=nums[v].fa[lg[nums[v].dep-nums[u].dep]];
    if(u==v) return u;
    for(int i=lg[nums[u].dep];i>=0;i--)
        if((1<<i)<=nums[u].dep&&nums[u].fa[i]!=nums[v].fa[i]) u=nums[u].fa[i],v=nums[v].fa[i];
    return nums[u].fa[0];
}
bool cmp(int x,int y){return nums[x].dfn<nums[y].dfn;}
void build(int dep)
{
    sort(pt[dep].begin(),pt[dep].end(),cmp);
    nw=pt[dep];
    for(int i=1;i<pt[dep].size();i++)
        nw.push_back(lca(pt[dep][i-1],pt[dep][i]));
    nw.push_back(1);
    sort(nw.begin(),nw.end(),cmp);
    nw.erase(unique(nw.begin(),nw.end()),nw.end());
    for(int i=1,l;i<nw.size();i++)
        l=lca(nw[i-1],nw[i]),vadj[l].push_back({nw[i],query(dep-nums[nw[i]].dep,dep-nums[l].dep)});
    return;
}
long long solve(int u,int g)
{
    if(nums[u].dep==g) return p[0];
    long long sum=0;
    for(pair<int,int> v:vadj[u])
        sum+=min(solve(v.first,g),(long long)v.second);
    return min(sum,(long long)p[g-nums[u].dep]);
}
void clear(){for(int x:nw) vadj[x].clear();}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>T;
    while(T--)
    {
        cin>>n;
        for(int i=0;i<n;i++)
            cin>>p[i];
        adj.clear();
        vadj.clear();
        pt.clear();
        adj.resize(n+5);
        vadj.resize(n+5);
        pt.resize(n+5);
        mxdep=cnt=0;
        long long ans=0;
        for(int i=1,u,v;i<n;i++)
        {
            cin>>u>>v;
            adj[u].push_back(v);
            adj[v].push_back(u);
        }
        lg[1]=0;
        for(int i=2;i<=n;i++)
            lg[i]=lg[i>>1]+1;
        for(int i=0;i<n;i++)
            st[0][i]=p[i];
        for(int i=1;(1<<i)<=n;i++)
            for(int j=0;j+(1<<i)-1<n;j++)
                st[i][j]=min(st[i-1][j],st[i-1][j+(1<<(i-1))]);
        dfs(1,0,0);
        for(int i=0;i<=mxdep;i++)
            build(i),ans+=solve(1,i),clear();
        cout<<ans<<"\n";
    }
    return 0;
}
```
