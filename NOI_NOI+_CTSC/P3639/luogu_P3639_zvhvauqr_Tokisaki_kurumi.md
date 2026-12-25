# [P3639](https://www.luogu.com.cn/problem/P3639)

思路：题目就是问在 $k$ 条新边中选几条加入图中，权值可以自己定，点有点权，边有边权，跑一遍最小生成树后新加入的边的子树中权值总和的最大值。发现 $k$ 很小，于是考虑 $2^k$ 枚举加入哪条边，每次加边后跑最小生成树计算贡献，时间复杂度 $\mathcal{O}(2^km\log m)$，无法通过。考虑我们哪些边是有用的，我们每加入一条新边会替换掉原本的一条边，于是我们发现最多 $k$ 条原本的边在加边后会变化，而其他的边都不变。于是我们考虑把图拆成 $k+1$ 个联通块，把每个联通块缩起来，剩下的就是常规操作，新加入边的权值一定是他所处环内的最大值，于是对那 $k$ 条关键边在 $lca$ 处计算一下贡献即可，注意加入的新边不能有环，总时间复杂度 $\mathcal{O}(2^kk^2)$。

### code

```cpp
int n,m,k;
int F[N],G[N];
struct node{
	int u,v,w;
	bool operator < (const node &x) const{
		return w<x.w;
	}
}e[N],a[N],new_b[N];
int p[N];
ll sum[N];
int b[N];
int tot;
int maxx[N];
int find(int x,int opt=1){
	if(opt)return F[x]==x?x:F[x]=find(F[x]);
	else return G[x]==x?x:G[x]=find(G[x],0);
}
inline void merge(int x,int y,int opt=1){
	x=find(x,opt),y=find(y,opt);
	if(x==y) return;
	if(opt) F[x]=y;
	else G[x]=y;
}
inline void Kruskal(){
	for(int i=1;i<=n;++i) F[i]=G[i]=i;
	for(int i=1;i<=k;++i){
		int x=find(a[i].u),y=find(a[i].v);
		if(x==y) continue;
		merge(x,y);
	}
	sort(e+1,e+m+1);
	for(int i=1;i<=m;++i){
		int x=find(e[i].u),y=find(e[i].v);
		if(x==y) continue;
		merge(x,y);
		x=find(e[i].u,0),y=find(e[i].v,0);
		if(x==y) continue;
		merge(x,y,0);
	}
}
int fa[N];
int dep[N];
ll sz[N];
inline void Build(){
	for(int i=1;i<=n;++i){
		if(find(i,0)==i){
			b[i]=++tot;
		}
	}
	for(int i=1;i<=n;++i){
		b[i]=b[find(i,0)];
		sum[b[i]]+=p[i];
	}
}
int cnt;
inline void kruskal1(){
	for(int i=1;i<=m;++i){
		int x=find(e[i].u,0),y=find(e[i].v,0);
		if(x==y)continue;
		new_b[++cnt]={b[e[i].u],b[e[i].v],e[i].w};
		merge(x,y,0);
	}
}
vector<int> son[N];
bool flag=0;
inline void kruskal2(int S){
	for(int i=1;i<=tot;++i) F[i]=i,son[i].clear();
	for(int i=1;i<=tot;++i) dep[i]=sz[i]=fa[i]=0;
	for(int i=1;i<=tot;++i) maxx[i]=inf;
	for(int i=0;i<k;++i){
		if((S>>i)&1){
			int x=find(b[a[i+1].u]),y=find(b[a[i+1].v]);
			if(x==y){
				flag=1;
				break;
			}
			merge(b[a[i+1].u],b[a[i+1].v]);
			son[b[a[i+1].u]].pb(b[a[i+1].v]);
			son[b[a[i+1].v]].pb(b[a[i+1].u]);
		}
	}
	if(flag) return;
	for(int i=1;i<=cnt;++i){
		int x=find(new_b[i].u),y=find(new_b[i].v);
		if(x==y) continue;
		merge(x,y);
		son[new_b[i].u].pb(new_b[i].v);
		son[new_b[i].v].pb(new_b[i].u);
	}
}
void dfs(int x,int f){
	fa[x]=f;
	dep[x]=dep[f]+1;
	sz[x]=sum[x];
	for(auto to:son[x]){
		if(to==f) continue;
		dfs(to,x);
		sz[x]+=sz[to];
	}
}

inline void update(int x,int y,int w){
	if(dep[x]<dep[y]) swap(x,y);
	while(dep[x]>dep[y]) maxx[x]=min(maxx[x],w),x=fa[x];
	while(x!=y){
		maxx[x]=min(maxx[x],w);
		maxx[y]=min(maxx[y],w);
		x=fa[x],y=fa[y];
	}
}
inline void solve(){
	read(n,m,k);
	for(int i=1;i<=m;++i){
		read(e[i].u,e[i].v,e[i].w);
	}
	for(int i=1;i<=k;++i){
		read(a[i].u,a[i].v);
	}
	for(int i=1;i<=n;++i){
		read(p[i]);
	}
	ll ans=0;
	Kruskal(),Build(),kruskal1();
	for(int S=0;S<(1<<k);++S){
		flag=0;
		kruskal2(S);
		if(flag) continue;
		dfs(b[1],0);
		for(int i=1;i<=cnt;++i){
			update(new_b[i].u,new_b[i].v,new_b[i].w);
		}
		ll res=0;
		for(int i=0;i<k;++i){
			if((S>>i)&1){
				int x=b[a[i+1].u],y=b[a[i+1].v];
				if(dep[x]<dep[y]) swap(x,y);	
				//cout<<maxx[x]<<' '<<sz[x]<<' '<<x<<endl;
				res+=1ll*maxx[x]*sz[x];
			}
		}
		//cout<<res<<endl;
		ans=max(ans,res);
	}
	write(ans);
}

```
