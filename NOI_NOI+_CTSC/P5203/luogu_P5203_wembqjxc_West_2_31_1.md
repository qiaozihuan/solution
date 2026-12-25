通过观察题目可得，两条非树边与树边形成环的充要条件为两点非树边的端点之间的路径有重合部分。

于是题目等价于，给你一大堆路径，问你有边交的路径对数。

于是一个很套路的方法是把 $U \to V$ 的路径断成 $U \to \operatorname{LCA}(U,V)$ 和 $V \to \operatorname{LCA}(U,V)$。

由于我们要统计边交，所以我们钦定每个节点连向其父亲的边的贡献统计到该节点上。

所以实际上 $U \to \operatorname{LCA}(U,V)$ 和 $V \to \operatorname{LCA}(U,V)$ 的边的贡献就是 $\operatorname{LCA}(U,V)$ 的两个连向 $U$ 和 $V$ 的儿子（记为 $Utop$ 和 $Vtop$）的点的贡献。

具体地，假设我们要统计一条数轴上一堆区间的交，其实差分一下，每个区间的贡献直接记为左端点的贡献，再前缀和回去，一个区间覆盖其他区间的数量就是左右端点前缀和的差。

把数轴放在当前节点到树根的链上。

发现有可能算重。

![](https://cdn.luogu.com.cn/upload/image_hosting/6i4jbl65.png)

例如一个 $Utop$ 下挂了多个 $U$，手模发现直接统计的答案为 $cnt^2$，而我们要 $\dbinom{cnt}{2}$。
$$
cnt^2-\dbinom{cnt}{2}=cnt^2-\frac{cnt^2-cnt}{2}=\frac{cnt^2+cnt}{2}=\sum^{cnt}_{i=1}{i}
$$
手动处理每一个 $Utop$ 的贡献多余部分即可（即在加入差分数组之后在 $ans$ 中减掉当前差分数组的值）。

考虑到，若多个树上路径 $U\to V$ 共用一个 $\operatorname{LCA}(U,V)$ 下的一对 $Utop$ 和 $Vtop$。

![](https://cdn.luogu.com.cn/upload/image_hosting/n2mwrnae.png)

此时，$Utop$ 的贡献为 $\dbinom{cnt}{2}$，$Vtop$ 的贡献亦为 $\dbinom{cnt}{2}$，和为 $cnt^2-cnt$。

但实际上，$U\to V$的路径重复对数应该是只有$\dbinom{cnt}{2}$。
$$
cnt^2-cnt-\dbinom{cnt}{2}=cnt^2-cnt-\frac{cnt^2-cnt}{2}=\frac{cnt^2-cnt}{2}=\sum^{cnt}_{i=1}{i-1}
$$
再次手动减去即可。

实现上开个 map 存一下 $Utop$ 和 $Vtop$ 都相同的就可以了（即在加入 map 之前在 $ans$ 中减掉这个 map 的值）。

```cpp
#include<map>
#include<fstream>
#include<iostream>
using namespace std;
int hd[200001],nt[400001],to[400001],cnt=0;
inline void add(int u,int v){
	++cnt,nt[cnt]=hd[u],to[cnt]=v,hd[u]=cnt;
}
int f[200001][18];
int dep[200001];
inline void pre(int x){
	for(int i=1;i<=17;++i){
		f[x][i]=f[f[x][i-1]][i-1];
	}
	for(int i=hd[x];i;i=nt[i])
		if(to[i]^f[x][0]){
			f[to[i]][0]=x;
			dep[to[i]]=dep[x]+1;
			pre(to[i]);
		}
}
int xtop,ytop;
inline int lca(int x,int y){
	if(dep[x]>dep[y]){
		for(int i=17;i>=0;--i){
			if(dep[f[x][i]]>dep[y])x=f[x][i];
		}
		xtop=x;
		x=f[x][0];
	}
	if(x==y)return x;
	for(int i=17;i>=0;--i){
		if(f[x][i]!=f[y][i])x=f[x][i],y=f[y][i];
	}
	xtop=x,ytop=y;
	return f[x][0];
}
int x[200001],y[200001];
int g[200001];
map<pair<int,int>,int>M;
inline void dfs(int x){
	g[x]+=g[f[x][0]];
	for(int i=hd[x];i;i=nt[i])
		if(to[i]^f[x][0]){
			dfs(to[i]);
		}
}
int main(){
	// fstream cin("exercise.in",ios::in),cout("exercise.out",ios::out);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int n,m;
	cin>>n>>m;
	for(int i=1;i<n;++i){
		int u,v;
		cin>>u>>v;
		add(u,v),add(v,u);
	}
	f[1][0]=1;
	pre(1);
	long long ans=0;
	for(int i=n;i<=m;++i){
		cin>>x[i]>>y[i];
		if(dep[y[i]]>dep[x[i]])swap(x[i],y[i]);
		xtop=ytop=-1;
		int l=lca(x[i],y[i]);
		if(l==y[i]){
			++g[xtop];
			ans-=g[xtop];
		}else{
			++g[xtop];
			ans-=g[xtop];
			++g[ytop];
			ans-=g[ytop];
			if(xtop>ytop)swap(xtop,ytop);
			ans-=M[make_pair(xtop,ytop)]++;
		}
	}
	dfs(1);
	for(int i=n;i<=m;++i){
		int l=lca(x[i],y[i]);
		ans+=g[x[i]]+g[y[i]]-g[l]-g[l];
	}
	cout<<ans<<'\n';
	return 0;
}
```
