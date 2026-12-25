~~甚至还可以写题解。~~

暴力的 $O(n^2\log n)$ 做法自然是以每个点为起点跑一遍最短路，看哪些点对它感兴趣。因为保证 $ans\le 30n$，所以如果我们能保证跑最短路时（Dijkstra），每一次走到一个点，都能使 $ans\to ans+1$，则复杂度就有保证了。怎么做到这一点呢？

> Lemma：对一个点 $x$ 感兴趣的点集 $S$ 在图中是一个连通块。

Proof：从最短路树的角度考虑。如果有一个点 $y$ 对 $x$ 不感兴趣，则 $\exist z,r(z)>r(x),\delta(z,y)\le \delta(x,y)$，则在以 $x$ 为最短路树根的树中，$y$ 的子树内的任意一个点 $u$ 都有 $\delta(x,u)=\delta(x,y)+\delta(y,u)\ge\delta(z,y)+\delta(y,u)\ge\delta(z,u)$。则 $r(z)>r(x),\delta(z,u)\le \delta(x,u)$，则对 $x$ 感兴趣的点集 $S$ 一定是一个包含 $x$ 的最短路树上的一段连通块，得证。

所以就以 $r(s)$ 从大往小，以 $s$ 为起点跑最短路，只松弛对 $s$ 感兴趣的点，总复杂度就是 $O(ans\log n)$ 的了。

但是做的时候遇到一个小问题，就是想如果是个菊花的话，每次都会访问 $O(m)$ 条边，但是这题限制了 $deg_u\le10$ 所以不会有问题……

code：

```cpp
int n,m,ans,dis[N],c[N],f[N],g[N];
bool vis[N];
priority_queue<pii> q;
vector<int> S;
int tot,head[N];
struct node{int to,nxt,cw;}e[M<<1];
il void add(int u,int v,int w){e[++tot]={v,head[u],w},head[u]=tot;}
void solve(int s){
	while(q.size())q.pop();
	f[s]=0,q.push(Mp(0,s));
	while(q.size()){
		int u=q.top().se;q.pop();
		if(vis[u])continue;
		vis[u]=1,S.eb(u),ans++;
		go(i,u){
			int v=e[i].to;
			if(vis[v]||dis[v]<=f[u]+e[i].cw||f[v]<=f[u]+e[i].cw)continue;
			f[v]=f[u]+e[i].cw,q.push(Mp(-f[v],v));
		}
	}
	for(int i:S)g[i]=min(g[i],f[i]),f[i]=inf,vis[i]=0;
	S.clear();
}
void Yorushika(){
	scanf("%d%d",&n,&m);
	rep(i,1,n)scanf("%d",&c[i]);
	rep(i,1,m){
		int u,v,w;scanf("%d%d%d",&u,&v,&w);
		add(u,v,w),add(v,u,w);
	}
	mems(dis,0x3f),mems(f,0x3f);
	drep(j,10,1){
		mems(g,0x3f);
		rep(i,1,n)if(c[i]==j)solve(i);
		rep(i,1,n)dis[i]=min(dis[i],g[i]);
	}
	printf("%d\n",ans);
}
signed main(){
	int t=1;
	//	scanf("%d",&t);
	while(t--)
		Yorushika();
}
```
