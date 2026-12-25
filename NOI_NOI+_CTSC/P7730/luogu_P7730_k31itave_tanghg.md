对于单调操作，可以先考虑变成差分数组。这样问题就转化为了将两点一个 $+1$ 一个 $-1$，然后使得最终所有结果都 $\ge 0$。

然后对于这种资源的转移和这种数据范围可以考虑网络流。对于所有的 $d_i\ge 0$，则我们可以认为它最多做 $d_i$ 次减操作，目的是让其它的一些 $d_j<0$ 最终可以被转移成 $\ge 0$ 的状态。

所以我们将所有的 $d_i\ge 0$ 连 $S\to i$ 的边，流量 $d_i$ 费用 $0$。然后将所有的 $d_i<0$ 连 $i\to T$，流量为 $|d_i|$ 费用为 $0$。

然后我们考虑现在中间的操作，我们可以将所有能做的两点之间从减的点向加的点连流量为 $+\infty$，费用为 $c_i$ 的边。

然后特别的，$n+1$ 在差分中也有可能被访问，所以我们可以认为它是一个可以任意做的点，那么连 $S\to n+1$，流量为 $+\infty$ 即可。

```cpp
#include<bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
using namespace std;
typedef long long ll;
const int MAXN=205;
const int INF=1e9;
int n,m;
int a[MAXN];
int cz[2][MAXN];
struct Edge{
    int v,w,c,nxt;
}e[MAXN*MAXN*10];
int head[MAXN],tot=1;
void add_one(int u,int v,int w,int c){
    e[++tot]={v,w,c,head[u]};
    head[u]=tot;
}
void add(int u,int v,int w,int c){
    add_one(u,v,w,c);
    add_one(v,u,0,-c);
}
int arc[MAXN];
bool iq[MAXN],vs[MAXN];
int dis[MAXN];
int S,T;
bool spfa(){
    rep(i,S,T){
        iq[i]=vs[i]=false;
        dis[i]=INF;
        arc[i]=head[i];
    }
    queue<int>q;
    q.push(S);
    dis[S]=0;
    while(!q.empty()){
        int u=q.front();
        q.pop();
        iq[u]=false;
        for(int i=head[u];i;i=e[i].nxt){
            int v=e[i].v,c=e[i].c;
            if(e[i].w&&dis[u]+c<dis[v]){
                dis[v]=dis[u]+c;
                if(!iq[v]){
                    q.push(v);
                    iq[v]=true;
                }
            }
        }
    }
    return dis[T]!=INF;
}
int cst;
int dfs(int u,int inflow){
    if(u==T){
        return inflow;
    }
    vs[u]=true;
    int outflow=0;
    for(int &i=arc[u];i&&inflow;i=e[i].nxt){
        int v=e[i].v,w=e[i].w,c=e[i].c;
        if(vs[v]||!w||dis[u]+c!=dis[v]){
            continue;
        }
        int nw=dfs(v,min(w,inflow));
        e[i].w-=nw;
        e[i^1].w+=nw;
        inflow-=nw;
        outflow+=nw;
        cst+=c*nw;
    }
    vs[u]=false;
    return outflow;
}
int dinic(){
    int ans=0;
    while(spfa()){
        ans+=dfs(S,INF);
    }
    return ans;
}
int d[MAXN];
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    rep(i,1,n){
        cz[0][i]=cz[1][i]=INF;
        cin>>a[i];
    }
    rep(i,1,n){
        d[i]=a[i]-a[i-1];
    }
    S=0,T=n+2;
    add(S,n+1,INF,0);
    int nm=0;
    rep(i,1,n){
        if(d[i]>=0){
            add(S,i,d[i],0);
        }else{
            add(i,T,-d[i],0);
            nm-=d[i];
        }
    }
    rep(i,1,m){
        char op;
        int l,c;
        cin>>op>>l>>c;
        if(op=='-'){
            cz[0][l]=min(cz[0][l],c);
        }else{
            cz[1][l]=min(cz[1][l],c);
        }
    }
    rep(i,1,n){
        rep(j,1,n-i+1){
            if(cz[0][i]!=INF){
                add(j,j+i,INF,cz[0][i]);
            }
            if(cz[1][i]!=INF){
                add(j+i,j,INF,cz[1][i]);
            }
        }
    }
    int val=dinic();
    if(val!=nm){
        cout<<-1<<"\n";
        return 0;
    }
    cout<<cst<<"\n";
    return 0;
}
```
