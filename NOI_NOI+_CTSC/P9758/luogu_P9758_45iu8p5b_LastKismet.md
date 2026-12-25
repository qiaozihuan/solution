# Sol
考虑可操作的边的条件，它需要被所有最短路经过，同时存在不经过它的次短路。当然次短路长恰为最短路加一。

对于前者，我们考虑建出最短路图，那么所有割边均满足该条件；类似的，对于后者，我们建出次短路图，值得注意的是，次短路图上源点到汇点的所有路径并非全为次短路，但是割边仍然具有充要性质。因此跑两遍 dijkstra 和 tarjan 即可。
# Code
```cpp
const int N=3e5+5;

int n,m;
vec<pil> g[N];

ll dis[N],sid[N],dis2[N],sid2[N];
void dij(int s,ll dis[],ll dis2[]){
    rep(i,1,n)dis[i]=dis2[i]=INF;
    dis[s]=0;lrheap<pli> pq;pq.push({0,s});
    while(pq.size()){
        auto [d,x]=pq.top();pq.pop();
        if(d==dis[x]){
            for(auto [y,w]:g[x])
                if(dis[y]>dis[x]+w)dis2[y]=dis[y],dis[y]=dis[x]+w,pq.push({dis[y],y});
                else if(dis[y]!=dis[x]+w&&dis2[y]>dis[x]+w)dis2[y]=dis[x]+w,pq.push({dis2[y],y});
        }else if(d==dis2[x]){
            for(auto [y,w]:g[x])if(dis2[y]>dis2[x]+w)dis2[y]=dis2[x]+w,pq.push({dis2[y],y});
        }
    }
}

vec<pii> es;

map<pii,int> id;

int ecnt;
int hd[N],ne[N<<1],to[N<<1];
inline void adde(int a,int b){ne[ecnt]=hd[a];hd[a]=ecnt,to[ecnt]=b;++ecnt;}

vec<int> G[N];
int dcnt,dfn[N],low[N];
stack<int> stk;int scnt,scc[N];
void tarjan(int x,int fa){
    dfn[x]=low[x]=++dcnt;
    stk.push(x);
    for(auto y:G[x])if(y!=fa)
        if(!dfn[y])tarjan(y,x),chmin(low[x],low[y]);
        else chmin(low[x],dfn[y]);
    if(low[x]>=dfn[x]){
        ++scnt;
        while(1){
            int tp=stk.top();stk.pop();
            scc[tp]=scnt;if(tp==x)break;
        }
    }
}
int ed[N];

inline void Main(){
	cin>>n>>m;
    rep(i,1,n)vec<pil>().swap(g[i]);id.clear();
    rep(i,1,m){
        int a,b,c;cin>>a>>b>>c;
        g[a].pub({b,c}),g[b].pub({a,c});
        id[minmax(a,b)]=i;
    }
    dij(1,dis,dis2),dij(n,sid,sid2);
    if(dis2[n]!=dis[n]+1)return put("0\n"),void();
    rep(i,1,m)ed[i]=0;
    rep(i,1,n)vec<int>().swap(G[i]);
    rep(i,1,n)for(auto [j,w]:g[i])if(dis[i]+sid[j]+w==dis[n])G[i].pub(j),G[j].pub(i);
    rep(i,1,n)scc[i]=dfn[i]=0;dcnt=scnt=0;
    tarjan(1,0);
    rep(i,1,n)if(dfn[i])for(auto j:G[i])if(scc[i]!=scc[j]&&i<j)++ed[id[{i,j}]];
    rep(i,1,n)vec<int>().swap(G[i]);
    rep(i,1,n)for(auto [j,w]:g[i])if(dis[i]+sid2[j]+w==dis2[n]||dis2[i]+sid[j]+w==dis2[n]||dis[i]+sid[j]+w==dis2[n])G[i].pub(j),G[j].pub(i);
    rep(i,1,n)scc[i]=dfn[i]=0;dcnt=scnt=0;
    tarjan(1,0);
    rep(i,1,n)if(dfn[i])for(auto j:G[i])if(scc[i]!=scc[j]&&i<j)--ed[id[{i,j}]];
    vec<int> ans;
    rep(i,1,m)if(ed[i]==1)ans.pub(i);
    put(ans.size());
    for(auto i:ans)cout<<i<<" ";cout<<"\n";
}
```
