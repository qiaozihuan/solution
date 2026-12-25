## 题意

设 $f(x,y)$ 为 $x,y$ 的最小瓶颈路，$q$ 次询问求 $\displaystyle \sum_{l\le x<y\le r} f(x,y)$。

## Solution

用 THUPC A 题没过的分块做法过了这道题。

最小瓶颈路可以套路地建出 Kruskal 重构树，现在问题转化成了 LCA 的点权和。

以 $B$ 分一块，设 $s_{i,j}$ 表示 $i$ 与第 $j$ 个块内的所有点的 $f$ 之和，即点对块的贡献，考虑如何 $O(n)$ 对于一个 $j$ 求出所有 $s_{i,j}$，这个比较简单，直接枚举 LCA，求出 $u$ 子树内的块内点数量 $sum_u$，贡献是子树加的形式，可以最后再差分，这样我们就 $O(\frac{n^2}{B})$ 预处理完了 $s$。

有了 $s$ 我们再求一些前缀和就能轻松解决：

1. 块与块的贡献。
2. 散点与块的贡献。
3. 块内贡献。

现在对于每个询问我们只剩下散点之间的贡献，这时候我们只有 $O(\sqrt n)$ 个点，考虑建出虚树然后按上面那样枚举 LCA 求贡献，询问复杂度就是 $O(q\sqrt n\log n)$。

