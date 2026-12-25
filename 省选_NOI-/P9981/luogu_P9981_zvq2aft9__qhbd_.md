# 题意
给定一个有以下特性的图。
- 有向
- 有 $n$ 个点 $(2\le n\le2\times10^5)$
- 有 $m$ 条有权值的边 $(1\le m\le4\times10^5)$
- 只能从编号大的点到编号小的点

现在问对于每一个点，从它开始最多能遍历边的数量以及这些边的权值之和。这里还有一个要求，对于一个点，如果它的遍历尽可能边有多种选择，择其中按遍历顺序边的权值的字典序最小的一种。
# 思路
其实解决第一个问题也就是**求最多遍历边的数量**是很容易解决的，我们只需要建立一个反图，从最小的点开始遍历，不断更新全图就可以了。更难的其实是**求字典序最小的边遍历序**。

对于这个问题，首先我们肯定是从图的最深处开始往上递推（整体来说就是从小往大）然后扩散到全图。

关于具体如何推导，这里有用到大佬 0000pnc 的思路。

我们用到一个优先队列去存储每一层边权值的大小顺序，然后等到了要推导这一层的点的最小字典序路径时，取出来并且赋值，这样就可以通过赋值的大小判断它的优劣。

最后我们只需先找到直接相连儿子节点中边权最小的点集，然后再在这个点集中去找上文提到的编号最大的就可以得到最优的一个点了，然后把推导完的点加入优先队列继续递推，最终可以得到答案。
# 实现
```cpp
#include<iostream>
#include<vector>
#include<algorithm> 
#include<queue>
#define int long long
#define N 200005
using namespace std;
vector<pair<int,int>> r[N],h[N];
int n,m,f[N],ans[N],vv[N],id[N],val[N];
bool cmp(int a,int b){return f[a]<f[b];}
void dfs(int u){
	for(auto t:r[u]){
		int v=t.first,w=t.second;
		if(f[u]+1>f[v])f[v]=f[u]+1,dfs(v);
	}vv[u]=1;
}struct node{int w,val,v;};
bool operator<(node a,node b){
	if(a.w<b.w)return true;
	else if(a.w>b.w)return false;
	return a.val>b.val;
}void bfs(){
	priority_queue<node> q;
	int cnt=0,d;
	for(int i=1;i<=n;i++){
		int u=id[i];
		if(d!=f[u]){d=f[u];while(!q.empty()){val[q.top().v]=++cnt;q.pop();}}
		if(f[u]){
			int Minw=2147483647,Maxv=0;
			for(auto t:h[u])if(f[u]-1==f[t.first])Minw=min(Minw,t.second);
			for(auto t:h[u])if(f[u]-1==f[t.first]&&t.second==Minw)Maxv=max(Maxv,val[t.first]);
			for(auto t:h[u])
				if(f[u]-1==f[t.first]&&t.second==Minw&&val[t.first]==Maxv){
					ans[u]=ans[t.first]+t.second;
					q.push({t.second,val[t.first],u});
					break;
				}
		}else q.push({0,0,u});
	}
}signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1,u,v,w;i<=m;i++)scanf("%lld%lld%lld",&u,&v,&w),r[v].push_back({u,w}),h[u].push_back({v,w});
	for(int i=1;i<=n;i++){
		if(!vv[i])dfs(i);
		id[i]=i;
	}sort(id+1,id+n+1,cmp);
	bfs();
	for(int i=1;i<=n;i++)printf("%lld %lld\n",f[i],ans[i]);
	return 0;
}
```
