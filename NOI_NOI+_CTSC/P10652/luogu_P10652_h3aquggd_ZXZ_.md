# P10652 [ROI 2017]题解

## 题意

本题中，我们需要找到一条从 $1$ 号城市到 $n$ 号城市的路径，这条路径需要满足其总长度最小，并且在此条件上路径上相邻两个**换乘点**间**火车上**距离的平方和最大，并输出最短路长度和最大平方和。

## 题解

对于最短路我们直接 dij 就好了。在跑最短路的时候我们记录下前驱，随后建出最短路图，可以发现这是个有向无环图，接着我们考虑如何计算最大平方和。考虑 DP 计算，我们设 $f_{i}$ 表示走到 $i$ 点的最大平方和。那么我们先对我们建出来的最短路图做一个拓扑排序，按照拓扑序来转移。

我们先考虑暴力 DP 怎么做。在最短路图上，我们发现原本完整的一条铁路被分成了很多段，我们把每段作为一条新的铁路。那么每个点 $i$ 可以从和他在同一条铁路上的点 $j$ 转移过来，满足 $j$ 的拓扑序小于 $i$ 就可以转移。转移方程很显然是 $f_{i}=\max(f_{i},f_{j}+(dis_{i}-dis{j})^2)$。

我们考虑怎么优化它。可以想到要用斜率优化，我们将式子拆开得到 $f_{i}=f_{j}+dis_{i}^2-2dis_{i}dis_{j}+dis_{j}^2$。

那么我们可以得到点 $i$ 的斜率为 $2dis_{i}$。接着我们给每一段铁路维护一个凸包，用单调队列实现即可完成转移。

```cpp
#include<bits/stdc++.h>
#define N 2000006
#define int long long
#define pii pair<int,int> 
#define X(i) (dis[i])
#define Y(i) (f[i]+dis[i]*dis[i])
#define K(i) (2*dis[i])
#define Exval(i) (dis[i]*dis[i])
using namespace std;
int n,m,head[N],tot,dis[N],f[N];
vector<int>mn[N],newrw[N];
vector<pii>rw[N];
struct node{int id,pos,w;};
vector<node>pos[N];
struct edge{int nxt,to,w,id;}e[N<<1];
void add(int u,int v,int w,int id){
    e[++tot].nxt=head[u];
    e[tot].to=v;
    e[tot].w=w;
    e[tot].id=id;
    head[u]=tot;
}
double calc(int i,int j){return 1.0*(Y(i)-Y(j))/(X(i)-X(j));}
void debug(){
    puts("asd");
    for(int i=1;i<=m;i++){
        for(auto x:rw[i])
            printf("%lld ",x);
        printf("\n");
    }
    puts("asda");
    for(int i=1;i<=n;i++){
        for(auto x:pos[i])
            printf("{%lld,%lld,%lld}  ",x.id,x.pos,x.w);
        printf("\n");
    }
    puts("asdasd");
}
bool vis[N];
priority_queue<pii,vector<pii>,greater<pii> >q;
void dij(){
    for(int i=1;i<=n;i++)
        dis[i]=1e9;
    dis[1]=0;
    q.push({0,1});
    while(!q.empty()){
        int x=q.top().second;
        q.pop();
        if(vis[x])continue;
        vis[x]=1;
        for(int i=head[x];i;i=e[i].nxt)
            if(dis[e[i].to]>dis[x]+e[i].w){
                dis[e[i].to]=dis[x]+e[i].w;
                mn[e[i].to].clear();
                mn[e[i].to].push_back(x);
                q.push({dis[e[i].to],e[i].to});
            }else if(dis[e[i].to]==dis[x]+e[i].w)mn[e[i].to].push_back(x);
    }
    for(int i=1;i<=n;i++)
        head[i]=0;
    tot=0;
}
int topn[N],cnttop,rd[N];
queue<int>q1;
void topo(){
    q1.push(1);
    while(!q1.empty()){
        int x=q1.front();
        q1.pop();
        topn[++cnttop]=x;
        for(int i=head[x];i;i=e[i].nxt)
            if(rd[e[i].to]){
                rd[e[i].to]--;
                if(rd[e[i].to]==0)q1.push(e[i].to);
            }
    }
}
vector<int>sta[N];
int cntsta;
signed main(){
    // freopen("x.in","r",stdin);
    // freopen("x.out","w",stdout);
    scanf("%lld%lld",&n,&m);
    for(int i=1;i<=m;i++){
        int val,x,y,lst;
        scanf("%lld%lld",&val,&x);
        rw[i].push_back({x,0});
        lst=x;
        for(int j=1;j<=val;j++){
            scanf("%lld%lld",&y,&x);
            add(lst,x,y,i);
            rw[i].push_back({x,y});
            // pos[x].push_back({i,j,y});
            lst=x;
        }
    }
    dij();
    for(int i=2;i<=n;i++)
        for(auto x:mn[i])
            add(x,i,dis[i]-dis[x],-1),rd[i]++;
    topo();
        // puts("asdasdddddddddd");
    for(int i=1;i<=m;i++)
        for(int j=0;j<rw[i].size();j++){
            // printf("%lld %lld %lld\n",rw[i][j].first,rw[i][j].second,cntsta);
            if(j==0){
                ++cntsta;
                newrw[cntsta].push_back(rw[i][j].first);
                pos[rw[i][j].first].push_back({cntsta,(int)(newrw[cntsta].size()-1),0});
            }else{
                if(dis[rw[i][j].first]==dis[rw[i][j-1].first]+rw[i][j].second){
                    newrw[cntsta].push_back(rw[i][j].first);
                    pos[rw[i][j].first].push_back({cntsta,(int)(newrw[cntsta].size()-1),0});
                }else{
                    ++cntsta;
                    newrw[cntsta].push_back(rw[i][j].first);
                    pos[rw[i][j].first].push_back({cntsta,(int)(newrw[cntsta].size()-1),0});
                }
            }
        }
    // for(int i=1;i<=n;i++){
    //     puts("---");
    //     for(auto x:pos[i])printf("{%lld,%lld}  ",x.id,x.pos);
    //     puts("\n");
    // }
    for(int i=1;i<=cnttop;i++){
        int x=topn[i];
        for(auto y:pos[x]){
            if(y.pos){
                // printf("\noooop   %lld %lld %lld\n",x,y.id,sta[y.id].size());
                while(sta[y.id].size()>1&&calc(sta[y.id][sta[y.id].size()-2],sta[y.id][sta[y.id].size()-1])<=(double)K(x))
                    sta[y.id].pop_back();
                if(!sta[y.id].empty()){
                    int j=sta[y.id].back();
                    f[x]=max(f[x],f[j]+(dis[x]-dis[j])*(dis[x]-dis[j]));
                    // printf("??? %lld %lld %lld %lld %lld %lld\n",x,j,f[j],f[x],dis[x],dis[j]);
                }
                // sta[y.id].push_back(x);
            }
                // printf("zxz %lld %lld %lld %lld\n",x,y.id,sta[y.id].size(),y.pos);
            
        }
        for(auto y:pos[x]){
            while(sta[y.id].size()>1&&calc(sta[y.id][sta[y.id].size()-2],sta[y.id][sta[y.id].size()-1])<=calc(sta[y.id][sta[y.id].size()-1],x))
                sta[y.id].pop_back();
            sta[y.id].push_back(x);
        }
        // puts("-----------------------");
    }
    printf("%lld %lld\n",dis[n],f[n]);
}
```
