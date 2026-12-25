# [P13997](https://www.luogu.com.cn/problem/P13997)

思路：很好的题，路径异或问题考虑树上差分，把询问拆成四个部分：

1. $1$ 到 $x$ 的路径，$\bigoplus_{i=1}^{x} a_i-dep_i+dep_x$。
2. $1$ 到 $y$ 的路径，$\bigoplus_{i=1}^{y} a_i+dep_i+dep_x-dep_{LCA}\times 2$。
3. $1$ 到 $\operatorname{LCA}$ 的路径，$\bigoplus_{i=1}^{LCA} a_i-dep_i+dep_x$。
4. $1$ 到 $fa_{LCA}$ 的路径，$\bigoplus_{i=1}^{fa_{LCA}} a_i+dep_i+dep_x-dep_{LCA}\times 2$。

把 $a_i+dep_i\longrightarrow a_i$ 接下来就是求 $\bigoplus a_i+k$。考虑经典 trick：拆位，求每一位的贡献。接下来就是求 $\bigoplus \operatorname{bit}_x(a_i+k)$。考虑把这个式子拆开 $\operatorname{bit}_x(a_i+k)=\operatorname{bit}_x(a_i)\oplus \operatorname{bit}_x(k)\oplus [a_i\bmod 2^x+k \bmod 2^x \ge2^x]$。前两项好求，最后一项通过移项的 $k \bmod 2^x \ge2^x - a_i\bmod 2^x$。用树状数组维护树上前缀即可。时间复杂度 $\mathcal{O}(n\log ^2 n)$。

### code

```cpp
int n,q;
int a[N];
vector<pii> qr1[N],qr2[N];
int w[N];
vector<int> E[N];
int son[N];
int dep[N],fa[N],top[N],sz[N];
int pre[N];
int W;
int S;
int V;
int ans[N];
inline void dfs1(int x,int f){
	fa[x]=f;
	sz[x]=1;
	for(auto to:E[x]){
		if(to==f) continue;
		dep[to]=dep[x]+1;
		dfs1(to,x);
		sz[x]+=sz[to];
		if(sz[son[x]]<sz[to]) son[x]=to;
	}
}
inline void dfs2(int x,int tp){
	top[x]=tp;
	if(son[x]) dfs2(son[x],tp);
	for(auto to:E[x]){
		if(to==fa[x]||to==son[x]) continue;
		dfs2(to,to);
	}
}
inline int LCA(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=fa[top[x]];
	}
	return dep[x]<dep[y]?x:y;
}
struct Fenwick{
	int t[M];
	int tot=0;
	inline void init(){
		for(int i=1;i<=tot;++i) t[i]=0;
	}
	inline void add(int x){
		for(++x;x<=tot;x+=lowbit(x)) t[x]^=1;
	}
	inline int query(int x){
		int res=0;
		for(++x;x;x-=lowbit(x)) res^=t[x]; 
		return res;
	}
}BIT;
inline void dfs(int x){
	pre[x]=pre[fa[x]]^w[x];
	for(auto to:E[x]){
		if(to==fa[x]) continue;
		dfs(to);
	}
}
inline void dfs3(int x,int opt){
	BIT.add(V-(w[x]&S));
	auto Q=((opt==1)?qr1[x]:qr2[x]);
	for(auto [k,id]:Q){
		bool c=BIT.query(k&S);
		ans[id]^=((c^((pre[x]>>W)&1)^((dep[x]&1)?0:((k>>W)&1)))<<W);
	}
	for(auto to:E[x]){
		if(to==fa[x]) continue;
		dfs3(to,opt);
	}
	BIT.add(V-(w[x]&S));
}
inline void work(int opt){
	dfs(1);
	for(int i=0;i<=log2(n)+1;++i){
		BIT.tot=(1<<i);
		W=i;S=(1<<i)-1;
		V=(1<<i);
		dfs3(1,opt);
	}
}
inline void solve(){
	read(n,q);
	for(int i=1;i<=n;++i){
		read(a[i]);
	}
	for(int i=1;i<n;++i){
		int u,v;
		read(u,v);
		E[u].pb(v);
		E[v].pb(u);
	}
	dfs1(1,0);
	dfs2(1,1);
	for(int i=1;i<=q;++i){
		int x,y;
		read(x,y);
		int lca=LCA(x,y);
		qr1[x].pb(dep[x],i);
		qr1[lca].pb(dep[x],i);
		qr2[y].pb((unsigned int)dep[x]-dep[lca]*2,i);
		qr2[fa[lca]].pb((unsigned int)dep[x]-dep[lca]*2,i);
	}
	for(int i=1;i<=n;++i) w[i]=a[i]-dep[i];
	work(1);
	for(int i=1;i<=n;++i) w[i]=a[i]+dep[i];
	work(2);
	for(int i=1;i<=q;++i){
		write(ans[i]);
		putchar('\n');
	}
}
```
