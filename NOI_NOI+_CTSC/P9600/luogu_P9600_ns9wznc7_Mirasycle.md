由于 $nk$ 是很大的，所以不是树上背包，是贪心之类的算法。

对于第一档部分分 $X,Y$ 选择点不重合的时候，就是按照 $dis$ 从小到大分配即可。因为我们优先选择 $dis$ 小的点，所以肯定是某个点被选择之前，它到 $X/Y$ 路径上的所有点肯定被选择过了，这个是符合约束条件的。

但是 $X,Y$ 取到点可能会有交。于是设 
$$c_{i,1}=\min(dis(X,i),dis(Y,i))$$

$$c_{i,1}=\max(dis(X,i),dis(Y,i))$$

分别表示 $i$ 点贡献 $1/2$ 的代价。

这个形式就是 [CF436E Cardboard Box](https://www.luogu.com.cn/problem/CF436E)，但是会有若干约束。

我们将树分为 $A,B,C$ 三个部分，$A$ 部分代表路径 $(X,Y)$ 外侧的部分，$B$ 部分代表路径 $(X,Y)$，$C$ 部分代表路径 $(X,Y)$ 下部挂着的子树。

对于 $A$ 部分的 $X$ 侧，如果对于某个 $u$ 点其选择了某个状态 $c_{u,i}$，则 $(u,X)$ 路径上每个点 $v$ 必然选择状态 $c_{v,\ge i}$。对于 $B$ 部分，约束的是 $u$ 到 $X-Y$ 中点的路径上必须选过。对于 $C$ 部分约束其最上面那个在路径上的点选过。

可以发现对于 $A$ 部分，$X\to u$ 路径上的 $c$ 是单调递增的，所以我们贪心的时候必然先选择了前面的点，因此这个约束必然满足，不需要额外限制。

对于 $B$ 部分，可以发现链上 $c_{i,2}$ 呈单谷，所以必然也是先选择了中间点，也是等价于不需要额外限制。

对于 $C$ 部分，可以发现贪心算法应该是保证了先选择上面的点，所有也是满足的。

注意上面只说了 $c_{i,2}$ 单谷，$c_{i,1}$ 则是单峰的并不满足这个性质。所以我们先需要特判一下 $X,Y$ 选择点不重合的情况。也就是运行一下第一档部分分的做法。

然后此时就只需要考虑重合了，我们就提前把 $(X,Y)$ 路径上的所有点的 $c_{i,1}$ 给选上，然后再运行 CF436E 的贪心就行了。正确性上面已经说过了。

这里复述一下 CF436E 的做法。

考虑使用反悔贪心。

直接选择的策略是花费 $a_i$ 购买一颗星，和花 $b_i-a_i$ 再购买第二颗星。

反悔策略一定要考虑全，反悔的策略是把一个一星不选，选另一个两星和把一个两星降为一星，选择另一个两星。由于一星已经放在直接选择的选项里了，所以反悔不需要考虑选择一星。

动态维护选 $i$ 颗星的最小代价，维护若干选法的最小值，每次从堆中选择最小代价扩展一个即可。

套用这个做法，时间复杂度 $O(n\log n)$。


```cpp
#include "closing.h"
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
typedef vector<int> vi;
const int maxn=2e5+10;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
int n,S,T; ll dis[maxn][2];
vector<pair<int,int> > G[maxn];
namespace Greedy{
	struct node{
		int x; ll v;
		bool operator < (const node &rhs) const { return v>rhs.v; }
	}; ll a[maxn],b[maxn],ans; int vis[maxn];
	struct Q{
		priority_queue<node> q; int t;
		void upd(){ while(q.size()&&vis[q.top().x]!=t) q.pop(); }
		bool empty(){ upd(); return q.empty(); }
		node top(){ upd(); return q.top(); }
		void push(node z){ q.push(z); }
		void clear(){ while(q.size()) q.pop(); }
	}q1,q2,q3,q4,q5;
	void push0(int x){ vis[x]=0; q1.push((node){x,a[x]}); q4.push((node){x,b[x]}); }
	void push1(int x){ vis[x]=1; q2.push((node){x,b[x]-a[x]}); q3.push((node){x,-a[x]}); }
	void push2(int x){ vis[x]=2; q5.push((node){x,a[x]-b[x]}); }
	int solve(ll K){
		if(K<0) return 0; ans=0;
		for(int i=1;i<=n;i++) vis[i]=0;
		q1.clear(); q2.clear(); q3.clear(); q4.clear(); q5.clear();
		for(int i=1;i<=n;i++) q1.push((node){i,a[i]}),q4.push((node){i,b[i]});
		q1.t=q4.t=0; q2.t=q3.t=1; q5.t=2;
		for(int i=1;i<=n+n;i++){
			ll res=1e18,x,y,op;
			if(!q1.empty()){
				ll id=q1.top().x,val=q1.top().v;
				x=id; op=1; res=val;
			}
			if(!q2.empty()){
				ll id=q2.top().x,val=q2.top().v;
				if(val<res) x=id,op=2,res=val;	
			}
			if(!q3.empty()&&!q4.empty()){
				ll id1=q3.top().x,v1=q3.top().v;
				ll id2=q4.top().x,v2=q4.top().v;
				if(v1+v2<res) res=v1+v2,x=id1,y=id2,op=3;
			}
			if(!q5.empty()&&!q4.empty()){
				ll id1=q5.top().x,v1=q5.top().v;
				ll id2=q4.top().x,v2=q4.top().v;
				if(v1+v2<res) res=v1+v2,x=id1,y=id2,op=4;			
			}
			ans+=res; if(ans>K) return i-1;
			if(op==1) push1(x);
			if(op==2) push2(x);
			if(op==3) push0(x),push2(y);
			if(op==4) push1(x),push2(y);
		}
		return n+n;
	}
}
priority_queue<ll> q;
void dfs(int u,int fa,int t){
	for(auto z:G[u]){
		int v=z.fi,w=z.se;
		if(v==fa) continue;
		dis[v][t]=dis[u][t]+w; dfs(v,u,t);
	}
}
int max_score(int N,int X,int Y,ll K,vi U,vi V,vi W){
	n=N; S=X+1; T=Y+1;
	for(int i=1;i<=n;i++) G[i].clear();
	while(q.size()) q.pop();
	for(int i=0;i<n-1;i++) G[U[i]+1].pb(V[i]+1,W[i]),G[V[i]+1].pb(U[i]+1,W[i]);
	for(int i=1;i<=n;i++) dis[i][0]=dis[i][1]=0;
	dfs(S,0,0); dfs(T,0,1); ll tmp=K; int A=0;
	for(int i=1;i<=n;i++) q.push(-min(dis[i][0],dis[i][1])); 
	while(q.size()){
		ll cost=-q.top(); q.pop();
		if(cost>tmp) break;
		tmp-=cost; A++;
	}
	for(int i=1;i<=n;i++) 
		Greedy::a[i]=min(dis[i][0],dis[i][1]),Greedy::b[i]=max(dis[i][0],dis[i][1]);
	for(int i=1;i<=n;i++)
		if(dis[i][0]+dis[i][1]==dis[T][0]){
			Greedy::b[i]-=Greedy::a[i];
			K-=Greedy::a[i]; Greedy::a[i]=0;
		}
	return max(A,Greedy::solve(K));
}
```
