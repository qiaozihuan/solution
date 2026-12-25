传送门：[[COCI2008-2009#3] NAJKRACI](https://www.luogu.com.cn/problem/P6413)

看到这个题，不由分说肯定要用 $n$ 遍 Dijkstra，求出每个点与点之间的最短路。

我们有一种暴力的做法计数：枚举两个点 $A$ 和 $B$ 和一条边 $e$，若 $e$ 在 $A$ 到 $B$ 的最短路上就加 $1$.

显然，这种做法时间复杂度为 $\mathcal O(n^3)$，根本承受不了。

考虑优化计数方法。计数时我们会枚举到很多不经过这条边的最短路，会白白浪费大量时间。

众所周知，Dijkstra 算法跑时所经过的边与点会组成一个 DAG，而 DAG 上的每一条边都是在某条最短路上的，用样例3举例：

首先我们原图为：

![](https://cdn.luogu.com.cn/upload/image_hosting/ojf1zlyw.png)

若从1开始跑 Dijkstra，得到的 DAG 就为：

![](https://cdn.luogu.com.cn/upload/image_hosting/erdge2by.png)

显然，此图中 $(1,3)$ 被经过数为 $1\times3=3$，$(3,4)$ 被经过数为 $2\times2=4$。

可以看出，此图中一条边被经过数等于这条边的起点以及之前所经过的点数乘上这条边的终点以及之后所经过的点数。

所以我们在每次做完 Dijkstra 后就来一遍拓扑排序，再进行计算（要把值加起来），时间复杂度就成功压到了 $\mathcal O(n^2\log_2m)$。

Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll n,m,u[5005],head[1505],nxt[5005],qz[5005],to[5005],dis[1505],g[1505],f[1505],ans[5005],rd[1505];
const ll mod=1000000007;
bitset<5005>ff;
bitset<1505>vis;
struct node{
	ll dis,u;
	inline bool operator<(const node b)const{
		return dis>b.dis;
	}
};priority_queue<node>pq;
inline void tuopu(ll u){
	memset(g,0,sizeof g);
	memset(f,0,sizeof f);
	memset(rd,0,sizeof rd);
	for(ll i=1;i<=m;i++)if(ff[i])rd[to[i]]++;
	queue<ll>q;
	stack<ll>st;
	q.push(u);
	g[u]=1;
	while(!q.empty()){
		ll x=q.front();
		q.pop();
		st.push(x);
		for(ll i=head[x];i;i=nxt[i]){
			if(ff[i]){
				g[to[i]]=(g[x]+g[to[i]])%mod;
				--rd[to[i]];
				if(!rd[to[i]])q.push(to[i]);
			}
		}
	}while(!st.empty()){
		ll x=st.top();
		st.pop();
		f[x]=1;
		for(ll i=head[x];i;i=nxt[i])
			if(ff[i])f[x]=(f[x]+f[to[i]])%mod;
	}
}int main(){
	scanf("%lld%lld",&n,&m);
	for(ll i=1;i<=m;i++){
		scanf("%lld%lld%lld",&u[i],&to[i],&qz[i]);
		nxt[i]=head[u[i]];
		head[u[i]]=i;
	}for(ll i=1;i<=n;i++){
		memset(dis,0x3f3f3f3f,sizeof dis);
		vis=0;
		ff=0;
		dis[i]=0;
		pq.push({0,i});
		while(!pq.empty()){
			ll u=pq.top().u;
			pq.pop();
			if(vis[u])continue;
			vis[u]=true;
			for(ll j=head[u];j;j=nxt[j]){
				if(dis[to[j]]>dis[u]+qz[j]){
					dis[to[j]]=dis[u]+qz[j];
					pq.push({dis[to[j]],to[j]});
				}
			}
		}for(ll j=1;j<=m;j++)
			if(dis[u[j]]+qz[j]==dis[to[j]])ff[j]=1;
		tuopu(i);
		for(ll j=1;j<=m;j++)
			if(ff[j])ans[j]=(ans[j]+f[to[j]]*g[u[j]]%mod)%mod;
	}for(ll i=1;i<=m;i++)printf("%lld\n",ans[i]);
	return 0;
}
```