这样其实能过了，你可以把 $\log$ 套到根号里面或者预处理块内点的排序再归并能去掉 $\log$，但是我比较懒。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned ll
const int N=1e5+5,M=2e5+5,B=200,H=255;
struct edge{int u,v;ll w;}E[M];
int lg[N],st[N][20],fa[N],n,m,dfn[N],dep[N],id[N],low[N],f[N],top,stk[N],t[N],dfncnt,sz[N],blk[N],fst[N],lst[N];
vector<int>g[N],e[N];
bool vis[N];
struct Node{int dfn,low,id;}fg[N];
ll val[N],lstans,sum[H][H],s[N][H],res[N];
bool cmp(edge A,edge B){return A.w<B.w;}
bool cmp2(int x,int y){return dfn[x]<dfn[y];}
int Min(int x,int y){return dep[x]<dep[y]?x:y;}
int Query(int l,int r){
	int o=lg[r-l+1];
	return Min(st[l][o],st[r-(1<<o)+1][o]);
}
int lca(int x,int y){
	if(x==y)return x;
	if(dfn[x]>dfn[y])swap(x,y);
	return fa[Query(dfn[x]+1,dfn[y])];
}
void init(int u,int fat,int deep){
	dep[u]=deep;
	fa[u]=fat;
	st[dfn[u]=++dfncnt][0]=u;
	id[dfn[u]]=u;
	for(auto v : e[u])
		init(v,u,deep+1);
}
int gf(int x){return f[x]==x?x:f[x]=gf(f[x]);}
void merge(int u,int v){f[gf(u)]=v;}
void dfs(int u){
	fg[fg[u].dfn=++dfncnt].id=u;
	fg[u].low=dfncnt;
	sz[u]=vis[u];
	for(auto v : g[u]){
		dfs(v);
		sz[u]+=sz[v];
		fg[u].low=fg[v].low;
	}
	if(val[u])
		for(auto v : g[u]){
			int x=sz[u]-sz[v];
			res[fg[v].dfn]+=x*val[u];
			res[fg[v].low+1]-=x*val[u];
		}
}
ll mis(int l,int r){
	int L=blk[l]+1,R=blk[r]-1;
	if(L>R)return 0;
	ll ans(0);
	for(int i=L;i<=R;++i)ans+=sum[i][R];
	for(int i=l;i<=lst[blk[l]];++i)ans+=s[i][R]-s[i][L-1];
	for(int i=fst[blk[r]];i<=r;++i)ans+=s[i][R]-s[i][L-1];
	return ans;
}
void build(){
	stk[top=1]=n+n-1;
	g[n+n-1].clear();
	for(int i=1,l;i<=m;++i)
	    if(t[i]!=n+n-1){
	    	l=lca(t[i],stk[top]);
		    if(l!=stk[top]){
		        while(dfn[l]<dfn[stk[top-1]]){
		        	g[stk[top-1]].push_back(stk[top]);
		        	--top;
				}
				if(dfn[l]>dfn[stk[top-1]])g[l].clear(),g[l].push_back(stk[top]),stk[top]=l;
				else g[l].push_back(stk[top--]);
		    }
		    g[t[i]].clear();
		    stk[++top]=t[i];
	    }
	for(int i=1;i<top;++i)g[stk[i]].push_back(stk[i+1]);
	return;
}
void Clear(){for(int i=1;i<=m;++i)vis[t[i]]=0;}
ll Find(int l,int r){
	ll ans=mis(l,r);
	m=0;
	if(blk[l]==blk[r])for(int i=l;i<=r;++i)t[++m]=i,vis[i]=1;
	else{
		for(int i=l;i<=lst[blk[l]];++i)t[++m]=i,vis[i]=1;
		for(int i=fst[blk[r]];i<=r;++i)t[++m]=i,vis[i]=1;
	}
	for(int i=1;i<=(m<<1);++i)res[i]=0;
	sort(t+1,t+1+m,cmp2);
	build();
	dfncnt=0,dfs(n+n-1);
	if(blk[l]==blk[r]){
		for(int i=1;i<=(m<<1);++i)res[i]+=res[i-1];
		ll tot(0);
		for(int i=1;i<=m;++i)tot+=res[fg[t[i]].dfn];
		ans+=tot>>1;
	}
	else{
		for(int i=1;i<=(m<<1);++i)res[i]+=res[i-1];
		ll tot(0);
		for(int i=1;i<=m;++i)
			tot+=res[fg[t[i]].dfn];
		ans+=tot>>1;
	}
	Clear();
	return ans;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;++i)
		scanf("%d%d%lld",&E[i].u,&E[i].v,&E[i].w);
	sort(E+1,E+1+m,cmp);
	for(int i=1;i<=n+n;++i)f[i]=i;
	for(int i=1,id=n;i<=m;++i){
		int u=gf(E[i].u),v=gf(E[i].v);
		if(gf(u)==gf(v))continue;
		merge(u,v);
		e[++id].push_back(u);
		e[id].push_back(v);
		g[id].push_back(u);
		g[id].push_back(v);
		val[id]=E[i].w;
		merge(u,id);
		merge(v,id);
	}
	for(int i=1;i<=n;++i){
		blk[i]=(i+B-1)/B;
		if(!fst[blk[i]])fst[blk[i]]=i;
		lst[blk[i]]=i;
	}
	init(n+n-1,0,1);
	lg[0]=-1;
	for(int i=1;i<=n+n-1;++i)lg[i]=lg[i>>1]+1;
	for(int j=1;j<20;++j)
		for(int i=1;i+(1<<j)-1<=n+n-1;++i)
			st[i][j]=Min(st[i][j-1],st[i+(1<<(j-1))][j-1]);
	for(int j=1;j<=blk[n];++j){
		for(int i=fst[j];i<=lst[j];++i)vis[i]=1;
		dfncnt=0,dfs(n+n-1);
		for(int i=1;i<=dfncnt;++i){
			res[i]+=res[i-1];
			s[fg[i].id][j]=res[i];
		}
		for(int i=1;i<=dfncnt+1;++i)res[i]=0,s[i][j]+=s[i][j-1];
		for(int i=fst[j];i<=lst[j];++i)vis[i]=0;
	}
	for(int l=1;l<=blk[n];++l)
		for(int r=l;r<=blk[n];++r){
			sum[l][r]=sum[l][r-1];
			for(int i=fst[r];i<=lst[r];++i)sum[l][r]=sum[l][r]+s[i][l]-s[i][l-1];
			if(l==r)sum[l][r]>>=1;
		}
	int Q;
	scanf("%d",&Q);
	while(Q--){
		ll l,r;
		scanf("%lld%lld",&l,&r);
		l^=lstans,r^=lstans;
		lstans=Find(l,r);
		printf("%lld\n",lstans);
	}
	return 0;
}
```

::::
