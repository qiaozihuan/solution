# Solution

看到 $K$ 很大，所以肯定不是背包啥的。

先考虑 Sub 1 怎么做。发现 $X$ 能到的点和 $Y$ 能到的点一定不会重叠，所以可以直接贪心。具体的，设每个点到最近的关键点（$X$ 或 $Y$）的距离为 $dis_u$，每次取出 $dis$ 最小的节点即可。

考虑其他点和 Sub 1 的区别。发现 $X$ 能到的点和 $Y$ 能到的点可能有交集。每个点想要被一个点到达，需要花费 $cost_{u,1}$ 的代价；想要被两个点到达，需要花费 $cost_{u,2}$ 的代价。

我们先钦定 $X$ 和 $Y$ 路径上所有点都花了 $cost_{u,1}$ 的代价选上了。然后他们就可以花 $0$ 的代价获得一个贡献，花原有的 $cost_{u,2}-cost_{u,1}$ 的代价获得两个贡献。

我们证明：这时候直接跑 CF436E 就是对的。

考虑调整。考虑把 $X$ 到 $Y$ 路径上的边删掉，形成若干个有根树（根式路径上的节点）。显然贡献 $\ge 2$、$\ge 1$ 的点在最优解下一定形成一个含有根的连通块。

考虑 $X$ 到 $Y$ 路径上哪些点被选了 $2$ 次。发现最优情况下他们还是一个连通块（因为 $cost_{u,2}$ 是单谷的，往中间调整显然更优）。

反悔贪心即可，复杂度单 $\log$。

讲个笑话：我自己做这题的时候除了 CF436E 怎么做其他都很快想出来了，但是拼尽全力不会 CF436E（尽管我初三就做过这个题）。哎我咋这么菜。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e5+10;

int tp[MAXN];
ll dis1[MAXN],dis2[MAXN],cost1[MAXN],cost2[MAXN],a[MAXN],b[MAXN];
struct Node {ll val,id;};
bool operator <(Node A,Node B) {return A.val>B.val;}
struct DEL_QUEUE {
	ll op;
	priority_queue<Node> q;
	void push_down(void) {
		while(!q.empty()&&tp[q.top().id]!=op) q.pop();
		return ;	
	}
}q1,q2,q3,q4,q5;
void check1(ll& min_delta,int& op,int& p1,int& p2) {
	if(!q1.q.empty()&&q1.q.top().val<min_delta) min_delta=q1.q.top().val,op=1,p1=q1.q.top().id,p2=0;
	return ;
}
void check2(ll& min_delta,int& op,int& p1,int& p2) {
	if(!q2.q.empty()&&q2.q.top().val<min_delta) min_delta=q2.q.top().val,op=2,p1=q2.q.top().id,p2=0;
	return ;
}
void check3(ll& min_delta,int& op,int& p1,int& p2) {
	if(!q4.q.empty()&&!q5.q.empty()&&q4.q.top().val+q5.q.top().val<min_delta) min_delta=q4.q.top().val+q5.q.top().val,op=3,p1=q4.q.top().id,p2=q5.q.top().id;
	return ;
}
void check4(ll& min_delta,int& op,int& p1,int& p2) {
	if(!q3.q.empty()&&!q4.q.empty()&&q3.q.top().val+q4.q.top().val<min_delta) min_delta=q3.q.top().val+q4.q.top().val,op=4,p1=q4.q.top().id,p2=q3.q.top().id;
	return ;
}
void update1(int p1) {
	tp[p1]=1,q2.q.push({b[p1]-a[p1],p1}),q5.q.push({-a[p1],p1});
	return ;	
}
void update2(int p1) {
	tp[p1]=2,q3.q.push({a[p1]-b[p1],p1});
	return ;
}
void update3(int p1,int p2) {
	update2(p1),tp[p2]=0,q1.q.push({a[p2],p2}),q4.q.push({b[p2],p2});
	return ;	
}
void update4(int p1,int p2) {
	update2(p1),tp[p2]=1,q2.q.push({b[p2]-a[p2],p2}),q5.q.push({-a[p2],p2});
	return ;
}
int calc(vector<ll> A,vector<ll> B,ll k) {
	int n=A.size(); ll ans=0;
	ffor(i,1,n) tp[i]=0,a[i]=A[i-1],b[i]=B[i-1];
	while(!q1.q.empty()) q1.q.pop();
	while(!q2.q.empty()) q2.q.pop();
	while(!q3.q.empty()) q3.q.pop();
	while(!q4.q.empty()) q4.q.pop();
	while(!q5.q.empty()) q5.q.pop();
	q1.op=0,q2.op=1,q3.op=2,q4.op=0,q5.op=1;
	ffor(i,1,n) q1.q.push({a[i],i}),q4.q.push({b[i],i});
	ffor(i,1,n+n) {
		ll min_delta=LONG_LONG_MAX;
		int op=0,p1=0,p2=0;
		q1.push_down(),q2.push_down(),q3.push_down(),q4.push_down(),q5.push_down();
		check1(min_delta,op,p1,p2);
		check2(min_delta,op,p1,p2);
		check3(min_delta,op,p1,p2);
		check4(min_delta,op,p1,p2);
		if(op==1) update1(p1);
		if(op==2) update2(p1);
		if(op==3) update3(p1,p2);
		if(op==4) update4(p1,p2);
		ans+=min_delta;
		if(ans>k) return i-1;
	}
	return n+n;
}
int n;
vector<pair<int,int>> G[MAXN];
void dfs(int u,int f,ll *dis) {
	if(!f) dis[u]=0;
	for(auto pr:G[u]) {
		int v=pr.first,w=pr.second;
		if(v==f) continue ;
		dis[v]=dis[u]+w,dfs(v,u,dis);
	}
	return ;
}
int max_score(int N,int X,int Y,ll K,vector<int> U,vector<int> V,vector<int> W) {
	n=N;
	ffor(i,1,n) G[i].clear();
	ffor(i,0,n-2) G[U[i]+1].push_back({V[i]+1,W[i]}),G[V[i]+1].push_back({U[i]+1,W[i]});
	dfs(X+1,0,dis1);
	dfs(Y+1,0,dis2);
	ffor(i,1,n) cost1[i]=min(dis1[i],dis2[i]),cost2[i]=dis1[i]+dis2[i]-cost1[i];
	priority_queue<ll> q;
	ffor(i,1,n) q.push(-cost1[i]);
	ll pre=0;int ans=0;
	ffor(i,1,n) {
		pre+=-q.top(),q.pop();
		if(pre<=K) ans=max(ans,i);
	}
	ffor(i,1,n) if(dis1[i]+dis2[i]==dis1[Y+1]) K-=cost1[i],cost2[i]-=cost1[i],cost1[i]=0;
	if(K>=0) {
		vector<ll> a,b;
		ffor(i,1,n) a.push_back(cost1[i]),b.push_back(cost2[i]);
		ans=max(ans,calc(a,b,K));		
	}
	return ans;
}
//signed main() {
//	cout<<max_score(7, 0, 2, 10,
//          {0, 0, 1, 2, 2, 5}, {1, 3, 2, 4, 5, 6}, {2, 3, 4, 2, 5, 3})<<' '<<max_score(4, 0, 3, 20, {0, 1, 2}, {1, 2, 3}, {18, 1, 19});
//	return 0;
//}
```
