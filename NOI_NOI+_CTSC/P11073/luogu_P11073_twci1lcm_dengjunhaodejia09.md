这道题，发现是有关连通性，发现缩点后一个强连通分量内的点两两可达，那么缩点转化为有向无环图。

拆开两两可达，变为一个点可到拓扑序比它大的点和比它小的能到它，考虑必须要拓扑序的位置一定，不然必然不符合，考虑缩点后根据某知名做法编号为逆拓扑序，正着反着将点加入队列跑拓扑，每次加减反边顺序也和正边相反，此时点的拓扑序若相同，则这个点拓扑序不变。

其次发现若是在正着或反着拓扑时队列中有两个点，则不合法，因为这两点无法互相有一种到达。

做完了。

```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> g[1100006],e[1100006],E[1100006];
int dfn[1100006],Ru[1100006],Col,low[1100006],vis[1100006],Cnt,Id[1100006];

stack<int> S;
void Tarjan(int id){
    Cnt++;
    dfn[id]=Cnt;
    low[id]=Cnt;
    vis[id]=1;
    S.push(id);
    for(int i=0;i<g[id].size();i++){
        int v=g[id][i];
        if(dfn[v]==0){
            Tarjan(v);
            low[id]=min(low[id],low[v]);
        }else if(vis[v]){
            low[id]=min(low[id],dfn[v]);
        }
    }
    if(dfn[id]==low[id]){
        int it=S.top();
        ++Col;
        do{
            it=S.top();
            S.pop();
            Id[it]=Col;
            vis[it]=0;
        }while(it!=id);
    }
}
int ru[1100006],chu[1100006],siz[1100006],Siz[1100006];
bool viss[1100006];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        int x,y;
        cin>>x>>y;
        g[x].push_back(y);
    }
    for(int i=1;i<=n;i++)if(dfn[i]==0)Tarjan(i);
    for(int i=1;i<=n;i++){
        for(int j=0;j<g[i].size();j++){
            int v=g[i][j];
            if(Id[i]==Id[v]){
                continue;
            }
            e[Id[v]].push_back(Id[i]);
            E[Id[i]].push_back(Id[v]);
            Ru[Id[v]]++;
            ru[Id[i]]++;
        }
    }
    queue<int> q,qq;
    for(int i=1;i<=Col;i++){
        vis[i]=1;
        if(ru[i]==0){
            q.push(i);
            if(q.size()>=2){
                vis[i]=0;
            }
        }
        if(Ru[i]==0){
            qq.push(i);
            if(qq.size()>=2){
                vis[i]=0;
            }
        }
    }
    int Cnt=0;
    while(q.size()){
        int id=q.front();
        viss[id]=1;
        Cnt++;
        if(q.size()>=2){
            vis[id]=0;
        }
        siz[id]=Cnt;
        q.pop();
        for(int v:e[id]){
            ru[v]--;
            if(ru[v]==0){
                q.push(v);
                if(q.size()>=2){
                    vis[v]=0;
                }
            }
        }
    }
    Cnt=0;
    while(qq.size()){
        int id=qq.front();
        Cnt++;
        Siz[id]=Cnt;
        viss[id]=1;
        if(qq.size()>=2){
            vis[id]=0;
        }
        qq.pop();
        for(int v:E[id]){
            Ru[v]--;
            if(Ru[v]==0){
                qq.push(v);
                if(qq.size()>=2){
                    vis[v]=0;
                }
            }
        }
    }
    int ans=0;
    for(int i=1;i<=n;i++){
        if(viss[Id[i]] && vis[Id[i]] && (siz[Id[i]]+Siz[Id[i]]-1==Col)){
            ans++;
            // cout<<i<<' '<<'\n';
        }
    }
    cout<<ans;
    return 0;
}
```
