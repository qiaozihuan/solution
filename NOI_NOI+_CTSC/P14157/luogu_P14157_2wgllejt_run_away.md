### 题意

一棵 $n$ 个点的树，可以选择 $u,i$，花费 $a_i$ 的代价把 $u$ 子树内距离它为 $i$ 的点染色，求把所有点都染色的最小代价。

### 分析

官解做法。

设 $f_{u,i}$ 为把 $u$ 子树内距离它为 $i$ 的点染色的最小代价。

显然的转移为 $f_{u,i}=\min(a_i,\sum f_{v,i-1})$，因为先在 $v$ 染再在 $u$ 染不如直接在 $u$ 染。

答案为 $\sum f_{1,i}$，这样是 $O(n^2)$ 的。

考虑优化，深度不同的点之间没有关系，所以可以单独考虑每一层的染色情况。

当前考虑第 $i$ 层，把 $dep_u=i$ 的点拿出来建虚树。

![](https://sua.ac/wiki/2022-icpc-nanjing/e-editorial.png)

观察上图，有 $f_u=\min(\min\limits_{j=i-dep_u}^{i-dep_{pre}-1}a_j,\sum f_v)$，其中 $v,pre$ 分别为 $u$ 在虚树中的儿子和父亲。

前一部分的意义是为了正好把 $u$ 子树内的叶子染完，可以在 $u\to pre$ 这条路径上除了 $pre$ 外的点中选任意一个操作。由于深度是连续的，可以直接用各种数据结构求。

最后的答案依旧是 $f_1$。

由于虚树点数总和是 $O(n)$ 的，所以总复杂度 $O(n\log n)$，代码实现比较简单。

### Code

```c++
const ll maxn=2e5+5,mod=998244353;
ll n,a[maxn][20],f[maxn][20],dep[maxn],dfn[maxn],b[maxn];
vector<ll>son[maxn],p[maxn],g[maxn];
inline ll getmin(ll l,ll r){
	ll len=__lg(r-l+1);
	return min(a[l][len],a[r-(1<<len)+1][len]);
}
inline void dfs(ll u,ll pre){
	dep[u]=dep[f[dfn[u]=++dfn[0]][0]=pre]+1,p[dep[u]].push_back(u);
	for(auto v:son[u]){
		if(v==pre)continue;
		dfs(v,u);
	}
}
inline ll Min(ll a,ll b){return dfn[a]<dfn[b]?a:b;}
inline ll lca(ll u,ll v){
	if(u==v)swap(u,v);
	if((u=dfn[u])>(v=dfn[v]))swap(u,v);
	ll len=__lg(v-u++);
	return Min(f[u][len],f[v-(1<<len)+1][len]);
}
inline ll dp(ll u,ll pre,ll now){
	ll res=0,cnt=0;
	for(auto v:g[u])if(v!=pre)res+=dp(v,u,now),++cnt;
	g[u].clear(),res=(!cnt)?INT_MAX:res;
	return min(res,getmin(now-dep[u]+1,now-dep[pre]));
}
inline void mian(){
	n=read(),dfn[0]=0;
	for(ll i=1;i<=n;++i)a[i][0]=read();
	for(ll j=1;(1<<j)<=n;++j){
		for(ll i=1;i+(1<<j)-1<=n;++i){
			a[i][j]=min(a[i][j-1],a[i+(1<<(j-1))][j-1]);
		}
	}
	for(ll i=1;i<=n;++i)son[i].clear(),p[i].clear();
	for(ll i=1;i<n;++i){
		ll u=read(),v=read();
		son[u].push_back(v);
		son[v].push_back(u);
	}
	dfs(1,0);
	for(ll j=1;(1<<j)<=n;++j){
		for(ll i=1;i+(1<<j)-1<=n;++i){
			f[i][j]=Min(f[i][j-1],f[i+(1<<(j-1))][j-1]);
		}
	}
	ll ans=a[1][0];
	for(ll i=2;i<=n&&!p[i].empty();++i){
		sort(p[i].begin(),p[i].end(),[](ll a,ll b){return dfn[a]<dfn[b];});
		ll top=0;
		for(ll j=0;j<p[i].size()-1;++j)b[++top]=p[i][j],b[++top]=lca(p[i][j],p[i][j+1]);
		b[++top]=p[i][p[i].size()-1],b[++top]=1;
		sort(b+1,b+top+1,[](ll a,ll b){return dfn[a]<dfn[b];});
		top=unique(b+1,b+top+1)-b-1;
		for(ll j=1;j<top;++j){
			ll lc=lca(b[j],b[j+1]);
			g[lc].push_back(b[j+1]);
			g[b[j+1]].push_back(lc);
		}
		ans+=dp(1,0,i);
	}
	write(ans);
}
```
