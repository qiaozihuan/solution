嗯正解怎么是换根，一开始以为是点分就直接写了点分啊，凭空多 log 了。

## 题意

两棵树 $T_1,T_2$，计数在 $T_1$ 内联通，在 $T_2$ 内成链的编号集合。

## 分析

考虑的大概是在 $T_2$ 上枚举链，然后你都要枚举所有链了，那点分岂不是很自然。

考虑刻画一个点集在树上的联通性，经典 trick 维护点数减边数，然后把这个值为 $1$ 的编号集合数一数就好了。注意到数 $1$ 等价与数 $\min$，所以 sgt 应当容易维护，感觉就很有前途。

具体地，首先把当前分治的部分拍到 dfn 序上，每个点求出到根链点集的点数减边数。这个东西往下搜的同时维护每个点是否在栈内，每次暴力扫邻域是容易做的。考虑求答案，先把其它子树的信息插入 sgt，然后每次到一个点的时候依然是暴力扫邻域。首先到根链点集的贡献可以最后加上，而考虑邻域内子树外的结点，这个结点进行子树减即可，回溯时记得撤销。

因为点分时每个点只会被扫严格 $O(\log n)$ 次而非均摊，所以暴力扫邻域的复杂度有所保证，最后就是点分套 sgt 的 $O(n\log^2 n)$。

描述过于抽象，建议阅读代码。

## 代码

