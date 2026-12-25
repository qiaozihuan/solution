# 题目描述

有一张无向连通简单图 $G$，它是一个基环树。也就是说，若 $G$ 有 $k$ 个点，则它恰好也有 $k$ 条边。

现在这张图发生了如下变异：

对于原图中的每个点 $x$，选择一个整数 $c_x \ge 3$，并将点 $x$ 替换成一个长度为 $c_x$ 的简单环 $C_x$。对于原图中的每一条边 $(u,v)$，在环 $C_u$ 上任选一个点，在环 $C_v$ 上任选一个点，并在这两个点之间连一条边。

要求线性。
# 解题报告
我们考虑对新图 $G'$ 执行边双联通缩点，发现一个事实：所有原基环树 $T$ 的 **环上节点** 都在同一个边双中，反之都单独占据一个边双：我们只要 **拆出** 来这些 **环上节点** 就能做完这道题。

定义 $deg'(i)$ 表示节点 $i$ 在边双内部的度数，我们找到一个 $deg'(k)=2$ 的节点 $k$，可以证明 $k$ 的两个邻居一定在新图的同一个环上，且每个环 $C_u$ 一定存在至少 $c_u -2$ 个这样的节点 $k$：  
于是我们并查集合并两个邻居即可，这样就完成了对新图节点到原基环树节点的转化。

剩下的过程是平凡的，在两端并查集祖先不同的地方连边即可。

# 实现
时间复杂度是 $O(n+m)$ 的。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
const int NR=1e6+5;
int n,m,u,v;
int pre[NR<<1],to[NR<<1],h[NR],ecnt=1;
int low[NR],dfn[NR],dfc=0,ins[NR],stk[NR],tp=0,bc=0;
int bcc[NR],szb[NR],sze[NR];
void newedge(int x,int y) {
	to[++ecnt]=y;
	pre[ecnt]=h[x];
	h[x]=ecnt;
}
void Tarjan(int u,int fe) {
	dfn[u]=low[u]=++dfc;
	stk[++tp]=u;
	ins[u]=1;
	for(int i=h[u];i;i=pre[i]){
		int v=to[i];
		if(i==(fe^1))continue;
		if(!dfn[v]) {
			Tarjan(v,i); low[u]=min(low[u],low[v]);
		} else if(ins[v]) 
			low[u]=min(low[u],dfn[v]);
	}
	stk[tp+1]=-1;
	if(dfn[u]==low[u]) {
		++bc;
		while(stk[tp+1]!=u){
			int x=stk[tp];
			ins[x]=0,bcc[x]=bc,++szb[bc];--tp;
		}
	}
}
vector<int>vec[NR];
int ind[NR],dnc[NR],fa[NR];
int find(int u){
	if(u==fa[u])return u;
	return fa[u]=find(fa[u]);
}
void merge(int x,int y){
	x=find(x),y=find(y);
	fa[x]=y;
}
unordered_map<int,bool>mp[NR];
void work() {
	cin>>n>>m;
	rep(i,1,n) h[i]=dfn[i]=low[i]=ins[i]=bcc[i]=szb[i]=sze[i]=0,ind[i]=0;
	rep(i,1,n)dnc[i]=0,fa[i]=i,mp[i].clear();
	ecnt=1;dfc=0;tp=bc=0;
	rep(i,1,m) {
		cin>>u>>v;
		newedge(u,v);newedge(v,u);
	}
	rep(i,1,n)if(!dfn[i])Tarjan(i,0);
	rep(i,1,n)vec[i].clear(),vec[i].shrink_to_fit();
	rep(i,1,n)vec[bcc[i]].push_back(i);
	rep(i,1,n)
		for(int j=h[i];j;j=pre[j])
			if(bcc[i]==bcc[to[j]]) 
				sze[bcc[i]]++,ind[i]++;
	int idx=0;
	rep(t,1,bc) {
		sze[t]>>=1;
		if(szb[t]==sze[t]){
			int lst=0;
			for(int u:vec[t]){
				if(lst)merge(u,lst);
				lst=u;
			}
		}
		else {
			for(int u:vec[t]){
				if(ind[u]==2) {
					//非外交型节点
					for(int i=h[u];i;i=pre[i]){
						int v=to[i];
						if(bcc[v]==bcc[u])merge(u,v);
					}
				}
			}
		}
	}
	rep(i,1,n)if(find(i)==i)dnc[i]=++idx;/*
	rep(i,1,n){
		cout<<"find("<<i<<")="<<find(i)<<'\n';
	}*/
	vector<pair<int,int> >ans;
	rep(i,1,n) {
		for(int j=h[i];j;j=pre[j]){
			int k=to[j];
			if(find(i)!=find(k)){
				int x=dnc[find(i)],y=dnc[find(k)];
				if(x>y)swap(x,y);
				if(!mp[x][y]){
					mp[x][y]=1;
					ans.push_back(make_pair(x,y));
				}
			}
		}
	}
	cout<<ans.size()<<'\n';
	for(auto h:ans)cout<<h.first<<' '<<h.second<<'\n';
}
int main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T;cin>>T;
	while(T--)work();
	return 0;
}
```
