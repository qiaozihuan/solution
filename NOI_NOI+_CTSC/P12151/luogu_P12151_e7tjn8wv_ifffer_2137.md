### 题意

长度为 $n$ 的序列 $h_i,a_i,b_i$，点亮一个位置 $i$ 可以选取一个 $i<j\le i+k$ 并给 $h_i$ 加上 $a_i$，给 $h_j$ 减去 $b_i$，每个位置只能点亮一次。每次询问一个区间 $[l,r]$和一个阈值 $x$，判断点亮区间内若干个位置能否使 $\max_{i=l}^r h_i\le x$。

### 分析

考虑一个正常的线性 DP，$dp_i$ 表示到第 $i$ 位时最大值的最小值，发现转移到一个位置的时候我们需要知道前面 $k-1$ 个位置能否影响这一位置的 $h_i$。由于 $k\le5$，我们加一维状态，考虑状压一个位置的最后 $k$ 个位置是否**被点亮且没有选取 $j$**，转移是平凡的，边界是显然的。

然后考虑优化。原本的线性 DP 需要套到区间上，标准的 DDP 形式，用一个 $2^k\times2^k$ 的矩阵描述转移，上 sgt 维护区间矩阵乘法，注意查询的时候外层维护一个答案向量，这样只需要做 $O(\log n)$ 次向量乘矩阵，容易将复杂度做到 $O(n8^k+q4^k\log n)$，理论上依然无法通过。

~~但并不是真的无法通过。~~

这样写完其实已经有 70pts 了，我们发现 subtask3 能过而 subtask10 过不了，说明只需要压缩查询的常数就好了！首先区间最大值的最小值是单调递增的，所以每次修改完答案向量后就判断一下是否每一维都超出限制，如果是的话就不必继续查询了直接退出。然后向量乘矩阵的时候因为我们只关心 DP 值是否大于阈值，所以一维的值小于等于阈值时直接退出内层循环即可。复杂度不变，但成功通过了本题。

### 代码

```cpp
//From: ifffer_2137
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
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
constexpr int maxn=2e4+5;
constexpr int maxm=1e5+5;
constexpr int maxx=1e6+5;
constexpr int maxk=32;
constexpr int mod=998244353;
constexpr int base=2137;
constexpr int V=1e6;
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
int n,m,k,K,t;
int h[maxn],a[maxn],b[maxn];
int tmp[maxk],ans[maxk];
struct Matrix{
	int a[maxk][maxk];
	Matrix(){memset(a,0,sizeof(a));}
	Matrix operator * (const Matrix &b) const{
		Matrix z;
		for(int i=0;i<K;i++) for(int j=0;j<K;j++) z.a[i][j]=V+1; 
		for(int i=0;i<K;i++){
			for(int k=0;k<K;k++){
				for(int j=0;j<K;j++){
					Cmn(z.a[i][j],max(a[i][k],b.a[k][j]));
				}
			}
		}
		return z;
	}
}mat[maxn];
struct Segment_Tree{
#define ls (o<<1)
#define rs (o<<1|1)
	Matrix tr[maxn<<2];
	void build(int o,int l,int r){
		if(l==r) return tr[o]=mat[l],void();
		int mid=(l+r)>>1;
		build(ls,l,mid),build(rs,mid+1,r);
		tr[o]=tr[ls]*tr[rs];
	}
	void query(int o,int l,int r,int x,int y){
		if(t==-1) return;
		if(x<=l&&r<=y){
			for(int i=0;i<K;i++) tmp[i]=V+1;
			for(int j=0;j<K;j++){
				for(int k=0;k<K&&tmp[j]>t;k++){
					Cmn(tmp[j],max(ans[k],tr[o].a[k][j]));
				}
			}
			bool ok=0;
			for(int i=0;i<K;i++) if((ans[i]=tmp[i])<=t) ok=1;
			if(!ok) t=-1; 
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid) query(ls,l,mid,x,y);
		if(y>mid) query(rs,mid+1,r,x,y);
	}
#undef ls
#undef rs
}sgt;
void Init(){}
void Clear(){}
void Mymain(){
	Clear();
	n=read(),m=read(),k=read(),K=(1<<k);
	for(int i=1;i<=n;i++) h[i]=read();
	for(int i=1;i<=n;i++) a[i]=read();
	for(int i=1;i<=n;i++) b[i]=read();
	for(int i=1;i<=n;i++){
		for(int msk=0;msk<K;msk++){
			for(int mk=0;mk<K;mk++){
				mat[i].a[msk][mk]=h[i]+(mk&1)*a[i];
				for(int j=1;j<K;j++){
					if(i<=j&&((msk&(1<<(j-1)))||(mk&(1<<j)))){
						mat[i].a[msk][mk]=V+1;
						break;
					} 
					if(!(msk&(1<<(j-1)))&&(mk&(1<<j))){
						mat[i].a[msk][mk]=V+1;
						break;
					}
					if((msk&(1<<(j-1)))&&!(mk&(1<<j))) mat[i].a[msk][mk]-=b[i-j];
				}
				Cmn(mat[i].a[msk][mk],V+1);
			}
		}
	}
	sgt.build(1,1,n);
	for(int i=1;i<=m;i++){
		int l=read(),r=read(),x=read();
		t=x;
		ans[0]=0;
		for(int i=1;i<K;i++) ans[i]=V+1;
		sgt.query(1,1,n,l,r);
		if(t==-1){
			cout<<"No\n";
			continue;
		}
		int mn=V+1;
		for(int i=0;i<K;i++) Cmn(mn,ans[i]);
		cout<<(mn<=x?"Yes\n":"No\n");
	}
}
bool Mem2;
signed main(){
	#ifdef LOCAL
	assert(freopen("data.in","r",stdin));
	assert(freopen("test.out","w",stdout));
	#endif
	cin.tie(0),cout.tie(0);
	Init();read();int _=read();
	while(_--) Mymain();
	cerr<<"Time: "<<1000.0*clock()/CLOCKS_PER_SEC<<" ms\n";
	cerr<<"Memory: "<<(&Mem1-&Mem2)/1024.0/1024.0<<" MB\n";
	return 0;
}
```
