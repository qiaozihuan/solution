显然连通图为树时限制是最强的，只要考虑树的情况。

先考虑 $3n$ 次操作，固定一个人在根节点，另一个人遍历整棵树，当一个节点的子树都遍历完时，如果根节点的人没有到过这个节点，就交换 $2$ 个人，这个可以根据儿子个数的奇偶性判断。

代码大概长这样：

```cpp
void solve(int x,int y,vector<int>&t,int &s){
	t.push_back(x);
	int ct=0;
	for(auto v:g[x])if(v!=y){
		solve(v,x,t,s);
		ct^=1,t.push_back(x);
	}
	if(!ct)++s,t.push_back(0);
}
```

发现因为固定了一个人在根节点，那么每次交换只能有 $1$ 的贡献，考虑让 $2$ 个人同时移动，这样每次交换可能有 $2$ 的贡献。

考虑将根节点的子树分成 $2$ 个集合 $S1,S2$，集合大小是子树大小之和，那么总操作次数就是 $\max(|S1|,|S2|)+2n$。

我们只要找到一种划分方式，使 $\max(|S1|,|S2|)\le \frac {2}{3}n$ 就行了。

首先不能有大小超过 $\frac{2}{3}n$ 的子树，我们取重心为根即可满足这个条件。

然后我们将所有子树按 $sz$ 从大到小排序，每次把当前最大的子树加入较小的集合中，这样就能满足条件。

证明考虑反证法，假设这样不满足条件，设 $|S2|\gt \frac{2}{3}n$，那么有 $|S1|\lt \frac{1}{3}n，|S2|-|S1|\gt \frac {1}{3}n$，说明我们最后往 $|S2|$ 中加入了一棵 $sz\gt \frac{1}{3}n$ 的子树，但因为我们是从大到小加入，所以这棵子树应该要先于 $S1$ 中的子树被加入，矛盾。

代码其实不难写：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,m,sz[N],s1,s2,rt;
bool vis[N];
vector<int>e[N],g[N],t1,t2;
vector<pair<int,int> >op;
bool cmp(int x,int y){
	return sz[x]>sz[y];
}
void dfs(int x){
	vis[x]=true,sz[x]=1;
	int mx=0;
	for(auto v:e[x])if(!vis[v]){
		g[x].push_back(v),g[v].push_back(x);
		dfs(v);
		sz[x]+=sz[v];
		mx=max(mx,sz[v]);
	}
	mx=max(mx,n-sz[x]);
	if(mx<=n/2)rt=x;
}
void solve(int x,int y,vector<int>&t,int &s){
	t.push_back(x);
	int ct=0;
	for(auto v:g[x])if(v!=y){
		solve(v,x,t,s);
		ct^=1,t.push_back(x);
	}
	if(!ct)++s,t.push_back(0);
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1,x,y;i<=m;++i){
		scanf("%d%d",&x,&y);
		e[x].push_back(y),e[y].push_back(x);
	}
	dfs(1);
	sort(g[rt].begin(),g[rt].end(),cmp);
	for(auto v:g[rt]){
		if(s1<=s2)solve(v,rt,t1,s1),t1.push_back(rt);
		else solve(v,rt,t2,s2),t2.push_back(rt);
	}
	while(s1<s2)++s1,t1.push_back(0);
	while(s2<s1)++s2,t2.push_back(0);
	int i=0,j=0,ct=0;
	while(i<t1.size()||j<t2.size()){
		while(i<t1.size()&&t1[i]!=0)op.emplace_back(ct,t1[i++]);
		while(j<t2.size()&&t2[j]!=0)op.emplace_back(ct^1,t2[j++]);
		if(i==t1.size())break;
		op.emplace_back(-1,-1),ct^=1;
		++i,++j;
	}
	printf("%d %d\n",rt,op.size());
	for(auto [x,y]:op){
		if(x==-1)puts("Swap");
		else if(x)printf("Chen %d\n",y);
		else printf("Ran %d\n",y);
	}
	return 0;
}
```
