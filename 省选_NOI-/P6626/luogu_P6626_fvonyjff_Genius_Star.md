### 思路：

考虑根据原树建立出**点分树**。

对于每个点 $u$，维护一个 $rt_{u,0/1,d}$ 表示在原树上以 $u$ 为根的子树内达到 $u$ 或 $fa_u$ 距离为 $d$ 的点的个数。

注意到，查询是单点查询，那么可以不用线段树（用了也可能会爆空间或超时）；对于每个点的 $rt_{u,0/1}$，开一个 `vector`，大小为 $siz_u+1$。

根据点分树的性质，总空间为 $O(N \log N)$。

建树时可以预处理出一个点到其 $k$ 级点分树祖先在原树上的距离，需要树剖求最近公共祖先，时间复杂度为 $O(N \log^2 N)$。

查询的话可以暴力跳点分树，容斥计算贡献，时间复杂度为 $O(Q \log N)$。

总时间复杂度为 $O(N \log^2 N + Q \log N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define Add(x,y) (x+y>=mod)?(x+y-mod):(x+y)
#define lowbit(x) x&(-x)
#define full(l,r,x) for(auto it=l;it!=r;it++) (*it)=x
#define Full(a) memset(a,0,sizeof(a))
#define open(s1,s2) freopen(s1,"r",stdin),freopen(s2,"w",stdout);
using namespace std;
typedef double db;
typedef long long ll;
mt19937 R(time(0));
const ll N=100100,M=17; 
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
int t,n,m,x,y;
vector<int> E[N];
inline void add(int u,int v){
	E[u].push_back(v);
	E[v].push_back(u);
}
namespace LCA{
	int siz[N],z[N],t[N],fa[N],d[N];
	inline void dfs1(int u,int f){
		siz[u]=1;
		for(auto v:E[u]){
			if(v==f)
			  continue;
			fa[v]=u;
			d[v]=d[u]+1;
			dfs1(v,u);
			siz[u]+=siz[v];
			if(siz[v]>siz[z[u]])
			  z[u]=v;
		}
	}
	inline void dfs2(int u,int k){
		t[u]=k;
		if(!z[u])
		  return ;
		dfs2(z[u],k);
		for(auto v:E[u]){
			if(v==fa[u]||v==z[u])
			  continue;
			dfs2(v,v);
		}
	}
	inline int Lca(int u,int v){
		while(t[u]!=t[v]){
			if(d[t[u]]<d[t[v]])
			  swap(u,v);
			u=fa[t[u]];
		}
		return d[u]<d[v]?u:v;
	}
	inline int dis(int u,int v){
		return d[u]+d[v]-2ll*d[Lca(u,v)];
	}
	inline void tidy(int n){
		for(int i=1;i<=n;i++)
		  siz[i]=z[i]=t[i]=d[i]=fa[i]=0;
	}
	inline void init(int n=0){
		tidy(n);
		dfs1(1,1);
		dfs2(1,1);
	}
};
namespace Tree{
	int Max,sum,root;
	int fa[N],siz[N],dep[N];
	int dis[N][M];
	bool del[N];
	vector<int> rt[N][2];
	inline void getroot(int u,int fa){
		int s=0;
		siz[u]=1;
		for(auto v:E[u]){
			if(v==fa||del[v])
			  continue;
			getroot(v,u);
			siz[u]+=siz[v];
			s=max(s,siz[v]);
		}
		s=max(s,sum-siz[u]);
		if(s<Max){
			Max=s;
			root=u;
		}
	}
	inline void Get(int u,int siz){
		root=0;
		sum=Max=siz;
		getroot(u,0);
		getroot(root,0);
	}
	inline void build(int u,int fa,int from,int d,bool f){
		rt[from][f][d]++;
		for(auto v:E[u]){
			if(v==fa||del[v])
			  continue;
			build(v,u,from,d+1,f);
		}
	}
	inline void solve(int u){
		rt[u][0].resize(siz[u]+2);
		del[u]=1;
		build(u,0,u,0,0);
		for(auto v:E[u]){
			if(del[v])
			  continue;
			Get(v,siz[v]);
			rt[root][1].resize(siz[root]+2);
			build(v,0,root,1,1);
			fa[root]=u;
			dep[root]=dep[u]+1;
			solve(root);
		}
	}
	inline void tidy(int n){
		Max=log(n)/log2(2);
		for(int i=1;i<=n;i++){
			rt[i][0].clear();
			rt[i][1].clear();
			fa[i]=siz[i]=dep[i]=del[i]=0;
			for(int j=0;j<M;j++)
			  dis[i][j]=0;
		}
		Max=sum=root=0;
	}
	inline void init(int n=0){
		LCA::init(n);
		tidy(n);
		Get(1,n);
		solve(root);
		for(int i=1;i<=n;i++)
		  for(int j=i;j;j=fa[j])
		    dis[i][dep[i]-dep[j]]=LCA::dis(i,j);
	}
	inline int query(int x,int k){
		int ans=0;
		if(rt[x][0].size()>k)
		  ans=rt[x][0][k];
		for(int i=x;fa[i];i=fa[i]){
			int d=dis[x][dep[x]-dep[fa[i]]];
			if(k<d)
			  continue;
			if(rt[fa[i]][0].size()>k-d)
			  ans+=rt[fa[i]][0][k-d];
			if(rt[i][1].size()>k-d)
			  ans-=rt[i][1][k-d];
		}
		return ans;
	}
};
void solve(){
	n=read(),m=read();
	for(int i=1;i<=n;i++)
	  E[i].clear();
	for(int u,v,i=1;i<n;i++){
		u=read(),v=read();
		add(u,v);
	}
	Tree::init(n);
	while(m--){
		x=read(),y=read();
		write(Tree::query(x,y));
		putchar('\n');
	}
}
int main(){
	t=read();
	while(t--)
	  solve();
	return 0;
}
```
