- 性质：最终路径可以再异或上任意环的权值。
- 证明：从路径上某一点出发到该环上，绕环一圈后再沿原路返回，连接路径和环的边经过两次，不产生贡献。

因此答案可表示为一条从起点到终点的简单路径（不包含环）的权值异或上若干个环的权值。

---


- 性质：简单路径可任取。
- 证明：两条简单路径构成环，即每条简单路径权值都可以看作选择的简单路径权值与对应环权值异或的结果。

---

- 性质：非简单环权值可由若干简单环权值异或得到。
- 证明：比较显然。异或会把简单环重复的部分抵消掉。

---

因此我们只需要预处理任意路径权值及所有简单环的权值，枚举起终点，然后线性基处理即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
#define fi first
#define se second

const int N=502;
struct edge{
    int to,w,id;
};
vector<edge> g[N];
int xr[N];
int vis[N];
vector<int> ve;

void dfs(int u,int lid){
    vis[u]=1;
    for(auto [v,w,id] : g[u]){
        if(id==lid) continue;
        if(vis[v]){
            ve.push_back(xr[u]^xr[v]^w);
            continue;
        }
        xr[v]=xr[u]^w;
        dfs(v,u);
    }
}

int p[12];
void insert(int x){
    for(int i=10; i>=0; i--){
        if((x>>i)&1){
            if(!p[i]){p[i]=x;return ;}
            x^=p[i];
        }
    }
}

signed main(){
    int n,m;cin>>n>>m;
    for(int i=1; i<=m; i++){
        int u,v,w;cin>>u>>v>>w;
        g[u].push_back({v,w,i});
        g[v].push_back({u,w,i});
    }
    int ans=1e9;
    for(int x=1; x<=n; x++){
        for(int i=1; i<=n; i++) vis[i]=0,xr[i]=0;ve.clear();
        dfs(x,0);
        for(int i=0; i<=10; i++) p[i]=0;
        for(int k : ve) insert(k);
        for(int y=1; y<=n; y++){
            int t=xr[y];if(!t) continue;
            for(int i=10; i>=0; i--) t=min(t,t^p[i]);
            ans=min(ans,t);
        }
    }
    if(ans==1e9) cout<<-1;
    else cout<<ans;
    return 0;
}
```
