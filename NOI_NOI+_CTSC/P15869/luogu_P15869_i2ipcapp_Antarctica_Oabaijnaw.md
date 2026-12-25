达芬。

要形成欧拉回路，显然每个点的度是偶数，不然直接输出 -1 完事。

同时，对于一个点其相连的边，一定能两两匹配表示从某条边到达这个点则从另一条边离开。为了保证没有 $x\to y\to x$ 状物，我们需要保证这些匹配边不是重边。

显然一个度为 $d$ 的点，如果有大于 $\frac{d}{2}$ 条边连接同一个点，那么就 GG 了，两两匹配之后一定有一对边同时连接那个点。

否则我们一定能找到某个解，构造方式如下：

我们先匹配，具体来说将邻接表排序，然后把第 $i$ 条边和第 $i+\frac{d}{2}$ 条边匹配，为了维护匹配关系我们开个无向图 $G_e$，将边作为节点，每次将 $e_i$ 和 $e_{i+\frac{d}{2}}$ 相连即可。

注：此后所称两条边**相邻**，指两条边所代表的节点在 $G_e$ 中相邻。

手玩一下我们发现我们得到了边之间组成的无向图一定构成一个个环，因为每条边代表的点的度数一定为 2（这条边所连接的两个点都有另一条边与其匹配）。同时每对相邻的边必定属于同一个环。

显然随便 dfs 一下就能把这些环搞出来。现在我们考虑如何把这些环合并。

我们用并查集维护环之间的合并关系。枚举每个点 $i$ 的邻接表中相邻的两条边 $e_1,e_3$，分别连接点 $u1,u2$，找出这两条边相邻的另外两条边 $e_2,e_4$，分别连接点 $v_1,v_2$，满足 $e_1,e_2$ 相邻，$e_3,e_4$ 相邻，这四条边至多归属两个环。如果这两个环事先已经合并则不管，否则我们考虑如何合并。

