我怎么会被这种题爆杀呢，怎么烩式呢。

---

容易想到整体二分，但是发现这样没法拆贡献，难以解决。

于是找性质，我们发现条件是非常苛刻的，满足条件时元素应该有某种有序性质。

排名确定意味着一个点能到达或被达到于其他所有点，拆开来，我们取“被所有能到达的点到达”的时刻与“达到所有能达到的点”的时刻的最大值。我们发现这两个问题只是正反图而已，所以下文只考虑前者。

把时刻赋为边权，考虑拓扑与 dp。假设，一个点 $u$ 在最终状态下能满足条件，能到达它的点应该抉择哪些出边，才能保证决择后一定能到达？令 $S$ 为能到达 $u$ 的点集，其实 $S$ 中的点（除 $u$ 外）只需每个伸出一条连向 $S$ 内点的边即可，于是选成权最小的一条。

因为条件，在 $u$ 前拓扑的点肯定都应该到达 $u$，不然这个点无法被 $u$ 到达。大概画出来是这么个状物：

![](https://cdn.luogu.com.cn/upload/image_hosting/r6rh7i5f.webp)

$u$ 加入拓扑队列前，队列元素减少又减少，直至为 $1$，但是最后这个点发力了，终于向队列中加入了**一个**元素：$u$。即 $u$ 拓扑前一刻和拓扑时队列元素个数总是 $1$，这是一个条件，**不满足条件的点答案设为正无穷**。

而且我们需要 $S$ 内所有点连一条 $S$ 内的边。我们发现，此时已拓扑集合就是 $S$，所以用拓扑序维护这个东西是没有问题的，新拓扑一个节点时，向后看看哪些点向这个点连了边，再看看其选择的出边权值能不能减小即可，此时 $u$ 的答案就为所有 $S$ 中每个点出边权最小值的最大值。**新加入的节点的权值应为正无穷**。

回头，这两个东西拼起来是正确的吗？其实是的。得出的值非正无穷时，$S$ 中总是有指向 $S$ 的边，也绝无图中红色的点。

最大值线段树维护。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
using namespace std;
const int N=8e5+7,inf=1e9+7;
int n,m,u,v,num,head[N],to[N*2],last[N*2],edge[N*2];
int in[N],idx,dp[N],ans[N],cnt[N],mn[N],tot;
pii p[N];
queue<int> q;
bool vis[N];
vector<pii > d[N];
struct node{
	int l,r,c;
}t[N*2];
void up(int pos){
	t[pos].c=max(t[t[pos].l].c,t[t[pos].r].c);
}
int init(int l,int r){
	int mid=l+r>>1,pos=++tot;
	t[pos].c=0;
	if(l==r) return pos;
	t[pos].l=init(l,mid),t[pos].r=init(mid+1,r);
	return pos;
}
void modi(int l,int r,int k,int x,int pos){
	int mid=l+r>>1;
	if(l==r){
		t[pos].c=x;return;
	}
	if(k<=mid) modi(l,mid,k,x,t[pos].l);
	else modi(mid+1,r,k,x,t[pos].r);
	up(pos);
}
void add(int u,int v,int w){
	++idx;
	to[idx]=v,last[idx]=head[u],head[u]=idx;
	edge[idx]=w,in[v]++;
}
bool check(){
	for(int i=1;i<=m;i++){
		u=p[i].first,v=p[i].second;
		add(u,v,0),add(v,u,0); 
	}
	for(int i=1;i<=n;i++) in[i]=vis[i]=head[i]=0;
	for(int i=1;i<=idx;i++) to[i]=last[i]=0;
	idx=0;
	return num==n;
}
void calc(bool op){
	for(int i=1;i<=m;i++){
		u=p[i].first,v=p[i].second;
		(op?add(v,u,i):add(u,v,i));
	}
	bool f=1;
	for(int i=1;i<=n;i++){
		dp[i]=0,mn[i]=inf;
		if(!in[i]) q.push(i);
	}
	tot=0,init(1,n);
	while(!q.empty()){
		u=q.front(),q.pop();
		for(int i=0;i<d[u].size();i++){
			v=d[u][i].first;
			mn[v]=min(mn[v],d[u][i].second);
			modi(1,n,v,mn[v],1);
		}
		d[u].clear();
		if(!f||!q.empty()) cnt[u]=inf;
		else cnt[u]=t[1].c;
		f=q.empty(),modi(1,n,u,inf,1);
		for(int i=head[u];i;i=last[i]){
			in[to[i]]--;
			if(!in[to[i]]) q.push(to[i]);
			d[to[i]].push_back({u,edge[i]});
		}
	}
	for(int i=1;i<=n;i++) in[i]=head[i]=0;
	for(int i=1;i<=idx;i++) edge[i]=to[i]=last[i]=0;
	idx=0;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++) cin>>u>>v,p[i]={u,v};
	calc(0);
	for(int i=1;i<=n;i++) ans[i]=cnt[i];
	calc(1);
	for(int i=1;i<=n;i++){
		ans[i]=max(ans[i],cnt[i]);
		if(ans[i]==inf) cout<<-1<<" ";
		else cout<<ans[i]<<" ";
	}
	return 0;
}
```

:::
