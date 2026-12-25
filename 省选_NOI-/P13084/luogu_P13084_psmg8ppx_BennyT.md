# P13084 \[NOISG 2017] I want to be the very best too! / 宝可梦大师 题解

大 DS 太美妙了。

## 思路

首先看到题目对经过的点的权值不能超过 $L_q$ 的限制就容易想到 kruskal 重构树，考虑按每一个点的 $L_i$ 降序排序，然后从前到后每一个点 $x$，对所有它周围的 $L_i$ 比他小的点连边（即 $x$ 是它们的祖先）（话说为什么没在题解区看见这种重构树）。

然后对于询问，我们就一直在重构树上往上跳直到要跳的点的 $L_i>L_q$，然后以当前点为根的子树内的点就可以随便走了。那么此时问题就变为动态修改单点颜色和查询子树区间颜色数了。

此时容易想到 $O(n^\frac{5}{3})$ 的带修莫队解法，但这太不优美了，考虑树链求并。

考虑相同颜色的点之间产生的重复贡献。假设 $x,y$ 的颜色相同，那么是不是会对 $\operatorname{LCA}(x,y)$ 到根节点的路径上的点产生重复贡献，所以差分一下，在 $\operatorname{LCA}(x,y)$ 处给贡献减一即可。

那么对于所有颜色相同的点，类似的，按 dfn 序升序排序，然后给所有相邻点的 LCA 的贡献减一，用 set 维护每种颜色的点即可。

设 $n=R\times C$，时间复杂度为 $O((n+q)\log n)$

欸不对我怎么暴力跳父节点过了？

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int inf=5e4;
int n,m,q,a[50010],c[50010],ff[4][2]={{0,-1},{0,1},{1,0},{-1,0}},p[50010],fa[50010];
int get(int x,int y){//求(x,y)对应的编号 
	return (x-1)*m+y;
}
int X(int v){//求编号对应的x 
	return (v-1)/m+1;
}
int Y(int v){//求编号对应的y 
	return v-(v-1)/m*m;
}
int find(int x){//并查集 
	return fa[x]=(fa[x]==x?x:find(fa[x]));
}
bool cmp(int x,int y){//kruskal重构树排序函数 
	return a[x]<a[y];
}
vector<int> G[50010];//图 
set<int> s[50010];//set维护每种颜色的点 
int dfn[50010]/*dfn序*/,_dfn[50010],sz[50010]/*子树大小*/,st[50010][17]/*dfn序求LCA*/,lg2[50010],dep[50010]/*深度*/,tsp,stf[50010][17]/*倍增跳父节点*/;
int tr[50010];//树状数组 
int lowbit(int x){
	return x&(-x);
}
void add(int x,int v){
	for(int i=x;i<=n*m;i+=lowbit(i))tr[i]+=v;
}
int trfind(int x){
	int ans=0;
	for(int i=x;i;i-=lowbit(i))ans+=tr[i];
	return ans; 
}
void kruskal(){//重构树 
	for(int i=1;i<=n*m;i++)p[i]=fa[i]=i;
	sort(p+1,p+1+n*m,cmp);
	for(int i=1;i<=n*m;i++){
		int x=p[i];
		for(int k=0;k<4;k++){
			if(X(x)+ff[k][0]>=1&&X(x)+ff[k][0]<=n&&Y(x)+ff[k][1]>=1&&Y(x)+ff[k][1]<=m){
				int y=get(X(x)+ff[k][0],Y(x)+ff[k][1]);
				if(a[y]>a[x])continue;
				if(find(x)!=find(y)){
					int fy=find(y);
					G[x].push_back(fy);
					fa[fy]=x;
				}
			}
		}
	}
}
void dfs(int x,int xfa){//dfs预处理 
	dep[x]=dep[xfa]+1;
	sz[x]=1;
	dfn[x]=++tsp;
	_dfn[tsp]=x;
	stf[x][0]=xfa;
	for(int i=1;i<=15;i++)stf[x][i]=stf[stf[x][i-1]][i-1];
	st[tsp][0]=x;
	s[c[x]].insert(tsp);
	for(int y:G[x]){
		dfs(y,x);
		sz[x]+=sz[y];
	}
}
int getst(int l,int r){//dfn序求LCA st表查询 
	int d=lg2[r-l+1];
	if(dep[st[l][d]]<=dep[st[r-(1<<d)+1][d]])return st[l][d];
	return st[r-(1<<d)+1][d];
}
int LCA(int x,int y){ 
	if(x==y)return x;
	if(dfn[x]<dfn[y])return stf[getst(dfn[x]+1,dfn[y])][0];
	return stf[getst(dfn[y]+1,dfn[x])][0];
}
void init(){//初始化 
	for(int i=2;i<=n*m;i++)lg2[i]=lg2[i>>1]+1;
	for(int i=1;i<=16;i++){
		for(int x=1;x+(1<<i)-1<=n*m;x++){
			if(dep[st[x+(1<<i-1)][i-1]]<=dep[st[x][i-1]])st[x][i]=st[x+(1<<i-1)][i-1];
			else st[x][i]=st[x][i-1];
		}
	}
	for(int i=1;i<=inf;i++)if(s[i].size()>1){//先把所有相邻节点的LCA-1 
		auto it1=s[i].begin(),it2=it1;
		it1++;
		while(it1!=s[i].end()){
			int lca=LCA(_dfn[*it1],_dfn[*it2]);
			add(dfn[lca],-1);
			it1++;it2++;
		}
	}
}
void ins(int x,int v){//新加入/删除了一个节点x 
	auto it=s[c[x]].lower_bound(dfn[x]);
	if(it!=s[c[x]].begin()){
		auto it2=it;it2--;
		int lca=LCA(_dfn[*it],_dfn[*it2]);
		add(dfn[lca],v);
	}
	auto it2=it;it2++;
	if(it2!=s[c[x]].end()){
		int lca=LCA(_dfn[*it],_dfn[*it2]);
		add(dfn[lca],v);
	}
}
void del(int x,int v){//把x删除后/把x加入前和他相邻的两个点原本的LCA贡献要加上/删去 
	auto it=s[c[x]].lower_bound(dfn[x]);
	if(it!=s[c[x]].end()&&it!=s[c[x]].begin()){
		auto it2=it;
		it2--;
		int lca=LCA(_dfn[*it],_dfn[*it2]);
		add(dfn[lca],v);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>a[get(i,j)];
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>c[get(i,j)];
		}
	}
	kruskal();
	int rt=p[n*m];
	dfs(rt,0);
	init();
	while(q--){
		int op,yy,xx,v;
		cin>>op>>yy>>xx>>v;
		int x=get(xx,yy);
		if(op==1){
			ins(x,1);//把x删掉 
			s[c[x]].erase(dfn[x]);
			del(x,-1);
			c[x]=v;
			del(x,1); 
			s[c[x]].insert(dfn[x]);
			ins(x,-1);//把x插入 
		}
		else{
			if(a[x]>v){
				cout<<"0\n";
				continue;
			}
			else{
				for(int i=15;~i;i--)if(stf[x][i]&&a[stf[x][i]]<=v)x=stf[x][i];//倍增跳父节点 
				cout<<sz[x]+trfind(dfn[x]+sz[x]-1)-trfind(dfn[x]-1)<<'\n';
			}
		}
	}
	return 0;
}
```