![](https://cdn.luogu.com.cn/upload/image_hosting/3iv5zzi1.png?)

注：此图只是示意图，实际上除了 $e_1,e_2$ 相邻非重边，$e_3,e_4$ 相邻非重边，其余边之间都可能是重边。同时 $u_1,v_1$、$u_2,v_2$ 之间都有环路，只是没表示出来。

显然有两种方案可以合并两个环：（加边、删边都是在 $G_e$ 上操作）加边 $(e_1,e_3)$,$(e_2,e_4)$，同时删掉原来的无向边 $(e_1,e_2)$ 与 $(e_3,e_4)$；加边 $(e_1,e_4)$,$(e_2,e_3)$，同时删掉原来的无向边 $(e_1,e_2)$ 与 $(e_3,e_4)$。

一定有至少一种方案可行，如果第一种加边方案 $(e_1,e_3)$,$(e_2,e_4)$ 中有任意一对是重边，那么第二种方案 $(e_1,e_4)$,$(e_2,e_3)$ 一定没有重边。因为若两种方案都有重边，则 $(e_1,e_2)$ 或 $(e_3,e_4)$ 中一定有一对是重边，矛盾。第二种方案有任意一对是重边的情况类似。

同时合并两个环在并查集上的节点即可。

最后我们发现这些环被合并成了一个大环，dfs 找出来再输出即可。

然后你发现这玩意是达芬，Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
int c,t,n,m;
pair<int,int>e[1000005];
vector<pair<int,int>>g[1000005];
int adj[1000005][2];/*Ge*/
int siz[1000005];
int bel[1000005];
int ccnt;
void dfs(int u){/*找环*/
    if(!bel[u])bel[u]=ccnt;
    if(!bel[adj[u][0]])dfs(adj[u][0]);
    if(!bel[adj[u][1]])dfs(adj[u][1]);
}
inline bool intersect(int a,int b,int u){/*边a,b是否在点u相交*/
    return (e[a].first==u||e[a].second==u)&&(e[b].first==u||e[b].second==u);
}
inline int findoth(int x,int u){/*边x除u以外相连的另一个点*/
    return e[x].first==u?e[x].second:e[x].first;
}
inline int findtwin(int x,int u){/*与边x在Ge上相邻且在点u相交的边*/
    if(e[adj[x][0]].first==u||e[adj[x][0]].second==u)return adj[x][0];
    if(e[adj[x][1]].first==u||e[adj[x][1]].second==u)return adj[x][1];
}
inline int findsect(int a,int b){/*边a,b相交的点*/
    if(e[a].first==e[b].first)return e[a].first;
    else if(e[a].first==e[b].second)return e[a].first;
    else if(e[a].second==e[b].first)return e[a].second;
    else if(e[a].second==e[b].second)return e[a].second;
}
int fa[1000005];
inline int find(int x){/*并查集*/
    if(x==fa[x])return x;
    return fa[x]=find(fa[x]);
}
vector<int>elist;
bool vise[1000005];
void calc(int u){/*找大环*/
    vise[u]=true;
    elist.push_back(u);
    if(!vise[adj[u][0]])calc(adj[u][0]);
    if(!vise[adj[u][1]])calc(adj[u][1]);
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>c>>t;
    while(t--){
        cin>>n>>m;
        for(int i=1;i<=n;i++)g[i].clear();
        for(int i=1;i<=m;i++){
            siz[i]=0;
            cin>>e[i].first>>e[i].second;
            g[e[i].first].push_back({e[i].second,i});
            g[e[i].second].push_back({e[i].first,i});
        }
        bool flag=true;
        for(int i=1;i<=n;i++){
            if(g[i].size()&1){
                flag=false;
                cout<<"-1\n";
                break;
            }
            sort(g[i].begin(),g[i].end());
            int len=g[i].size();
            for(int j=0;j<len/2;j++){
                if(g[i][j].first==g[i][j+len/2].first){
                    flag=false;
                    cout<<"-1\n";
                    break;
                }
                int u=g[i][j].second,v=g[i][j+len/2].second;
                adj[u][siz[u]++]=v;
                adj[v][siz[v]++]=u;
            }
            if(!flag)break;
        }
        if(!flag)continue;
        ccnt=0;
        for(int i=1;i<=m;i++)bel[i]=0;
        for(int i=1;i<=m;i++){
            if(!bel[i]){
                bel[i]=++ccnt;
                dfs(i);
            }
        }
        for(int i=1;i<=ccnt;i++)fa[i]=i;
        for(int i=1;i<=n;i++){
            for(int j=1;j<g[i].size();j++){
                int e1=g[i][j-1].second,e3=g[i][j].second;
                int e2=findtwin(e1,i),e4=findtwin(e3,i);
                int bel1=bel[e1],bel2=bel[e3];
                int f1=find(bel1),f2=find(bel2);
                if(f1==f2)continue;
                int u1=findoth(e1,i),v1=findoth(e2,i),u2=findoth(e3,i),v2=findoth(e4,i);
                if(u1!=v2&&u2!=v1){
                    if(adj[e1][0]==e2)adj[e1][0]=e4;
                    else adj[e1][1]=e4;
                    if(adj[e2][0]==e1)adj[e2][0]=e3;
                    else adj[e2][1]=e3;
                    if(adj[e3][0]==e4)adj[e3][0]=e2;
                    else adj[e3][1]=e2;
                    if(adj[e4][0]==e3)adj[e4][0]=e1;
                    else adj[e4][1]=e1;
                }else if(u1!=u2&&v1!=v2){
                    if(adj[e1][0]==e2)adj[e1][0]=e3;
                    else adj[e1][1]=e3;
                    if(adj[e2][0]==e1)adj[e2][0]=e4;
                    else adj[e2][1]=e4;
                    if(adj[e3][0]==e4)adj[e3][0]=e1;
                    else adj[e3][1]=e1;
                    if(adj[e4][0]==e3)adj[e4][0]=e2;
                    else adj[e4][1]=e2;
                }
                fa[f1]=f2;
            }
        }
        for(int i=1;i<=m;i++)vise[i]=false;
        elist.clear();
        calc(1);
        int st=findsect(elist[0],elist[1]);
        cout<<findoth(elist[0],st)<<" ";
        for(int i=0;i<elist.size();i++){
            cout<<findsect(elist[i],(i+1==elist.size()?elist[0]:elist[i+1]))<<" ";
        }
        cout<<"\n";
    }
}
```
