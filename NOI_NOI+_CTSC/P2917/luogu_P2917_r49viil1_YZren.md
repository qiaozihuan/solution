# [P2917 [USACO08NOV] Toys G](https://www.luogu.com.cn/problem/P2917)

[更好的阅读体验](https://zybuluo.com/YZren666/note/2612704)

## 思路

- 完全和[ P4480 [BJWC2018] 餐巾计划问题](https://www.luogu.com.cn/problem/P4480)一模一样，都可以用费用流水过去，费用流的部分就不多讲了，相信大家应该都可以轻松拿下，主要讲一下建图思路。

- 由于有多种选择情况，如何确定这天选择的玩具满足需求，很明显考虑拆点，先由源点建流量为此天需求费用为零的边到入点，如何建出点到汇点的边流量是此天需求费用为零。考虑明天选择的方式：第一种选择方式是直接购买，所以由源点直接连一条流量为无穷大费用为 $Tc$ 的边到出点；第二种方式和第三种差不多，通过消毒，所以需要时间，这时候我们可以将这个点的入点建一条流量为无穷大费用为服务费用的边到消毒后的时间的出点（注意时间超过 $D$  就不选）；最后的情况是不管这个玩具，那么就是这天的入点建一条流量为无穷大费用为零的边到下一天的入点即可。

### Code

```cpp
	f(i,1,n) u=read(),add(S,i+n,u,0),add(i,T,u,0);
	f(i,1,n){
		add(S,i,inf,p);
		if(i+m<=n) add(i+n,i+m,inf,ff);
		if(i+nn<=n) add(i+n,i+nn,inf,s);
		if(i+1<=n) add(i+n,i+n+1,inf,0);
	}
```

- 最后用 Dinic 跑一遍费用流即可。

## Code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
const ll maxn=3e6+10,inf=1e17;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
inline void write(int x){
	if(x<0) {x=~(x-1); putchar('-');}
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
ll n=read(),m=read(),nn=read(),ff=read(),s=read(),p=read(),S=0,T=2*n+1,ans,u,dis[maxn];
int cur[maxn],Uto,Vto;
bitset<maxn> vis; queue<int> q; 
struct node{int to,val,cost,id;}; vector<node> vec[maxn];
inline void add(int x,int y,int val,int cost){Uto=vec[x].size();Vto=vec[y].size();vec[x].push_back({y,val,cost,Vto});vec[y].push_back({x,0,-cost,Uto});}
inline bool Spfa(){
	f(i,S,T) dis[i]=inf,cur[i]=0;
	q.push(S); dis[S]=0; vis[S]=1;
	while(!q.empty()){
		int p=q.front(); q.pop(); vis[p]=0;
		for(auto y:vec[p]) if(dis[y.to]>dis[p]+y.cost&&y.val){
			dis[y.to]=dis[p]+y.cost;
			if(!vis[y.to]) q.push(y.to),vis[y.to]=1;
		}
	}
	return dis[T]!=inf;
}
inline int dfs(int x,ll inc){
	if(x==T) return inc;
	int delta=inc;	vis[x]=1;
	for(int i=cur[x];i<(int)vec[x].size();i++){
		cur[x]=i;
		if(dis[vec[x][i].to]==dis[x]+vec[x][i].cost&&vec[x][i].val&&!vis[vec[x][i].to]){
			int d=dfs(vec[x][i].to,min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!d) dis[vec[x][i].to]=inf;
			if(!delta) break;
		}
	} vis[x]=0;
	return inc-delta;
}
inline void Dinic(){
	while(Spfa()) ans+=dis[T]*dfs(S,inf);
	write(ans);
}
inline void work(){
	f(i,1,n) u=read(),add(S,i+n,u,0),add(i,T,u,0);
	f(i,1,n){
		add(S,i,inf,p);
		if(i+m<=n) add(i+n,i+m,inf,ff);
		if(i+nn<=n) add(i+n,i+nn,inf,s);
		if(i+1<=n) add(i+n,i+n+1,inf,0);
	}
	Dinic();
}
signed main(){work();return 1^1;}
```
