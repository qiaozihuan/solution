和 flc 思路的查重率达到了 $100\%$。

#

启发式合并板题。

定义 $f_i$ 表示路径 $1 \leftrightarrow i$ 的边权异或和，问题转化为对每个历史版本下的每个连通块，统计 $f$ 值相同的点对个数。

此问题中删边显然严格困难于加边，考虑离线倒着处理所有操作。每次操作中合并两个连通块，分属不同连通块的 $f$ 值相同的点对作贡献。

考虑对每个连通块用 `dsu` 定根，并开 `map` 维护这个过程，使用启发式合并，复杂度 $\mathcal{O}(n \log^2 n)$。

```cpp line-numbers
#include<bits/stdc++.h>
#define N 100002
#define ll long long
using namespace std;
struct Edge{ int F,T; }; vector<Edge> e;
int n,fr,to,wi,num[N],del[N],dsu[N],sz[N];
inline int ask(int x) { return (x==dsu[x])?x:(dsu[x]=ask(dsu[x])); }
ll ans[N];
vector<int> vec[N],wei[N];
map<int,int> mp[N];
inline void dfs(int x,int fa){
    for(int i=0; i<vec[x].size(); i++){
        int y=vec[x][i];
        if(y==fa) continue;
        num[y]=num[x]^wei[x][i];
        dfs(y,x);
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin>>n;
    for(int i=1; i<n; i++){
        cin>>fr>>to>>wi;
        vec[fr].push_back(to);
        vec[to].push_back(fr);
        wei[fr].push_back(wi);
        wei[to].push_back(wi);
        e.push_back({fr,to});
    }
    for(int i=1; i<n; i++) cin>>del[i];
    dfs(1,0);
    for(int i=1; i<=n; i++) mp[i][num[i]]=1, sz[i]=1, dsu[i]=i;
    for(int i=n-1; i>=1; i--){
        int F=ask(e[del[i]-1].F), T=ask(e[del[i]-1].T);
        if(sz[F]>sz[T]) swap(F,T);
        dsu[F]=T; sz[T]+=sz[F]; ans[i]=ans[i+1];
        for(auto j:mp[F]) ans[i]+=1ll*mp[T][j.first]*(j.second), mp[T][j.first]+=j.second;
    }
    for(int i=1; i<=n; i++) cout<<ans[i]<<'\n';
    return 0;
}
```
