边三连通分量的定义：删掉任意两条边仍然连通的点集。

注意是点集而非导出子图。

考虑边双连通分量如何划分为边三连通分量：

1. 割掉一条没有非树边覆盖的树边。
2. 割掉一条树边和唯一覆盖它的非树边。
3. 割掉两条满足覆盖它们的非树边集合相同的树边。

我们考虑给非树边随机赋权，树边权值就为覆盖它的所有非树边的权值的异或和。那么分割条件变为了：

1. 树边权值为 $0$。
2. 树边权值和某非树边权值相同。
3. 两条树边权值相同。

前两种情况比较好处理，考虑处理情况 3。

我们可以在回溯到某边的时候，判断其子树是否存在哈希值相同的未匹配的边（因为非树边一定是连接某点和其祖先的，所以权值相同的一定是祖先关系），如果有就把两条边中间的连通块当作一个边三连通分量割下来。

分割这个东西我们并不太好处理，考虑同样使用异或哈希。
* 情况 1 和 2 中，用一条边分割树，相当于给一棵子树打上异或标记。
* 情况 3 中，把两条边之间的连通块割下来，相当于打上下两个子树异或标记。

最终哈希值相同的属于同一边三连通分量。

代码：
```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;
mt19937_64 rnd(time(0));
struct edge{int to,id;};
vector<edge>e[500010];
vector<int>E[500010],ans[500010];
int n,m,cntdfn,tot,dfn[500010],Min[500010],p[500010];
ull a[500010],res[500010];
unordered_map<ull,int>mp1,mp2,id;
void dfs1(int now,int fr){
    dfn[now]=++cntdfn;
    for(auto [to,id]:e[now])
        if(id!=fr){
            if(!dfn[to]){
                E[now].push_back(to);
                dfs1(to,id);
                a[now]^=a[to];
            }else if(dfn[to]<dfn[now]){
                ull w=rnd();
                mp1[w]=id;
                a[now]^=w,a[to]^=w;
            }
        }
    if(!a[now]||mp1.count(a[now])){
        ull w=rnd();
        res[now]^=w;
    }else{
        if(mp2.count(a[now])){
            int to=mp2[a[now]];
            ull w=rnd();
            res[to]^=w,
            res[now]^=w;
        }
        mp2[a[now]]=now;
    }
}
void dfs2(int now){
    if(!id.count(res[now])){
        id[res[now]]=++tot;
        p[tot]=tot;
        Min[tot]=1e9;
    }
    int d=id[res[now]];
    Min[d]=min(Min[d],now);
    ans[d].push_back(now);
    for(int to:E[now]){
        res[to]^=res[now];
        dfs2(to);
    }
}
bool cmp(int x,int y){return Min[x]<Min[y];}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1,u,v;i<=m;i++){
        cin>>u>>v;
        e[u].push_back({v,i});
        e[v].push_back({u,i});
    }
    for(int i=1;i<=n;i++)
        if(!dfn[i])
            dfs1(i,0),
            dfs2(i);
    sort(p+1,p+tot+1,cmp);
    cout<<tot<<'\n';
    for(int i=1;i<=tot;i++){
        sort(ans[p[i]].begin(),ans[p[i]].end());
        for(int x:ans[p[i]])cout<<x<<' ';
        cout<<'\n';
    }
    return 0;
}
```
