发现之前模拟赛考过这个题，但是不会做。

看了一眼题解区发现全是线段树优化建图，实际上可以用倍增优化建图，虽然空间复杂度是 $O(n\log n)$ 的，但是时间复杂度是 $O(n\log n)$ 的。

首先像其他题解一样，我们类似的分析。

考虑什么时候非法，正常会想到路径被包含，或者说路径相交，且方向相反，这样是非法的。

但是看一样样例会发现第 $2$ 个样例的第二组数据，这种情况。

如果会有这种情况，那么我们判断非法将会变的非常不可做，我们需要找到一种简单的判断方法。

既然非法判不了，考虑什么时候合法。

有一个看上去很有道理的结论，如果存在合法路径，那么一定存在一种方案使得每个囚犯要么不走，要么直接走到他的终点。

考虑证明，如果存在一条路径需要从 $A\to B\to C$，且 $A\to B,B\to C$ 中有其他操作，那么这些操作一定不经过 $B$，考虑这时候以 $B$ 为根建图，先执行原本 $B\to C$ 间要执行的操作，再执行 $A\to C$，再执行原本 $A\to B$ 中执行的操作，按照这样一直做下去，可以得到满足性质的一组方案。

所以我们只需要考虑囚犯的先后顺序即可，对于路径不交的囚犯，显然他们直接没有直接的先后关系，考虑有交的情况。

- $Y$ 的起点在 $X$ 的路径上，那么这时候 $Y$ 先于 $X$。
- $Y$ 的终点在 $X$ 的路径上，这时候 $X$ 先于 $Y$。 

直接暴力建图，拓扑排序时间复杂度是 $O(n^2)$ 的，不行。

考虑优化建图。

相当于 $X$ 向终点在 $X$ 路径上的 $Y$ 连边，起点在 $X$ 路径上的 $Y$ 向 $X$ 连边。

然后拓扑排序看一下有没有环即可。

时间复杂度 $O((n+m)\log n)$，常熟很大，被线段树优化建图锤爆了。


```
#include<bits/stdc++.h>
#define Yzl unsigned long long
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
#define pi pair<int,int>
typedef long long LL;

using namespace std;

const Yzl Lty=20120712;

const int MAXN=2e5+10;
int n;
int Fa[MAXN][20],fa[MAXN],dep[MAXN],i1[MAXN][20],i2[MAXN][20],cnt;
vector<int> e[MAXN];
void add(int f,int t) {
	e[f].pb(t);
}
vector<int> E[MAXN*60];
int deg[MAXN*60];
void Add(int f,int t) {
	E[f].pb(t); ++deg[t];
}
void dfs(int u,int fa) {
	dep[u]=dep[fa]+1; Fa[u][0]=fa; i1[u][0]=++cnt; i2[u][0]=++cnt;
	for(int i=1;i<=19;++i) {
		Fa[u][i]=Fa[Fa[u][i-1]][i-1];
		if(Fa[u][i]) {
			i1[u][i]=++cnt;
			i2[u][i]=++cnt;
			Add(i1[u][i-1],i1[u][i]); Add(i1[Fa[u][i-1]][i-1],i1[u][i]);
			Add(i2[u][i],i2[u][i-1]); Add(i2[u][i],i2[Fa[u][i-1]][i-1]);
		} else i1[u][i]=i2[u][i]=0;
	}
	for(auto t:e[u]) if(t!=fa) dfs(t,u);
}
int find(int x) {
	return (fa[x]==x?x:fa[x]=find(fa[x]));
}
int LCA(int x,int y) {
	if(dep[x]<dep[y]) swap(x,y);
	for(int i=19;i>=0;--i) if(dep[Fa[x][i]]>=dep[y]) x=Fa[x][i];
	if(x==y) return x;
	for(int i=19;i>=0;--i) if(Fa[x][i]!=Fa[y][i]) x=Fa[x][i],y=Fa[y][i];
	return Fa[x][0];
}
void upd(int x,int lca,int cnt) {
	for(int i=19;i>=0;--i) if(dep[Fa[x][i]]>=lca) {
		Add(i1[x][i],cnt); Add(cnt,i2[x][i]);
		x=Fa[x][i];
	}
}
void vmain() {
	scanf("%d",&n);
	for(int i=1;i<n;++i) {
		int u,v; scanf("%d%d",&u,&v);
		add(u,v); add(v,u);
	} int Q; scanf("%d",&Q); dfs(1,0);
	for(int i=1;i<=Q;++i) {
		int x,y; scanf("%d%d",&x,&y); ++cnt;
		Add(cnt,i1[x][0]); Add(i2[y][0],cnt); 
		Add(i1[y][0],cnt); Add(cnt,i2[x][0]); 
		int lca=LCA(x,y);
		if(lca==x||lca==y) {
			if(dep[x]>dep[y]) swap(x,y);
			y=Fa[y][0]; upd(y,dep[x],cnt);
		} else {
			x=Fa[x][0]; y=Fa[y][0];
			upd(x,dep[lca],cnt); upd(y,dep[lca],cnt);
			Add(i1[lca][0],cnt); Add(cnt,i2[lca][0]);
		}
	} queue<int> q;
	for(int i=1;i<=cnt;++i) if(!deg[i]) q.push(i);
	while(!q.empty()) {
		int u=q.front(); q.pop();
		for(auto t:E[u]) {
			--deg[t]; if(!deg[t]) q.push(t);
		}
	} bool sf=0;
	for(int i=1;i<=cnt;++i) if(deg[i]) sf=1;
	puts((sf?"No":"Yes"));
	for(int i=1;i<=cnt;++i) {
		E[i].clear(); deg[i]=0;
	}
	for(int i=1;i<=n;++i) {
		e[i].clear();
	} cnt=0;
}
int main() {
	int T=1; scanf("%d",&T);
	while(T--) vmain();
	return 0;
}

```
