线性长剖做法，最大点120ms，断崖式最优解。

考虑差分，求出路径长度为 $[L,n]$ 的答案然后减去长度为 $[R+1,n]$ 的答案,这样我们只用求出路径长度大于等于一个值 $r$ 的贡献。

维护 $F_{u,i}$ 表示当前 $u$ 子树内且距离 $u$ 大于等于 $i$ 的点的个数，这个是长剖板子维护一个后缀和。

考虑在合并当前点 $u$ 和其短儿子 $v$ 时，计算一个端点在 $v$ 子树内，另一个端点在当前 $u$ 子树内的路径产生的贡献：

- 考虑暴力，枚举 $v$ 子树内的每个点 $k$,求出以 $k$ 为路径端点的满足条件的的数量 $F_{u,\max(0,r-(dep_k-dep_v)-1)}$，这是第一类贡献。
- 考虑点 $k$ 一定是向当前 $u$ 的子树内满足 $r-(dep_k-dep_v)-1 \le dep_p-dep_u $ 的点 $p$ 贡献，这是第二类贡献。
- 然后求出子树和即可获得对答案的贡献，这部分可以用树上差分实现（需要注意这只在 $u$ 的子树内生效，要在 $u$ 的父亲处减去）。
- 注意到产生的贡献好像只与 $dep$ 有关，考虑优化。

第一类贡献：
- 考虑枚举 $v$ 子树内的点的 $dep$，对于 $dep$ 相同的点加上的值都是相同的，于是考虑对每种 $dep$ 建一个类似并查集的二叉树（带虚点）。
- 建出树后操作等价于子树加，这个也可以用树上差分实现。考虑在合并时减去其兄弟处不该算的贡献，然后把兄弟当父亲就可以不建虚点了。

第二类贡献：

- 将这个当前 $u$ 子树内关于深度的后缀加反演成维护单点修，计算贡献时求前缀和。
- 类并查集合并的时候要减去这部分产生的额外贡献。


代码(放的可读性强一点的未卡常版本，一些细节见代码注释)：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e6+10;
int ql,qr,rt,n,dfn[N],dep[N],mxdep[N],son[N],fa[N];
int E[N<<1],l[N],r[N],cnt,cur,tot,e1[N],e2[N],*F,*G,*pre;
ll d[N],g[N];
#define v E[i]
void dfs_s1(int u){
	mxdep[u]=1;
	for(int i=l[u];i<=r[u];++i)
		if(v^fa[u])fa[v]=u,dfs_s1(v),
		mxdep[v]+1>mxdep[u]&&(mxdep[u]=mxdep[son[u]=v]+1);
}
void dfs_s2(int u){
	dfn[u]=++cnt;
	if(son[u]){
		e1[++tot]=dfn[u],
		dep[e2[tot]=cnt+1]=dep[fa[cnt+1]=dfn[u]]+1,
		dfs_s2(son[u]),mxdep[dfn[u]]=mxdep[dfn[u]+1]+1;
	}
	else mxdep[cnt]=1,void();
	for(int i=l[u];i<=r[u];++i)
		if(!dfn[v]){
			e1[++tot]=dfn[u],
			dep[e2[tot]=cnt+1]=dep[fa[cnt+1]=dfn[u]]+1;
			dfs_s2(v);
		}
}
void reset(int u){
	for(int i=0,s=0;i<mxdep[u];++i)s+=pre[u+i],g[G[u+i]]+=s;
	//下放pre的标记 
}
void dfs(int u){
	G[u]=u,F[u]=1,pre[u]=0;
	//F[u+i]表示当前u的子树内于u距离>=j的点的个数
	if(!son[u])return ;
	for(int i=l[u];i<=r[u];++i){
		dfs(v);
		if(i==l[u]){
			F[u]+=F[u+1];
			if(ql<mxdep[u])++pre[u+ql],d[fa[u]]-=F[u+ql];
			if(qr<mxdep[u])--pre[u+qr],d[fa[u]]+=F[u+qr];
			//继承长儿子 
			continue;
		}
		reset(v);
		for(int j=0,k,p,q;j<mxdep[v];++j){
			//j:枚举v子树内的不同dep 
			//p:u的当前子树内能与对应的j产生贡献的点数 
			//q:v子树内距离v等于j的点的数量 
			k=max(0,ql-j-1);p=k<mxdep[u]?F[u+k]:0,q=F[v+j]-(j+1<mxdep[v]?F[v+j+1]:0);
			g[G[v+j]]+=p,d[u]-=1ll*p*q;
			//向v子树内的点累计贡献
			//这里直接在d[u]处减去额外贡献而不是d[fa[u]]
			//是因为每条经过u且在u子树内的路径有2个端点
			//这里钦定当前u子树内的端点向u贡献，而不是v子树内的端点 
			if(k<mxdep[u])pre[u+k]+=q,d[fa[u]]-=1ll*q*F[u+k];
			//向当前u子树内的点累计贡献，在fa[u]处减去额外产生的贡献 
			k=max(0,qr-j-1);p=k<mxdep[u]?F[u+k]:0,q=F[v+j]-(j+1<mxdep[v]?F[v+j+1]:0);
			g[G[v+j]]-=p,d[u]+=1ll*p*q;
			if(k<mxdep[u])pre[u+k]-=q,d[fa[u]]+=1ll*q*F[u+k];
		}
		for(int j=0;j<mxdep[v];++j)F[u+j+1]+=F[v+j];F[u]+=F[v];
		//合并F,F是个后缀和，具有可加性 
		for(int j=0,s=pre[u];j<mxdep[v];++j)
			g[G[v+j]]-=(s+=pre[u+j+1]),G[v+j]=G[u+j+1];
		//合并G,减去其父亲处不该算的贡献,g[G[u+j+1]]现在肯定是0所以不用减
	}
}
signed main(){
	cin>>n>>ql>>qr;++qr;
	for(int i=2;i<=n;++i)cin>>e1[i],++r[i],++r[e1[i]];
	for(int i=1;i<=n;++i)l[i]=(r[i]+=r[i-1])+1;
	for(int i=2;i<=n;++i)E[--l[i]]=e1[i],E[--l[e1[i]]]=i;
	dfs_s1(1),dep[1]=0,dfs_s2(1);
	//用dfn置换点的编号，一个点若有长儿子则一定是点的编号+1 
	fill(r+1,r+1+n,0);F=e1,G=e2;pre=dep;
	for(int i=1;i<n;++i)++r[e1[i]];
	for(int i=1;i<=n;++i)l[i]=(r[i]+=r[i-1])+1;
	for(int i=n-1;i;--i)E[--l[e1[i]]]=e2[i];
	for(int i=1;i<=n;++i)son[i]=l[i]<=r[i]?E[l[i]]:0;
	dfs(1);reset(1);
	for(int i=1;i<=n;++i)G[i]!=i&&(g[i]+=g[G[i]]),d[i]+=g[i];
	//G是建出来的类并查集森林，考虑最终每一颗树的形态，其父亲的编号一定小于它，所以不用大常数的dfs下传 
	for(int u=n;u;--u)
		for(int i=l[u];i<=r[u];++i)
			d[u]+=d[v];
		//求子树和 
	for(int i=1;i<=n;++i)cout<<d[dfn[i]]<<'\n'; 
	return 0;
}
```
