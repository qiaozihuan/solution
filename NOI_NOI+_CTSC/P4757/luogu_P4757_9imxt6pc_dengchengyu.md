### [P4757 [CERC2014] Parades](https://www.luogu.com.cn/problem/P4757)

模拟赛场切的一道题。

由于贪心不可做，所以考虑 DP，首先想设 $f_x$ 表示子树 $x$ 内最多选多少条路径。

那么考虑把路径挂在 LCA 上选，对于当前点 $x$，对于一条路径 $(u,v)$ 满足 $\text{LCA}(u,v)=x$，选这条路径的贡献就是 $f_u+f_v+1$ 再加上这条路径上挂着的那些子树的贡献。

除此之外选路径 $(u,v)$ 还要满足 $x$ 的在 $u$ 和 $v$ 方向上的边没有选，于是我们改进状态，加入状态压缩，设 $f_{x,S}$ 表示选了儿子集合 $S$ 的答案。

我们可以先用这些路径初始化 $f$，然后再 $3^{10}$ 枚举子集合并 $f$。

最后的问题如何算路径的贡献，有了状态压缩的 $f$ 后就很容易做这个问题，对于 $x,fa_x$，我们只要把 $f_{fa_x,U-x}$ 加到 $x$ 的子树中即可，其中 $U$ 表示全集。

可以使用树状数组运用差分做子树加、单点查。

时间复杂度 $O(3^{d}n+(m+n)\log n)$，其中 $d$ 为节点的度数。

代码：

```cpp
const int N=1005;
int n,m,dfn1,dfn[N],top[N],son[N],sz[N],dep[N],fa[N],lst[N];
vi g[N];
vp q[N];
void dfs1(int x,int y) {
	sz[x]=1, fa[x]=y, dep[x]=dep[y]+1;
	for(int v:g[x]) {
		if(v==y) continue;
		dfs1(v,x);
		sz[x]+=sz[v];
		if(sz[v]>sz[son[x]]) son[x]=v;
	}
}
void dfs2(int x) { 
	dfn[x]=++dfn1;
	if(son[fa[x]]==x) top[x]=top[fa[x]];
	else top[x]=x;
	if(son[x]) dfs2(son[x]);
	for(int v:g[x]) {
		if(v!=son[x] && v!=fa[x]) dfs2(v);
	}
	lst[x]=dfn1;
}
int lca(int x,int y) {
	while(top[x]!=top[y]) {
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) return y;
	return x;
}
#define lowbit(x) (x&(-x))
struct BIT{
	int s[N];
	void add(int x,int y) {
		while(x<=n) s[x]+=y,x+=lowbit(x);
	}
	int query(int x) {
		int res=0;
		while(x) res+=s[x],x-=lowbit(x);
		return res;
	}
}bit;
int num[N],f[1024],a[N];
void solve(int x) {
	for(int v:g[x]) {
		if(v==fa[x]) continue;
		solve(v);
	}
	int tot=0;
	for(int v:g[x]) {
		if(v==fa[x]) continue;
		num[v]=tot++;
	}
	fu(i,0,1<<tot) f[i]=0;
	for(int v:g[x]) if(v!=fa[x]) f[1<<num[v]]=a[v]; 
	for(auto i:q[x]) {
		int u=0,v=0;
		if(i.fi!=x) for(auto j:g[x]) {
			if(j==fa[x]) continue;
			if(dfn[i.fi]>=dfn[j]&&dfn[i.fi]<=lst[j]) {u=1<<num[j]; break;}
		}
		if(i.se!=x) for(auto j:g[x]) {
			if(j==fa[x]) continue;
			if(dfn[i.se]>=dfn[j]&&dfn[i.se]<=lst[j]) {v=1<<num[j]; break;}
		}
		f[u|v]=max(f[u|v],bit.query(dfn[i.fi])+bit.query(dfn[i.se])+a[i.fi]+a[i.se]+1);
	}
	fu(i,0,1<<tot) for(int j=i;j;j=(j-1)&i) {
		f[i]=max(f[i],f[j]+f[i^j]);
	}
	a[x]=f[(1<<tot)-1];
	for(int v:g[x]) {
		if(v==fa[x]) continue;
		int t=f[((1<<tot)-1)^(1<<num[v])];
		bit.add(dfn[v],t), bit.add(lst[v]+1,-t);
	}
}
signed main(){
	int Test=0;
	read(Test);
	while(Test--){
	read(n);
	fo(i,1,n) g[i].clear(), son[i]=0, bit.s[i]=0, a[i]=0, q[i].clear();
	dfn1=0;
	fu(i,1,n) {
		int u,v; read(u,v);
		g[u].pb(v), g[v].pb(u);
	}
	dfs1(1,0); dfs2(1);
	read(m);
	fo(i,1,m) {
		int u,v; read(u,v);
		q[lca(u,v)].pb({u,v});
	}
	solve(1);
	write(a[1],'\n');
	}
	return 0;
}
```
