依旧无法切掉紫题，没救了。

首先考虑一些转化，我们给 $t$ 连一个儿子 $t'$，令 $v_{t'}=+\inf$，这样我们只需要知道从起点 $1$ 开始能够得到的最大权值，如果这个权值大于等于 $+\inf$ 的话那么就能够到达。

考虑怎么处理最大权值，我们对于每个节点维护一个二元组集合 $\{(x,y)\}$ 表示说当我的权值 $\ge x$ 的时候可以得到 $y$ 的贡献。这个二元组的理解就是说，我其实有这么多条相互之间没有依赖关系的支线，这样我可以选择我需要的部分。

首先我们只考虑 $y>0$ 的情况，你会发现我会有一些二元组是可以合成的，假如二元组 $(x_1,y_1),(x_2,y_2)$ 满足 $x_1<x_2,x_1+y_1\ge x_2$，那我吃完 $y_1$ 之后肯定会去吃 $y_2$，于是合并成 $(x_1,y_1+y_2)$。

那你考虑我在子树上面 dfs 的过程，我其实需要 $u$ 的把儿子节点的二元组集合给合并到自己身上，这些二元组是相互独立的，这些是所有儿子节点的贡献。

你对于 $u$ 自身的贡献，你首先要插入一个 $(0,v_u)$，然后你考虑怎么样维护使得这个互不依赖的性质始终满足。

你会发现假如说你 $v_u>0$，你其实不需要做任何操作，即使下面的操作都依赖于 $(0,v_u)$，但因为这个东西不吃它肯定不优，于是你不需要考虑这层依赖关系。

如果 $v_u<0$，你首先要通过合并第一维最小的二元组，把 $(0,v_u)$ 变为一个第二维大于 $0$ 的二元组 $(x_u,y_u)$，在这之后，你考虑如何去除依赖关系，因为你一定要先选择我们当前的二元组，但你会发现如果有一个二元组的第一维小于 $x_u$ 的二元组，那么我们在之后会优先选择这个二元组，导致你可以在不选择 $u$ 的情况下选择子树内部的节点，这很不好，这样的节点必须要强制合并掉，这样的话我们就可以维护这个关系。

最后求答案的时候，你可以在第一个节点，能合并就合并，这样最后会有一个 $(0,ans)$ 的二元组，$ans$ 就是能得到的最大贡献。

合并集合可以使用启发式合并，你在合并二元组的时候显然需要的是第一维最小的，所以你用堆来维护这个东西，使用可并堆就是 $O(n\log n)$，启发式合并是 $O(n\log^2n)$ 的，也可以通过。
```
#define int long long
const int N=2e5+5,inf=1e17;
int n,t,T;
int v[N];
vector<int> to[N];
void add(int a,int b){to[a].pb(b),to[b].pb(a);}
priority_queue<pii,vector<pii>,greater<pii> >q[N];
void dfs(int u,int fa){
	while(!q[u].empty())q[u].pop();
	for(int v:to[u])if(v!=fa){
		dfs(v,u);
		if(q[v].size()>q[u].size())swap(q[u],q[v]);
		while(!q[v].empty()){q[u].push(q[v].top()); q[v].pop();}
	}
	pii t=mkp(0,v[u]);
	if(v[u]>0&&u!=1){q[u].push(t); return ;}
	while((!q[u].empty())&&(t.se<0||((q[u].top().fi<=t.fi+t.se)&&(u==1))||(q[u].top().fi<=t.fi))){
		pii v=q[u].top(); q[u].pop();
		t=mkp(max(t.fi,v.fi-t.se),t.se+v.se);
	}
	if(t.se>=0)q[u].push(t);
}
void solve(){
	n=read(),t=read();
    for(int i=1;i<=n+1;i++)to[i].clear();
	for(int i=1;i<=n;i++)v[i]=read();
	for(int i=1;i< n;i++)add(read(),read());
	n++,v[n]=inf,add(t,n);
	dfs(1,0);
	if((!q[1].empty())&&(q[1].top().fi==0)&&(q[1].top().se>=inf))puts("escaped");
	else puts("trapped");
}
signed main(){
	T=read();
	while(T--)solve();
}
```
