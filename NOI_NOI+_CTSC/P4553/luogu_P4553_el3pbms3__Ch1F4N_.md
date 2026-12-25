考虑上下界最小费用可行流。

建模如下，考虑对于每个点 $u$ 拆成 $(u_1,u_2)$ 中间连一条边，钦定它的流量上下界是 $(v_i,v_i)$ 并且费用为 $0$，然后点与点之间连边 $(u,v,0,\infty,w)$ 最后求解出这张图的上下界最小费用可行流。

怎么求解上下界最小费用可行流？

考虑依然建出附加源点汇点，然后在连边 $(x,y,l,r,w)$ 建出附加边 $(x,T,l,0)$ 与 $(S,y,l,0)$，当然由于已经有了 $l$ 的流量，所以答案先加上 $l \times w$，等于说是一般的可行流加上边权，最后求解新图的最小费用最大流即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e6+114;
const int maxm = 1e6+114;
const int inf = 1e9+114;
int pre[maxn],head[maxm<<1],vis[maxn],tot=1;
int flow[maxn];
int dis[maxn];
int s,t,maxflow,ans,n,m;
struct Node{
	int v,w,nxt,val;
}e[maxm<<2];
inline void add(int u,int v,int w,int val){
	e[++tot].v=v;
	e[tot].nxt=head[u];
	e[tot].w=w;
	e[tot].val=val;
	head[u]=tot;
	e[++tot].v=u;
	e[tot].nxt=head[v];
	e[tot].w=0;
	e[tot].val=-val;
	head[v]=tot;
}
bool spfa(){
	memset(dis,inf,sizeof(dis));
	memset(vis,false,sizeof(vis));
	queue<int> q;
	flow[s]=inf;
	vis[s]=true;
	dis[s]=0;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		vis[u]=false;
		q.pop();
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].v,cost=e[i].val;
			if(e[i].w>0&&dis[u]+cost<dis[v]){
				dis[v]=dis[u]+cost;
				flow[v]=min(flow[u],e[i].w);
				pre[v]=i;
				if(vis[v]==false)
					q.push(v),vis[v]=true;
			}
		}
	}
	return dis[t]<inf;
}
void update(){
	int u=t;
	while(u!=s){
		e[pre[u]].w-=flow[t];
		e[pre[u]^1].w+=flow[t];
		u=e[pre[u]^1].v;
	}
	maxflow+=flow[t];
	ans+=flow[t]*dis[t];
	return ;
}
void add_ULFlow(int x,int y,int l,int r,int w){
    add(x,y,r-l,w);
    add(x,t,l,0);
    add(s,y,l,0);
    ans=l*w;
}
//[1,2*n] 是国家 2*n+1 是虚拟起点 2*n+2 是虚拟终点 2*n+3 是源点 2*n+4 是汇点
int main(){
    cin>>n>>m;
    s=2*n+5,t=2*n+6;
    for(int i=1;i<=n;i++){
        int v;
        cin>>v;
        add_ULFlow(2*i-1,2*i,v,v,0);
        add_ULFlow(2*n+1,2*i-1,0,inf,0);
        add_ULFlow(2*i,2*n+2,0,inf,0);
    }
    add_ULFlow(2*n+3,2*n+1,m,m,0);
    add_ULFlow(2*n+2,2*n+4,m,m,0);
    for(int i=1;i<=n;i++){
        for(int j=1;i+j<=n;j++){
            int w;
            cin>>w;
            if(w!=-1) add_ULFlow(2*i,2*(i+j)-1,0,inf,w);
        }
    }
    add_ULFlow(2*n+4,2*n+3,0,inf,0);
   	while(spfa()==true) update();
	cout<<ans;
	return 0;
}

```