```cpp
//From: ifffer_2137
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
using pii=pair<int,int>;
#define mkpr make_pair
#define x first
#define y second
#define popcnt __builtin_popcountll
inline int read(){
	char ch=getchar();int x=0,w=1;
	while(ch<'0'||ch>'9'){if(ch=='-')w=0;ch=getchar();}
	while(ch>='0'&&ch<='9')x=x*10+(ch^48),ch=getchar();
	return w?x:-x;
}
template<class T1,class T2>inline bool Cmn(T1 &x,T2 y){return y<x?(x=y,1):0;}
template<class T1,class T2>inline bool Cmx(T1 &x,T2 y){return x<y?(x=y,1):0;}
mt19937 rnd(time(NULL));
constexpr int inf=0x3f3f3f3f;
constexpr int maxn=2e5+5;
constexpr int maxm=5e3+5;
constexpr int mod=998244353;
constexpr int base=2137;
constexpr int V=1e9;
constexpr int H=18;
constexpr int W=64;
constexpr int Z=26;
constexpr double eps=1e-9;
inline int Redu(int x){return x-(x>=mod)*mod;}
inline void Add(int &x,int y){x=x+y-(x+y>=mod)*mod;}
inline void _Add(int &x,ll y){x=(x+y)%mod;}
inline void Del(int &x,int y){x=x-y+(x<y)*mod;}
inline void _Del(int &x,ll y){x=(x-y)%mod;x+=(x<0)*mod;}
inline int Mul(int x,int y){return 1ll*x*y%mod;}
inline int Pow(int a,int x){int s=1;for(;x;x>>=1,a=1ll*a*a%mod)if(x&1)s=1ll*s*a%mod;return s;}
bool Mem1;
int n;
ll ans;
vector<int> T1[maxn],T2[maxn];
int vis[maxn],siz[maxn],mx[maxn];
int cg,tot;
void getcg(int u,int f){
	siz[u]=1,mx[u]=0;
	for(int v:T2[u]){
		if(v==f||vis[v]) continue;
		getcg(v,u);
		siz[u]+=siz[v];
		Cmx(mx[u],siz[v]);
	}
	Cmx(mx[u],tot-siz[u]);
	if(!cg||mx[u]<mx[cg]) cg=u;
}
struct Data{
	int mn,cnt;
	Data(){}
	Data(int Mn,int Cnt){mn=Mn,cnt=Cnt;}
	Data operator + (const Data &b) const{
		Data z;
		z.mn=min(mn,b.mn);
		z.cnt=(z.mn==mn)*cnt+(z.mn==b.mn)*b.cnt;
		return z;
	}
};
struct Segment_Tree{
#define ls (o<<1)
#define rs (o<<1|1)
	Data tr[maxn<<2];
	int tag[maxn<<2];
	void pushup(int o){tr[o]=tr[ls]+tr[rs];}
	void pushtag(int o,int k){tag[o]+=k,tr[o].mn+=k;}
	void pushdown(int o){if(tag[o])pushtag(ls,tag[o]),pushtag(rs,tag[o]),tag[o]=0;}
	void build(int o,int l,int r){
		tag[o]=0;
		if(l==r) return tr[o]=Data(inf,1),void();
		int mid=(l+r)>>1;
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(o);
	}
	void assign(int o,int l,int r,int x,int k){
		if(l==r) return tr[o]=Data(k,1),void();
		int mid=(l+r)>>1; pushdown(o);
		if(x<=mid) assign(ls,l,mid,x,k);
		else assign(rs,mid+1,r,x,k);
		pushup(o);
	}
	void add(int o,int l,int r,int x,int y,int k){
		if(x<=l&&r<=y) return pushtag(o,k),void();
		int mid=(l+r)>>1; pushdown(o);
		if(x<=mid) add(ls,l,mid,x,y,k);
		if(y>mid) add(rs,mid+1,r,x,y,k);
		pushup(o);
	}
#undef ls
#undef rs
}sgt;
int dfn[maxn],nfd[maxn],id[maxn],dfc;
void dfs(int u,int f){
	id[dfn[u]=++dfc]=u;
	for(int v:T2[u]){
		if(v==f||vis[v]) continue;
		dfs(v,u);
	}
	nfd[u]=dfc;
}
int mk[maxn];
void add(int u,int f,int k){
	k++;
	for(int v:T1[u]) if(mk[v]) k--;
	sgt.assign(1,1,dfc,dfn[u],k);
	mk[u]=1;
	for(int v:T2[u]){
		if(v==f||vis[v]) continue;
		add(v,u,k);
	}
	mk[u]=0;
}
void get(int u,int f,int k){
	k++;
	for(int v:T1[u]){
		if(dfn[v]) sgt.add(1,1,dfc,dfn[v],nfd[v],-1);
		if(mk[v]) k--;
	}
	Data res=sgt.tr[1];
	if(res.mn+k==1) ans+=res.cnt;
	mk[u]=1;
	for(int v:T2[u]){
		if(v==f||vis[v]) continue;
		get(v,u,k);
	}
	mk[u]=0;
	for(int v:T1[u]) if(dfn[v]) sgt.add(1,1,dfc,dfn[v],nfd[v],1);
}
void dc(int u,int m){
	cg=0,tot=m;
	getcg(u,0);
	vis[u=cg]=1,dfc=0;
	dfs(u,0);
	sgt.build(1,1,dfc);
	sgt.assign(1,1,dfc,dfn[u],1);
	ans++;
	for(int v:T2[u]){
		if(vis[v]) continue;
		get(v,u,0);
		mk[u]=1,add(v,u,1),mk[u]=0;
	}
	for(int i=1;i<=dfc;i++) dfn[id[i]]=nfd[id[i]]=0,id[i]=0;
	for(int v:T2[u]) if(!vis[v]) dc(v,m-mx[v]);
}
void Init(){}
void Clear(){
	for(int i=1;i<=n;i++) T1[i].clear(),T2[i].clear();
	for(int i=1;i<=n;i++) vis[i]=0;
	ans=0;
}
void Mymain(){
	Clear();
	n=read();
	for(int i=1;i<n;i++){
		int u=read(),v=read();
		T1[u].push_back(v),T1[v].push_back(u);
	}
	for(int i=1;i<n;i++){
		int u=read(),v=read();
		T2[u].push_back(v),T2[v].push_back(u);
	}
	dc(1,n);
	cout<<ans<<'\n';
}
bool Mem2;
signed main(){
	#ifdef LOCAL
	assert(freopen("data.in","r",stdin));
	assert(freopen("test.out","w",stdout));
	#endif
	cin.tie(0),cout.tie(0);
	Init();int _=read();
	while(_--) Mymain();
	cerr<<"Time: "<<1000.0*clock()/CLOCKS_PER_SEC<<" ms\n";
	cerr<<"Memory: "<<(&Mem1-&Mem2)/1024.0/1024.0<<" MB\n";
	return 0;
}
```
