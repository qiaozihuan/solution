[题目传送门](https://www.luogu.com.cn/problem/P2046)

# 思路

- 看到题目，我们很容易想到一个贪心，把靠近起点的地方高度设为零，靠近终点的地方高度设为一，这样可以只上一个高度，可以发现是最优的。

- 可以发现就是一个最小割的题，总所周知，最小割等于最大流，可以跑一个最大流求解，然后会发现 TLE。

- 注意到这是一个网格图，我们知道平面图上的最大流等于对偶图上的最短路，可以将这个题转化为对偶图来做，大概操作就是将每条边顺时针转 $90$ 度，重新连起来，上边和右边连到外面的边连源点，左边和下边连到外面的边连汇点，最后跑一遍 Dijkstra 即可，不会平面图转对偶图的可以看下[ pengyule 的博客](https://www.cnblogs.com/impyl/p/16459675.html)。

# Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
const int maxn=3e5+10;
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
int n=read()+1,S=0,T=n*n+1,dis[maxn],u,v,w,vis[maxn];
struct edge{int id,val;}; vector<edge> vec[maxn];
struct node{
	int u,val;
	bool friend operator<(node n1,node n2){
		return n1.val>n2.val;
	}
};
inline void Dijkstra(){
	priority_queue<node> q;
	memset(dis,0x7f,sizeof(dis));
	q.push({S,0}); dis[S]=0;
	while(!q.empty()){
		node p=q.top(); q.pop();
		if(vis[p.u]) continue;
		vis[p.u]=1;
		for(auto y:vec[p.u]) if(dis[y.id]>dis[p.u]+y.val) dis[y.id]=dis[p.u]+y.val,q.push({y.id,dis[y.id]});
	}
	write(dis[T]);
}
inline void work(){
	f(i,1,n) f(j,1,n-1){
		w=read(); u=(i-2)*n+j; v=(i-1)*n+j;
		if(i==1) vec[S].push_back({v,w});
		else if(i==n) vec[u].push_back({T,w});
		else vec[u].push_back({v,w});
	}
	f(i,1,n-1) f(j,1,n){
		w=read(); u=(i-1)*n+j; v=u-1;
		if(j==1) vec[u].push_back({T,w});
		else if(j==n) vec[S].push_back({v,w});
		else vec[u].push_back({v,w});
	}
	f(i,1,n) f(j,1,n-1){
		w=read(); u=(i-2)*n+j; v=(i-1)*n+j;
		if(i==1) vec[v].push_back({S,w});
		else if(i==n) vec[T].push_back({u,w});
		else vec[v].push_back({u,w});
	}
	f(i,1,n-1) f(j,1,n){
		w=read(); u=(i-1)*n+j; v=u-1;
		if(j==1) vec[T].push_back({u,w});
		else if(j==n) vec[v].push_back({S,w});
		else vec[v].push_back({u,w});
	}
	Dijkstra();
}
signed main(){work();return 0;}
```
