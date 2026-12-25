考虑 bitset 为 $f_{i,j}$ 表示颜色 $i$ 是否被查询 $j$ 到达，这个是容易求的。

问题转化为给 $n$ 个 $m$ 位的 bitset，求每列 $1$ 的个数。经典问题，分治即可，具体来说 $sol(l,r)$ 上传 $\log(r-l+1)$ 个 $m$ 位的 bitset，第 $j$ 个 bitset 表示 $ans_i$ 的第 $j$ 位是否为 $1$，可以位运算模拟加法的进位。时间复杂度 $O(\frac{(n+m)q}{w})$。

空间问题，需要逐块处理。

``` cpp
#include<bits/stdc++.h>
#define bll __int128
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
const int mod=998244353,maxn=150005;
const int B=10000;
bitset<B>f[maxn];
vector<bitset<B>>dfs(int l,int r){
	if(l==r)return {f[l]};
	int mid=(l+r)>>1;
	vector<bitset<B>>L=dfs(l,mid),R=dfs(mid+1,r);
	if(SZ(L)<SZ(R))L.resize(SZ(R));
	if(SZ(R)<SZ(L))R.resize(SZ(L));
	vector<bitset<B>>res(SZ(L));
	bitset<B>s=0;
	F(i,0,SZ(L)-1)res[i]=s^L[i]^R[i],s=(L[i]&R[i])|((L[i]^R[i])&s);
	if(s.any())res.push_back(s);
	return res;
}
int qo[maxn],qx[maxn],qy[maxn];
int n,zsy,a[maxn],ans[maxn],q[maxn],qL=1,qR=0,deg[maxn];
vector<int>G[maxn],rG[maxn];
bitset<B>dp[maxn],pre[B];
bool vis[maxn];
int lst[maxn];
void solve(){
	cin>>n>>zsy;
	F(i,1,n)cin>>a[i];
	F(_,1,zsy){
		int u,v;cin>>u>>v;
		G[u].push_back(v),++deg[v];
		rG[v].push_back(u);
	}
	F(i,1,n)if(!deg[i])q[++qR]=i;
	while(qL<=qR){
		int u=q[qL++];
		for(int&v:G[u])if(!--deg[v])q[++qR]=v;
	}
	cin>>zsy;
	F(i,1,zsy){
		cin>>qo[i]>>qx[i];
		if(qo[i]&1)cin>>qy[i];
	}
	F(i,0,B-1){
		if(i>0)pre[i]=pre[i-1];
		pre[i].set(i);
	}
	for(int l=1,r;l<=zsy;l=r+1){
		r=min(l+B-1,zsy);
		F(i,1,n)f[i].reset(),dp[i].reset(),vis[i]=0;
		vector<int>vec;
		F(i,l,r){
			const int u=qx[i];
			if((qo[i]&1)&&!vis[u])vis[u]=1,vec.push_back(u);
			if(!(qo[i]&1))dp[u].set(i-l);
		}
		F(_,1,n){
			const int u=q[_];
			for(int&v:rG[u])dp[u]|=dp[v];
			if(!vis[u])f[a[u]]|=dp[u];
		}
		for(int&u:vec)lst[u]=-1;
		F(i,l,r){
			const int u=qx[i];
			if(!(qo[i]&1))continue;
			bitset<B>tmp=pre[i-l];
			if(lst[u]>=0)tmp^=pre[lst[u]];
			tmp&=dp[u],f[a[u]]|=tmp;
			lst[u]=i-l;
			a[u]=qy[i];
		}
		for(int&u:vec){
			bitset<B>tmp=pre[r-l];
			if(lst[u]>=0)tmp^=pre[lst[u]];
			tmp&=dp[u],f[a[u]]|=tmp;
		}
		vector<bitset<B>>F=dfs(1,n);
		F(i,0,SZ(F)-1)F(j,0,r-l)ans[j+l]+=F[i][j]<<i;
	}
	F(i,1,zsy)if(!(qo[i]&1))cout<<ans[i]<<'\n';
}
bool ED;
signed main(){
	fre(),ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int zsy=1;
	F(____,1,zsy)solve();
	cerr<<"time used: "<<(double)clock()/CLOCKS_PER_SEC<<endl;
	cerr<<"memory used: "<<abs(&ST-&ED)/1024.0/1024.0<<" MB"<<endl;
}
// g++ tmpcode.cpp -o a -std=c++14 -O2
```
