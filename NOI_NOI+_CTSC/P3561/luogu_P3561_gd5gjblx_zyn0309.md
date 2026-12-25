[$\text{Link}$](https://www.luogu.com.cn/problem/P3561)

神人做法。

## 思路
我们知道竞赛图缩点之后是一个 DAG，这个 DAG 满足所有点都向拓扑序在它之后的点连边。

那么答案就很明了了，点 $i$ 的答案就是它所在强连通分量的大小加上所有拓扑序在它之后的强连通分量的大小。

然后考虑如何构造方案。相当于要在当前强连通分量找一个以 $i$ 为起点的哈密顿路径，然后在它之后的每个强连通分量都找一个哈密顿路径。

先考虑如何在一个强连通的竞赛图中找一个 $i$ 开头的哈密顿路径。

以 $i$ 为根建一颗 dfs 树，因为是竞赛图，一个点 $u$ 和它的子树一定形成一个这样的图，不然会违反 dfs 树的性质（儿子顺序是从左到右，红色箭头指这个子树里的所有点都向另一个子树里的所有点连边）。

![](https://cdn.luogu.com.cn/upload/image_hosting/i8ekbe1c.webp)

现在假设我们已经在每个子树里找了一条以子树的根为起点的哈密顿路径，那我们一定可以把每个儿子的链尾连向上一个儿子的链头。递归做这个就能找到一条哈密顿路径。

我做的时候没有仔细想，把它当成哈密顿回路了，教了一发发现过不了。因为链尾不一定连向链头，所以如果一个点在这个链中间就是不合法的。

然后鬼脑开始发力，链尾不连向链头会不合法，那我们只找链尾连向链头的不久好了。

考虑随机化，每次从强连通分量里随机找一个点当根，随机顺序往儿子走。不断做这个知道找到一个链尾连向链头。

[交上去](https://www.luogu.com.cn/record/303319738)发现只 TLE 了一个点，为了让我们随便找的链尾尽可能连向链头，我们从入度前 100 大的点里面选点来当根，即可轻松通过。

::::info[Code]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
using namespace std;
const int N=2e3+10;
int n,dfn[N],low[N],cnt,p[N],len,color[N],color_cnt,siz[N],sum[N],ed[N],to[N],head[N],w[N],d[N];
vector<int>node[N];
bitset<N>e[N],in,rnk[N];
mt19937 rnd(3456536);
inline void tarjan(int u){
	dfn[u]=low[u]=++cnt;
	p[++len]=u;
	in[u]=1;
	for(int v=1;v<=n;++v){
	  if(!e[u][v])continue;
	  if(!dfn[v]){
		tarjan(v);
		low[u]=min(low[u],low[v]);
	  }
	  else if(in[v])low[u]=min(low[u],dfn[v]);
	}
	if(dfn[u]==low[u]){
	  ++color_cnt;
	  head[color_cnt]=u;
	  while(1){
		color[p[len]]=color_cnt;
		++siz[color_cnt];
		in[p[len]]=0;
		node[color_cnt].pb(p[len]);
		if(p[len--]==u)break;
	  }
	}
}
inline void dfs(int u){
	in[u]=1;
	vector<int>son,P(n);
	for(int i=0;i<n;++i)P[i]=i+1;
	shuffle(P.begin(),P.end(),rnd);
	for(int i=0;i<n;++i){
	  int v=P[i];
	  if(in[v]||!e[u][v]||color[u]!=color[v])continue;
	  dfs(v);
	  son.pb(v);
	}
	if(son.empty()){
	  ed[u]=u;
	  return;
	}
	to[u]=son.back();
	ed[u]=ed[son[0]];
	for(int i=son.size()-1;i>0;--i)to[ed[son[i]]]=son[i-1];
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=2;i<=n;++i)
	for(int j=1;j<i;++j){
	  int x;
	  cin>>x;
	  if(x)e[j][i]=1;
	  else e[i][j]=1;
	}
	for(int i=1;i<=n;++i)if(!dfn[i])tarjan(i);
	for(int i=1;i<=n;++i)
	for(int j=1;j<=n;++j){
	  if(e[i][j]&&color[i]!=color[j])
		rnk[color[j]][color[i]]=1;
	}
	for(int i=1;i<=color_cnt;++i)w[rnk[i].count()+1]=i;
	for(int i=color_cnt;i>=1;--i)sum[i]=sum[i+1]+siz[w[i]];
	for(int i=1;i<=n;++i)
	for(int j=1;j<=i;++j){
	  if(e[i][j]&&color[i]==color[j])
		++d[j];
	}
	for(int i=1;i<=color_cnt;++i){
	  sort(node[i].begin(),node[i].end(),[&](int x,int y){return d[x]>d[y];});
	  while(1){
		in.reset();
		head[i]=node[i][rnd()%min((int)node[i].size(),100)];
		dfs(head[i]);
		if(e[ed[head[i]]][head[i]]||head[i]==ed[head[i]])break;
	  }
	  to[ed[head[i]]]=head[i];
	}
	for(int i=1;i<=n;++i){
	  int rk=rnk[color[i]].count()+1;
	  cout<<sum[rk]<<" ";
	  in.reset();
	  int u=i;
	  while(u){
		in[u]=1;
		cout<<u<<" ";
		if(!in[to[u]])u=to[u];
		else u=head[w[rk+1]],++rk;
	  }
	  cout<<"\n";
	}
	return 0;
}
/*
这是个竞赛图。

recall 一下竞赛图的性质。

找最长哈密瓜路径，那我们应该要先缩点。

竞赛图缩点之后会变成一个链状结构，我们肯定能做到答案是从这个点所在强连通分量开始的点数之和。

现在问题变成了要在任意一个强连通分量里面找一条哈密瓜路径。

建出强连通分量的 dfs 树，注意单向的图会有横叉边。

因为是竞赛图，我们 dfs 树上后分叉出去的一定全都指向先分叉出去的。

把后分叉出去的链底指向先分叉出去的链头，递归做这个即可。

*/
```

::::
