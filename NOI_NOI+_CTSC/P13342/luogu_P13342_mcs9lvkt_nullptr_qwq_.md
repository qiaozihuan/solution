考虑对于所有边按照 $w$ 排序，每次合并两端不连通的边即可得到 $\mathcal O(nq)$ 做法。显然，只有原图 MST 上的边是有效的。使用 kruskal 重构树 $T$ 来刻画，如果一个点对应的边的两个儿子都有黑点，那么这条边就不会被选取。发现这类点的数量其实是固定的，即为 $|S|-1$。由于所有点都在叶子上，进而可知这些点就是按照 $\text{dfn}$ 排序后相邻所有点的 $\text{lca}$。对 $[l,r]$ 进行类似于 PKUWC2025 D1T2 的**回滚莫队**，即使用仅删除的手法来保证前驱后继都可以 $\mathcal O(1)$ 回答，时间复杂度 $\mathcal O(n\sqrt q)$。

``` cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define uint unsigned
#define pb push_back
#define mkp make_pair
#define fi first
#define se second
#define inf 1000000000
#define infll 1000000000000000000ll
#define pii pair<int,int>
#define rep(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define per(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define dF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define eb emplace_back
#define SZ(x) ((int)x.size())
#define all(x) x.begin(),x.end()
using namespace std;
bool ST;
void fre(){
	// freopen(".in","r",stdin),freopen(".out","w",stdout);
}
inline int lowbit(int x){ return x&(-x); }
template<typename T>inline void chkmax(T &x,const T &y){ x=std::max(x,y); }
template<typename T>inline void chkmin(T &x,const T &y){ x=std::min(x,y); }
const int mod=998244353,maxn=200005;
int n,Rainfall,zsy,B;
ll ans[maxn],a[maxn];
vector<int>g[maxn];
vector<array<int,3>>qu[maxn];
int dsu[maxn],fa[maxn];
inline int find(int x){ return dsu[x]==x?x:dsu[x]=find(dsu[x]); }
int dfn[maxn],tim,rev[maxn],dep[maxn];
inline void dfs(int u){
	rev[dfn[u]=++tim]=u,dep[u]=dep[fa[u]]+1;
	for(int v:g[u])dfs(v);
}
int st[maxn][20];
inline int cmp(int x,int y){ return dep[x]>dep[y]?y:x; }
inline int lca(int u,int v){
	if(u==v)return u;
	if((u=dfn[u])>(v=dfn[v]))swap(u,v);
	int t=__lg(v-u++);
	return cmp(st[u][t],st[v-(1<<t)+1][t]);
}
int lst[maxn],nxt[maxn],all_lst[maxn],all_nxt[maxn];
void solve(){
	cin>>n>>Rainfall>>zsy,B=400;
	vector<array<int,3>>E;
	F(_,1,Rainfall){
		int u,v,w;cin>>u>>v>>w,++u,++v,E.push_back({w,u,v});
	}
	F(i,1,zsy){ int l,r; cin>>l>>r,++l,++r,qu[(l-1)/B+1].push_back({r,l,i}); }
	sort(all(E));
	int cnt=n;
	F(i,1,n<<1)dsu[i]=i;
	ll sum=0;
	for(auto&[w,u,v]:E){
		u=find(u),v=find(v);
		if(u==v)continue;
		dsu[u]=dsu[v]=++cnt,fa[u]=fa[v]=cnt,g[cnt]={u,v},a[cnt]=w,sum+=w;
	}
	dfs(cnt);
	F(i,1,tim)st[i][0]=fa[rev[i]];
	F(j,1,__lg(tim))F(i,1,tim-(1<<j)+1)st[i][j]=cmp(st[i][j-1],st[i+(1<<(j-1))][j-1]);
	vector<pii>V;
	F(i,1,n)V.push_back(mkp(dfn[i],i));
	sort(all(V));
	F(i,0,SZ(V)-1){
		if(i>0)all_lst[V[i].se]=V[i-1].se;
		if(i<SZ(V)-1)all_nxt[V[i].se]=V[i+1].se;
	}
	F(_,1,(n-1)/B+1)if(!qu[_].empty()){
		sort(all(qu[_])),reverse(all(qu[_]));
		F(i,1,n)lst[i]=all_lst[i],nxt[i]=all_nxt[i];
		ll res=sum;
		int L=n,R=n;
		for(auto&[r,l,id]:qu[_])chkmin(L,l);
		auto del=[&](int u){
			const int x=lst[u],y=nxt[u];
			if(x&&y)nxt[x]=y,lst[y]=x,res+=a[lca(x,y)]-a[lca(u,x)]-a[lca(u,y)];
			else if(x)nxt[x]=0,res-=a[lca(u,x)];
			else if(y)lst[y]=0,res-=a[lca(u,y)];
		};
		auto undo=[&](int u){
			const int x=lst[u],y=nxt[u];
			if(x&&y)nxt[x]=lst[y]=u,res-=a[lca(x,y)]-a[lca(u,x)]-a[lca(u,y)];
			else if(x)nxt[x]=u,res+=a[lca(u,x)];
			else if(y)lst[y]=u,res+=a[lca(u,y)];
		};
		F(i,1,L-1)del(i);
		for(auto&[r,l,id]:qu[_]){
			for(;R>r;--R)del(R);
			F(i,L,l-1)del(i);
			ans[id]=sum-res;
			dF(i,l-1,L)undo(i);
		}
	}
	F(i,1,zsy)cout<<ans[i]<<'\n';
}
bool ED;
signed main(){
	fre(),ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int zsy=1;
	F(____,1,zsy)solve();
	cerr<<"time used: "<<(double)clock()/CLOCKS_PER_SEC<<endl;
	cerr<<"memory used: "<<abs(&ST-&ED)/1024.0/1024.0<<" MB"<<endl;
}
// g++ qoj13168.cpp -o a -std=c++14 -O2
```
