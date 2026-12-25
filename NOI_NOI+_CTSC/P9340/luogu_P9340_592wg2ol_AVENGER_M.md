## 前言

什么大炮轰蚊子算法展览会，LCT ODT 回滚莫队什么的都上了，这种板题写这些东西真的有意义吗。

做这道题的起因是模拟赛中因为类似题目活该被同学击败。于是我要写一个启发式合并的题解。

## 正文

每个询问答案是每个询问区间内节点到根的路径并、不浅于这些节点的 LCA 的点个数，因为每个节点为了抵达别的其他点，需要且仅需要这些点（必须先爬到 LCA，然后就没必要继续往上爬了）。

观察到满足前面条件、且比 LCA 还靠上的节点数量极易计算（用 RMQ+LCA 即可），这里就直接讲求满足前者的点数好了。

处理好每个节点对应的**景点**下标。

接下来我们计算一个节点 $x$ 对答案的贡献。一个**询问**区间中的点经过 $x$ 当且仅当这个区间的景点包含至少一个 $x$ 的后代。

假设我们的节点 $x$ 子树内已经加入了下标集合 $S$。我们新加入一个下标 $k$ 时，假设 $k$ 在集合中的前驱是 $L$（不存在为 $0$），后继是 $R$（不存在为 $m+1$），那么询问区间 $[l,r]$ 被加贡献，也即没跨过原先 $S$ 中的下标，但是跨过了 $k$ 当且仅当 $L<l\le k,k\le r<R$。

我们处理好所有这样的信息后即可离线扫描线。看上去这样就可以启发式合并加入后代所有下标碾平了，但是这还不够。

观察到一个节点把**重儿子**的集合 $O(1)$ 抢走后，还需要再模拟一遍上面的加下标操作。这样等于启发式合并了个寂寞。由于这里模拟的操作与重儿子进行的操作全等，我们把这里的权值推给重儿子就行了。

例如说，如果一个节点和它轻儿子子树的下标是 $\{1,4,5\}$，重儿子子树是 $\{2,7\}$，那么我们程序只用把重儿子所进行的操作多加一遍，然后 $2,7$ 直接交给父亲，最后把 $1,4,5$ 照常插入即可。具体实现看代码。

时间复杂度 $O((n+m)\log^2n+q\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

int n,m;
int fat[100005],dep[100005],amt[100005],gson[100005],lkr[100005],flog[100005],rmq[100005][17];
int q,tr[100005],ans[100005];
vector<int>mp[100005],V[100005];
vector<pair<int,int> >W[100005],Q[100005];

set<int>s[100005];

void dfs(int x,int fa){
	fat[x]=fa;dep[x]=dep[fa]+1;amt[x]=1;
	for(auto y:mp[x]){
		if(y==fa)continue;
		dfs(y,x);amt[x]+=amt[y];
		if(amt[y]>amt[gson[x]])gson[x]=y;
	}
}

void adddsu(int x,int ky,int v){
	set<int>::iterator itr=s[x].upper_bound(ky);
	int L=0,R=m+1;
	if(itr!=s[x].end())R=*itr;if(itr!=s[x].begin())L=*--itr;
	W[L+1].push_back(make_pair(ky,v));W[L+1].push_back(make_pair(R,-v));
	W[ky+1].push_back(make_pair(ky,-v));W[ky+1].push_back(make_pair(R,v));
	s[x].insert(ky);
}

void dfsEX(int x,int fa,int cr){
	lkr[x]=cr;
	if(gson[x])dfsEX(gson[x],x,cr);
	for(auto uu:V[x])adddsu(cr,uu,dep[x]-dep[cr]+1);
	for(auto y:mp[x]){
		if(y==fa||y==gson[x])continue;
		dfsEX(y,x,y);for(auto uu:s[y])adddsu(cr,uu,dep[x]-dep[cr]+1);
	}
}

int LCA(int x,int y){
	while(1){
		if(lkr[x]==lkr[y])return dep[x]<dep[y]?x:y;
		if(dep[lkr[x]]>dep[lkr[y]])x=fat[lkr[x]];
		else y=fat[lkr[y]];
	}
}

void addbit(int x,int v){
	for(;x<=m;x+=(x&-x))tr[x]+=v;
}

int querybit(int x){
	int ca=0;for(;x;x&=(x-1))ca+=tr[x];
	return ca;
}

int main(){
	cin.tie()->sync_with_stdio(0);
	cin>>n>>m>>q;
	for(int i=2;i<=m;i++)flog[i]=flog[i>>1]+1;
	for(int i=1;i<n;i++){
		int x,y;cin>>x>>y;
		mp[x].push_back(y);
		mp[y].push_back(x);
	}
	for(int i=1;i<=m;i++){
		int x;cin>>x;rmq[i][0]=x;
		V[x].push_back(i);
	}
	dfs(1,1);dfsEX(1,1,1);
	for(int o=1;o<17;o++)for(int i=1;i+(1<<o)-1<=m;i++){
		rmq[i][o]=LCA(rmq[i][o-1],rmq[i+(1<<o-1)][o-1]);
	}
	for(int i=1;i<=q;i++){
		int x,y,len;cin>>x>>y;len=flog[y-x+1];
		ans[i]=1-dep[LCA(rmq[x][len],rmq[y-(1<<len)+1][len])];
		Q[x].push_back(make_pair(y,i));
	}
	for(int i=1;i<=m;i++){
		for(auto uu:W[i])addbit(uu.first,uu.second);
		for(auto uu:Q[i])ans[uu.second]+=querybit(uu.first);
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
	return 0;
}
```

## 实现技巧/警示

1. 一个点的操作权值其实就是它在自己的重链上的深度。

2. 插入一个点时，`upper_bound` 完后不要忘了插入！！！
