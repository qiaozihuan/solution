楼上讲的很有道理，这里主要讲下这样建图的原理。

首先，看到这种题，可以考虑建最小割模型来解决，可以理解成如果删了哪条边那么一定也要删那些边，这些条件就形成了一些约束关系。这道题也是这样的。

首先，把每个点 $x$ 拆点，拆成 $x_1,x_2$ 并且建一个超级源点，超级汇点，分别记 $s,t$。

建边：
- $s→x_1,x\in [1,n]$，流量是 $A_x$。
- $x_2→t,x = X$，流量是 $\infty$。
- $x_1→x_2,x\in [1,n]$，流量是 $B_x$。

这样建图为什么对呢，这里就提到了刚刚说到的约束关系了。

先不考虑约束关系，把图建出来，长这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/oyf9jlu7.png)

可以发现，此时想让 $s$ 和 $t$ 不联通，实际上就是删除 $s→t$ 路径上边权最小的那个边，也就是 $A_i$ 或者 $B_i$ 这是满足要求的。

那么如果加入了约束点呢？比如加入约束，如果想要速通 $i$ 需要先速通 $j$。那么图长这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/mc694j52.png)

这样，我们再来看原图的割：
- 如果我们只割 $i→i'$ 的边，此时边权是 $B_i$ 可行，相当于直接速通了 $i$ 没用到前置速通知识。
- 如果我们此时割 $s→i$ 的边，那么我们肯定还得割 $s→j→j'→i$ 的任意一条边，要不然就不是割了，根据最小割的原理，我们会割最小的那条边，也就是 $\min(A_j,B_j)$ 这是满足条件的，相当于要么速通了 $j$ 以及前置知识然后用了 $A_j$ 要么直接速通 $j$。

综上，我们这么建图是很对的，然后代码就很好写了。

代码：

```cpp
#include<iostream>
#include<queue>
#define int long long
const int N = 40005,inf = 1e9;
int n,m,s,t,head[405],a[N],b[N],tot=1;
struct edge{
	int to,flow,nxt;
}e[N<<2];
void add(int u,int v,int w){
	e[++tot].to=v;
	e[tot].flow=w;
	e[tot].nxt=head[u];
	head[u]=tot;
	e[++tot].to=u;
	e[tot].flow=0;
	e[tot].nxt=head[v];
	head[v]=tot;
}
int dep[405],cur[405];
bool vs[405];
bool bfs(){
	std::queue<int> q;
	for(int i=0;i<=t;++i){
		vs[i]=0;cur[i]=head[i];dep[i]=-1;
	}
	q.push(s);dep[s]=0;
	while(q.size()){
		int u=q.front();q.pop();
		if(u==t) return true;
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].to;
			if(!(~dep[v])&&e[i].flow>0){
				dep[v]=dep[u]+1;
				q.push(v);
			}
		}
	}
	return false;
}
int dfs(int x,int flow){
	if(x==t || !flow) return flow;
	int used=0;
	vs[x]=1;
	for(int i=cur[x];i&&flow;i=e[i].nxt){
		cur[x]=i;
		int v=e[i].to;
		if(e[i].flow>0&&!vs[v]&&dep[v]==dep[x]+1){
			int k=dfs(v,std::min(flow,e[i].flow));
			if(!k){
				dep[v]=inf;
			}
			used += k;flow -= k;
			e[i].flow -= k;e[i^1].flow += k;
		}
	}
	vs[x]=0;
	if(!used) vs[x]=1;
	return used;
}
int32_t main(){
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	std::cin>>n>>m;
	s=0;t=401;
	for(int i=1;i<=m;++i){
		int x,y;
		std::cin>>x>>y;
		add(x+n,y,inf);
	}
	for(int i=1;i<=n;++i){
		std::cin>>a[i];
		add(s,i,a[i]);
	}
	for(int i=1;i<=n;++i){
		std::cin>>b[i];
		add(i,i+n,b[i]);
	}
	int x,ans=0;
	std::cin>>x;
	add(x+n,t,inf);
	while(bfs()){
		ans+=dfs(s,inf);
	}
	std::cout<<ans;
	return 0;
}
```
