# [P11531 [THUPC 2025 初赛] 检查站](https://www.luogu.com.cn/problem/P11531)

### Algorithm:

网络流（最小割）。

### Solution:

为什么我这么*，赛时没切。还有这个 $p$ 数组有什么用？其实这道题怎么看都很像网络流，但是在初赛的时候一直在考虑图论做法，没有什么想法。后来去写别的题目就没管了，后悔。

这道题相当于把这个分部控制的边全部断掉，问要断多少个分部才能使 $1 \to n$ 不连通，显然是一个最小割问题，我们把断一个分部转化为断一条边（点转边），经典的处理手段。所以我们只需要对 $(u,v,r)$ 的边处理为：$u \to r_{in} \to r_{out} \to v$。

时间复杂度：$\text{O}(m\sqrt{m})$。

### Code:

```cpp
int tot=1;
int head[M];
struct edge{int nxt,to,val;}e[M*2];
inline void addd(int u,int v,int w){e[++tot]={head[u],v,w};head[u]=tot;}
inline void add(int u,int v,int w){addd(u,v,w);addd(v,u,0);}
namespace dinic{
	int s,t,maxflow,flow;
	int h[M],dep[M];
	inline bool bfs(){
		mem(dep,0);
		queue<int> q;
		q.push(s);h[s]=head[s];dep[s]=1;
		while(q.size()){
			auto u=q.front();q.pop();
			for(rint i=head[u];i;i=e[i].nxt){
				int v=e[i].to;
				if(e[i].val&&(!dep[v])){
					dep[v]=dep[u]+1;
					q.push(v);
					h[v]=head[v];
					if(v==t) return 1;
				}
			}
		}
		return 0;
	}
	inline int dfs(int u,int flow){
		if(u==t) return flow;
		int now=flow;
		for(rint i=h[u];i&&now;i=e[i].nxt){
			int v=e[i].to;
			h[u]=i;
			if(e[i].val&&dep[v]==dep[u]+1){
				int k=dfs(v,min(now,e[i].val));
				if(!k) dep[v]=0;
				now-=k;
				e[i].val-=k;
				e[i^1].val+=k;
			}
		}
		return flow-now;
	}
	inline int dinic(int S,int T){
		s=S;t=T;
		maxflow=flow=0;
		while(bfs()) while(flow=dfs(s,INF)) maxflow+=flow;
		return maxflow;
	}
}// dinic 板子，要的可以拿走，目前使用下来没有任何问题
namespace Mr_Az{
	int T=1;
	int n,m,c,s,t;
	int p[N];
	inline int id(int i,int o){return n+1+2*(i-1)+o;}
	inline void solve(){
		read(n,m,c);
		s=1;t=n;
		for(rint i=1;i<=c;i++) read(p[i]);
		for(rint i=1;i<=c;i++) add(id(i,0),id(i,1),1);// r_in -> r_out
		for(rint i=1,u,v,r;i<=m;i++){
			read(u,v,r);
			add(u,id(r,0),inf);// u -> r_in
			add(id(r,1),v,inf);// r_out -> v
		}
		auto maxflow=dinic::dinic(s,t);
		printf("%lld\n",maxflow);
	}
	inline void mian(){if(!T) read(T);while(T--) solve();}
}
```
