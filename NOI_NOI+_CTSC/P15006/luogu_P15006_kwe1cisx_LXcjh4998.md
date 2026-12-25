先把节日 $(u_i,t_i)$ 按照时间 $t_i$ 升序排序。

令 $dp_i$ 为前 $i$ 个节日，强制选第 $i$ 个最多能庆祝几个节日，则 $ans=\max\{dp_i\}$。

有朴素的转移方程 $dp_i=\max\limits_{1\le j<i,\operatorname{dis}(u_j,u_i)\le t_i-t_j}\{dp_j\}+1$。

显然，对于任意点 $v$，有 $\operatorname{dis}(u_j,v)+\operatorname{dis}(u_i,v)\ge \operatorname{dis}(u_j,u_i)$。

因此条件可以变成 $\exist v,\operatorname{dis}(u_j,v)+\operatorname{dis}(u_i,v)\le t_i-t_j$。

即 $\exist v,\operatorname{dis}(u_j,v)+t_j\le t_i-\operatorname{dis}(u_i,v)$。

所以，只要我们枚举的所有 $v$ 中存在一个点在链 $u_i\rightarrow u_j$ 上，即可保证转移的正确性。  
同时，这个东西也可以用平衡树轻松维护。

注意到，对于点 $u_i,u_j$ 在点分树上的祖先，一定存在一个点 $v$，使得 $v$ 在链 $u_i\rightarrow u_j$ 上。

（其实分治中心随便选这个结论也是成立的，只不过点分树的 $O(\log n)$ 树高可以保证枚举的复杂度）

所以建出点分树，每次枚举 $u_i$ 在点分树上的祖先进行转移，然后再用 $dp_i$ 去更新这些祖先即可。

时间复杂度 $O(n\log^2n)$，空间复杂度 $O(n\log n)$。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define forUp(i,a,b) for(int i=(a);i<=(b);++i)
#define forUP(i,a,b) for(int i=(a);i<(b);++i)
#define forDown(i,a,b) for(int i=(a);i>=(b);--i)
#define forG(u,v) for(int __i=head[u],v=to[__i];__i;__i=nxt[__i],v=to[__i])
#define forWG(u,v,c) for(int __i=head[u],v=to[__i],c=w[__i];__i;__i=nxt[__i],v=to[__i],c=w[__i])
#define pushb push_back
#define popb pop_back
#define pushf push_front
#define popf pop_front
#define popc __builtin_popcount
#define popc64 __builtin_popcountll
#define seteps(n) fixed<<setprecision(n)
bool __mst;using uint=unsigned int;using int64=long long;using uint64=unsigned long long;using int128=__int128;using uint128=unsigned __int128;using float64=double;using float80=long double;
constexpr int INF=0x3f3f3f3f,MINF=0xcfcfcfcf;constexpr int64 INF64=0x3f3f3f3f3f3f3f3f,MINF64=0xcfcfcfcfcfcfcfcf;constexpr float64 INFDB=1e50,eps=1e-6;
template<class _Tp>inline void chkMax(_Tp &x,const _Tp &y){if(x<y)x=y;}template<class _Tp>inline void chkMin(_Tp &x,const _Tp &y){if(x>y)x=y;}
inline int addMod(const int &x,const int &y,const int mod){int ans=x+y;return ans>=mod?ans-mod:ans;}inline int subMod(const int &x,const int &y,const int mod){int ans=x-y;return ans<0?ans+mod:ans;}
constexpr int N=2e5+10,M=1e7+10;int __test_num=1,__task_id,__tst;using namespace std;void __init();

int n,m;array<int,2> A[N];

vector<array<int,2>> G[N];
int dep[N],f[N][19];int64 len[N];
void dfs(int rt){
	dep[rt]=dep[f[rt][0]]+1;
	forUP(i,0,18)f[rt][i+1]=f[f[rt][i]][i];
	for(auto [son,l]:G[rt])if(son!=f[rt][0]){
		f[son][0]=rt,len[son]=len[rt]+l;
		dfs(son);
	}
}
int64 dis(int u,int v){
	int64 ans=len[u]+len[v];
	if(dep[u]<dep[v])swap(u,v);
	forDown(i,18,0)if(dep[f[u][i]]>=dep[v])u=f[u][i];
	if(u==v)return ans-=2*len[u];
	forDown(i,18,0)if(f[u][i]!=f[v][i])u=f[u][i],v=f[v][i];
	return ans-=2*len[f[u][0]];
}

