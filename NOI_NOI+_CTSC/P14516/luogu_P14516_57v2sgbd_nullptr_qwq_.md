结论：每次操作的子序列合法当且仅当是下标奇偶交替的。

考虑怎么计算 $f(b)$。将 $b$ 的每个位置赋予 $0/1$ 表示其原下标的奇偶，然后考虑缩成若干 $01$ 极长连续段的形式，发现每个连续段在每次的子序列中至多贡献一个数，调整一下发现必然可以贡献一个数，因此每次是从每个连续段中选一个数 $+1$。进而，答案是所有连续段中，每个段 $\sum b_i$ 的最大值。

取出原序列 $a_i>0$ 的位置，将原序列的连续段缩到一起，假设有 $m$ 段。考虑**分治**，此时对 $[1,m]$ 的子区间 $[l,r]$ 分治的意义是，$b$ 最左侧涉及的段 $\in[l,mid]$，另一侧同理。$l=r$ 直接拆贡献即可。分治之后，对于两侧处理每个位置，只考虑到这里的 $\max$。最终贡献形如 $\max(a_l,b_r)$，对于两侧跑一个双指针即可。由于是对段之间的分割点分治，所以可以直接拆贡献，时间复杂度 $\mathcal O(n\log n)$。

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
const int mod=998244353,maxn=1000005;
int n,a[maxn],m,L[maxn],R[maxn];
ll pre[maxn];
ull ans;
void sol(int id){
	const int l=R[id-1]+1,r=L[id+1]-1;
	F(i,l,r)ans+=1ull*a[i]*(i-l+1)*(r-i+1);
}
ll sm[maxn],A[maxn],B[maxn],as[maxn],bs[maxn];
void Sol(int l,int r){
	if(l==r)return sol(l),void();
	int mid=(l+r)>>1;Sol(l,mid),Sol(mid+1,r);
	const int lef=R[l-1]+1,rig=L[r+1]-1;
	as[mid+1]=bs[mid]=0;
	dF(i,mid,l)as[i]=max(as[i+1],sm[i]);
	F(i,mid+1,r)bs[i]=max(bs[i-1],sm[i]);
	F(i,lef,R[mid]+1)A[i]=0;
	F(i,L[mid+1]-1,rig)B[i]=0;
	F(i,l,mid)F(j,L[i],R[i])chkmax(A[j],max(pre[R[i]]-pre[j-1],as[i+1]));
	F(i,mid+1,r)F(j,L[i],R[i])chkmax(B[j],max(pre[j]-pre[L[i]-1],bs[i-1]));
	dF(i,R[mid],lef)chkmax(A[i],A[i+1]);
	F(i,L[mid+1],rig)chkmax(B[i],B[i-1]);
	int p=L[mid+1];
	dF(i,R[mid],lef){
		for(;p<=rig&&B[p]<=A[i];++p);
		ans+=1ull*(p-L[mid+1])*A[i];
	}
	p=R[mid];
	F(i,L[mid+1],rig){
		for(;p>=lef&&A[p]<B[i];--p);
		ans+=1ull*(R[mid]-p)*B[i];
	}
}
void solve(){
	cin>>n;
	F(i,1,n)cin>>a[i],pre[i]=pre[i-1]+a[i];
	int lst=-1;
	F(i,1,n)if(a[i]>0){
		if((i&1)!=lst)++m,L[m]=R[m]=i,lst=i&1,sm[m]=a[i];
		else R[m]=i,sm[m]+=a[i];
	}
	L[m+1]=n+1;
	Sol(1,m),cout<<ans<<'\n';
}
bool ED;
signed main(){
	fre(),ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int wzq=1;
	F(____,1,wzq)solve();
	cerr<<"time used: "<<(double)clock()/CLOCKS_PER_SEC<<endl;
	cerr<<"memory used: "<<abs(&ST-&ED)/1024.0/1024.0<<" MB"<<endl;
}
// g++ nflspc.cpp -o a -std=c++14 -O2
```