int cnt,mxsz,CG,sz[N],fa[N];bool vised[N];
void calcsz(int rt,int fa){
	sz[rt]=1;++cnt;
	for(auto [son,l]:G[rt])if(son!=fa&&!vised[son]){
		calcsz(son,rt);
		sz[rt]+=sz[son];
	}
}
void findCG(int rt,int fa){
	int maxsize=0;
	for(auto [son,l]:G[rt])if(son!=fa&&!vised[son]){
		findCG(son,rt);
		chkMax(maxsize,sz[son]);
	}
	chkMax(maxsize,cnt-sz[rt]);
	if(maxsize<mxsz)CG=rt,mxsz=maxsize;
}
void solve(int rt,int pa){
	cnt=0;calcsz(rt,0);
	mxsz=cnt;findCG(rt,0);
	fa[CG]=pa;vised[CG]=true;
	int tCG=CG;for(auto [son,l]:G[tCG])if(!vised[son])solve(son,tCG);
}

int tot,root[N],lson[M],rson[M],rnd[M],DP[M],mx[M];int64 val[M];mt19937 rd(time(0));
int newNode(int64 value,int dp){
	int node=++tot;
	lson[node]=rson[node]=0;
	val[node]=value,DP[node]=mx[node]=dp;
	rnd[node]=rd();
	return node;
}
void pushup(int node){mx[node]=max({DP[node],mx[lson[node]],mx[rson[node]]});}
void split(int node,int64 value,int &treap1,int &treap2){
	if(!node){treap1=treap2=0;return;}
	if(val[node]<=value)treap1=node,split(rson[node],value,rson[treap1],treap2);
	else treap2=node,split(lson[node],value,treap1,lson[treap2]);
	pushup(node);
}
int merge(int treap1,int treap2){
	if(!treap1||!treap2)return treap1|treap2;
	if(rnd[treap1]<rnd[treap2]){
		rson[treap1]=merge(rson[treap1],treap2);
		pushup(treap1);
		return treap1;
	}
	else{
		lson[treap2]=merge(treap1,lson[treap2]);
		pushup(treap2);
		return treap2;
	}
}
void insert(int &root,int64 value,int dp){
	int treap1,treap2;split(root,value,treap1,treap2);
	root=merge(merge(treap1,newNode(value,dp)),treap2);
}
int query(int &root,int64 value){
	int treap1,treap2;split(root,value,treap1,treap2);
	int ans=mx[treap1];
	root=merge(treap1,treap2);
	return ans;
}

int dp[N];int64 tdis[N];

bool __med;void __solve(int __test_id){
	cin>>n;
	forUP(i,1,n){
		int u,v,l;cin>>u>>v>>l;
		G[u].pushb({v,l});G[v].pushb({u,l});
	}
	cin>>m;
	forUp(i,1,m)cin>>A[i][1]>>A[i][0];sort(A+1,A+m+1);
	dfs(1);solve(1,0);
	forUp(i,1,m){
		auto [t,u]=A[i];
		for(int v=u;v;v=fa[v])chkMax(dp[i],query(root[v],t-(tdis[v]=dis(u,v)))+1);
		for(int v=u;v;v=fa[v])insert(root[v],tdis[v]+t,dp[i]);
	}
	int ans=0;forUp(i,1,m)chkMax(ans,dp[i]);
	cout<<ans<<'\n';
}
signed main(){
	__init();
	forUp(i,1,__test_num)__solve(i);
	cerr<<1000.0*(clock()-__tst)/CLOCKS_PER_SEC<<"ms "<<((&__mst)-(&__med))/1024.0/1024.0<<"MB"<<'\n';
	return 0;
}
void __init(){
	__tst=clock();
	#ifndef use_file
	//#define use_file
	#endif
	#ifdef use_file
	const string __file_name="test";freopen((__file_name+".in").c_str(),"r",stdin);freopen((__file_name+".out").c_str(),"w",stdout);
	#endif
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	//scanf("%d",&__test_num);
	//cin>>__test_num;
}
```
::::
