谁愿意卡谁卡去吧。

对 $a$ 进行分块，散块直接暴力加，整块每次修改会对某个位置造成 $1$ 的贡献，直接卷积即可。如果你使用的是 NTT，模数改为 $1004535809$。

上面显然得带根号老哥。

考虑优化：我们需要算 $\frac{n}{B}$ 次 $B\times n$ 的多项式乘法，不防把后面的 $B\times n$ 换成 $\frac{n}{B}$ 次 $B\times B$ 的乘法，这个常数会小些，而且这一步对后面的优化确实很有用。我们发现由于我们的 NTT 之后是点值形式，所以也是可以做加法的，于是只用做 $\frac{n}{B}$ 次长度为 $B$ 的 INTT。

但是我们还是得做 $O(\frac{n}{B}\times\frac{n}{B})$ 次长度为 $B$ 的 NTT，再考虑每次加 $1$ 的贡献这部分算 NTT 给省了。发现每次加 $1$ 的贡献可以进行差分的，不防先进行差分，再对这 $\frac{n}{B}\times\frac{n}{B}$ 个长度为 $B$ 做 NTT，再给它前缀和回来。好像复杂度不变，但是不难发现这么做只会有 $O(m)$ 个位置上有数，所以直接使用暴力算 NTT 是可以做到 $O(mB)$ 的。

这样子总复杂度应该是 $O(mB+\frac{n^2}{B})=O(n\sqrt m)$ 的，但是这个做法常数有点大。由于可恶的 lxl 极大地缩短了时限，导致我这种大常只能拿指令集草过。

::::info[未经卡常的版本]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define mod 1004535809
#define ull unsigned long long
constexpr int N=1e5+5;
constexpr int B=60;
static int omega[2][B<<2],rev[B<<2];
inline ull quick_pow(ull x,int y){
	ull res=1;
	while(y){
		if(y&1)res=res*x%mod;
		x=x*x%mod;y>>=1;
	}return res;
}inline int prework(const int&n){
	int lim=1,l=0;while(lim<=n)lim<<=1,++l;
	for(int i=0;i<lim;++i)rev[i]=(rev[i>>1]>>1)|((i&1)<<(l-1));
	omega[0][0]=omega[1][0]=1;
	ull om=quick_pow(3,(mod-1)/lim),iom=quick_pow(om,mod-2);
	for(int i=1;i<=lim;++i)
	omega[0][i]=omega[0][i-1]*om%mod,omega[1][i]=omega[1][i-1]*iom%mod;
	return lim;
}inline void NTT(int*F,int lim,bool typ){
	for(int i=0;i<lim;++i)if(i<rev[i])swap(F[i],F[rev[i]]);
	for(int mid=1,t=lim>>1;mid<lim;mid<<=1,t>>=1){
		for(int R=mid<<1,j=0;j<lim;j+=R){
			for(int k=0;k<mid;++k){
				int x=F[j+k],y=omega[typ][t*k]*((ull)F[j+k+mid])%mod;
				F[j+k]=(x+y>=mod)?(x+y-mod):(x+y),F[j+k+mid]=(x-y<0)?(x-y+mod):(x-y);
			}
		}
	}
	if(typ){ull inv=quick_pow(lim,mod-2);for(int i=0;i<lim;++i)F[i]=F[i]*inv%mod;}
}
const int lim=prework(B<<1);
int n,b[N+B];
int F[B<<2],G[B<<2],q,a[N],bl[N],L[N/B],R[N/B];
int ad[N+B],now[2*N/B+5][B<<2];
unsigned __int128 b2[N/B+2][B<<2];
vector<int>e[N/B+2];
inline void work(int l,int r,int k){for(int j=l;j<=r;++j,++k)b[k]+=a[j];}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=0;i<n;++i)bl[i]=i/B,cin>>a[i];
	for(int i=0;i<=bl[n-1];++i)L[i]=i*B,R[i]=min((i+1)*B-1,n-1);
	cin>>q;for(int i=0,l,r,k;i<q;++i){
		cin>>l>>r>>k;--l,--r,--k;
		if(bl[l]==bl[r])work(l,r,k);
		else{
			work(l,R[bl[l]],k),work(L[bl[r]],r,k-l+L[bl[r]]),k+=R[bl[l]]-l+1;
			e[bl[l]+1].emplace_back(k),e[bl[r]].emplace_back(k+(bl[r]-bl[l]-1)*B+n);
		}
	}
	for(int i=0;i<=bl[n-1];++i){
		memset(ad,0,sizeof(ad));
		for(auto it:e[i])(it<n)?(++ad[it]):(--ad[it-n]);
		memset(G,0,sizeof(int)*lim);
		__builtin_memcpy(G,a+L[i],sizeof(int)*(R[i]-L[i]+1));
		NTT(G,lim,0);
		for(int j=0;j<=bl[n-1];++j){
			const int nowj=bl[n-1]-i+j;
			__builtin_memset(F,0,sizeof(int)*lim);
			for(int k=L[j];k<=R[j];++k){
				if(!ad[k])continue;
				const int id=k-L[j];
				for(int u=0;u<ad[k];++u)
					for(int c=0,nom=0;c<lim;++c,nom+=id)
						(F[c]+=omega[0][nom&(lim-1)])>=mod?(F[c]-=mod):1;
				for(int u=0;u>ad[k];--u)
					for(int c=0,nom=0;c<lim;++c,nom+=id)
						(F[c]-=omega[0][nom&(lim-1)])<0?(F[c]+=mod):1;
			}
			for(int k=0;k<lim;++k)now[nowj][k]=(now[nowj][k]+F[k])%mod;
			for(int k=0;k<lim;++k)b2[j][k]+=now[nowj][k]*(unsigned long long)G[k];
		}
	}
	for(int j=0;j<=bl[n-1];++j){
		for(int i=0;i<lim;++i)ad[i]=b2[j][i]%mod;
		NTT(ad,lim,1);
		for(int k=0;k<(B<<1);++k)b[k+L[j]]+=ad[k];
	}
	for(int i=0;i<n;++i)cout<<b[i]<<'\n';
	return 0;
}
```
::::

::::info[能过的版本]

```cpp
#define __AVX__ 1
#define __AVX2__ 1
#define __SSE__ 1
#define __SSE2__ 1
#define __SSE2_MATH__ 1
#define __SSE3__ 1
#define __SSE4_1__ 1
#define __SSE4_2__ 1
#define __SSE_MATH__ 1
#define __SSSE3__ 1
#pragma GCC target("sse,sse2,sse3,ssse3,sse4.1,sse4.2,avx,avx2,popcnt,tune=native")
#include <immintrin.h>
#include <emmintrin.h>
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define inl inline __attribute((always_inline))
#define mod 1004535809
constexpr unsigned long long modmod=(((unsigned long long)(mod))<<32)|mod;
constexpr __m256i mod1=__m256i{modmod,modmod,modmod,modmod};
constexpr __m256i a0=__m256i{0,0,0,0};
inl __m256i sub(__m256i _num1,__m256i _num2){
	__m256i ret=_mm256_sub_epi32(_num1,_num2);
	__m256i cmp=_mm256_cmpgt_epi32(a0,ret),
	add=_mm256_and_si256(cmp,mod1);
	return _mm256_add_epi32(add,ret);
}
#define getchar_unlocked() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
char buf[1<<20],*p1=buf,*p2=buf;
inline int read(){
	int x=0;short f=1;char c=getchar_unlocked();while(c<'0'||c>'9'){if(c=='-')f*=-1;c=getchar_unlocked();}
	while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+(c^48),c=getchar_unlocked();return x*=f;
}
#define ull unsigned long long
constexpr int N=1.2e5+5;
constexpr int B=250;
static long long omega[2][B<<2];
static int rev[B<<2];
inline ull quick_pow(ull x,int y){
	ull res=1;
	while(y){
		if(y&1)res=res*x%mod;
		x=x*x%mod;y>>=1;
	}return res;
}inline int prework(const int&n){
	int lim=1,l=0;while(lim<=n)lim<<=1,++l;
	for(int i=0;i<lim;++i)rev[i]=(rev[i>>1]>>1)|((i&1)<<(l-1));
	omega[0][0]=omega[1][0]=1;
	ull om=quick_pow(3,(mod-1)/lim),iom=quick_pow(om,mod-2);
	for(int i=1;i<=lim;++i)
	omega[0][i]=omega[0][i-1]*om%mod,omega[1][i]=omega[1][i-1]*iom%mod;
	return lim;
}inline void NTT(int*F,int lim,bool typ){
	for(int i=0;i<lim;++i)if(i<rev[i])swap(F[i],F[rev[i]]);
	for(int mid=1,t=lim>>1;mid<lim;mid<<=1,t>>=1){
		for(int R=mid<<1,j=0;j<lim;j+=R){
			for(int k=0;k<mid;++k){
				int x=F[j+k],y=omega[typ][t*k]*((ull)F[j+k+mid])%mod;
				F[j+k]=(x+y>=mod)?(x+y-mod):(x+y),F[j+k+mid]=(x-y<0)?(x-y+mod):(x-y);
			}
		}
	}
	if(typ){ull inv=quick_pow(lim,mod-2);for(int i=0;i<lim;++i)F[i]=F[i]*inv%mod;}
}const int lim=prework(B<<1);
static __m256i ome[B<<2][B],_me[B<<2][B];
int n,b[N],F[B<<2],G[B<<2],q,a[N],bl[N],L[N/B],R[N/B],ad[N+B];
__m256i now[2*N/B+5][B],ma[8][N/8+2],b1[N/8],D[B];
__int128 b2[N/B+2][B<<2];
vector<int>e[N/B+2];
inline void work(int l,int r,int k){
	if(r-l+1<=32){for(;l<=r;++l,++k)b[k]+=a[l];return;}
	for(;l<=r&&((k&7)!=0);++l,++k)b[k]+=a[l];
	int kk=k>>3,ii=l&7,ll=l>>3,rr=(r>>3)-1;
	for(;ll<rr;++ll,++kk)b1[kk]+=ma[ii][ll];
	l=(ll<<3)+ii,k=kk<<3;
	for(;l<=r;++l,++k)b[k]+=a[l];
}
#define ape(x,y) ((((long long)(x))<<32)|y)
signed main(){
	for(int i=0;i<lim;++i)for(int j=0,nom=0;j<(lim>>3);++j,nom+=(i<<3))
	ome[i][j]=__m256i{
	ape(omega[0][(nom+i*0)&(lim-1)],omega[0][(nom+i*1)&(lim-1)]),
	ape(omega[0][(nom+i*2)&(lim-1)],omega[0][(nom+i*3)&(lim-1)]),
	ape(omega[0][(nom+i*4)&(lim-1)],omega[0][(nom+i*5)&(lim-1)]),
	ape(omega[0][(nom+i*6)&(lim-1)],omega[0][(nom+i*7)&(lim-1)])},
	_me[i][j]=mod1-ome[i][j];
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	n=read();for(int i=0;i<n;++i)bl[i]=i/B,a[i]=read();
	for(int i=0;i<8;++i)for(int j=i,x=0;j<n;j+=8,++x)
		ma[i][x]=__m256i{ape(a[j],a[j+1]),ape(a[j+2],a[j+3]),ape(a[j+4],a[j+5]),ape(a[j+6],a[j+7])};
	for(int i=0;i<=bl[n-1];++i)L[i]=i*B,R[i]=min((i+1)*B-1,n-1);
	q=read();for(int i=0,l,r,k;i<q;++i){
		l=read(),r=read(),k=read(),--l,--r,--k;
		(bl[l]==bl[r])?(work(l,r,k),1):(work(l,R[bl[l]],k),work(L[bl[r]],r,k-l+L[bl[r]]),k+=R[bl[l]]-l+1,
			e[bl[l]+1].emplace_back(k),e[bl[r]].emplace_back(k+(bl[r]-bl[l]-1)*B+n),1);
	}for(int i=0,x=0,*f;i<n;i+=8,++x)f=(int*)&b1[x],
		b[i  ]+=f[1],b[i+1]+=f[0],b[i+2]+=f[3],b[i+3]+=f[2],
		b[i+4]+=f[5],b[i+5]+=f[4],b[i+6]+=f[7],b[i+7]+=f[6];
	for(int i=0;i<=bl[n-1];++i){
		memset(ad,0,sizeof(ad));for(auto it:e[i])(it<n)?(++ad[it]):(--ad[it-n]);
		memset(G,0,sizeof(int)*lim);
		__builtin_memcpy(G,a+L[i],sizeof(int)*(R[i]-L[i]+1));NTT(G,lim,0);
		for(int j=0;j<=bl[n-1];++j){
			const int nowj=bl[n-1]-i+j;
			__builtin_memset(D,0,sizeof(int)*lim);
			for(int k=L[j];k<=R[j];++k){
				if(!ad[k])continue;const int id=k-L[j];
				for(int u=0;u<ad[k];++u)for(int c=0;c<(lim>>3);++c)D[c]=sub(D[c],ome[id][c]);
				for(int u=0;u>ad[k];--u)for(int c=0;c<(lim>>3);++c)D[c]=sub(D[c],_me[id][c]);
			}
			for(int c=0,k=0,*f;c<(lim>>3);++c,k+=8)now[nowj][c]=sub(now[nowj][c],D[c]),f=(int*)&now[nowj][c],
			b2[j][k  ]+=G[k  ]*(unsigned long long)f[1],b2[j][k+1]+=G[k+1]*(unsigned long long)f[0],
			b2[j][k+2]+=G[k+2]*(unsigned long long)f[3],b2[j][k+3]+=G[k+3]*(unsigned long long)f[2],
			b2[j][k+4]+=G[k+4]*(unsigned long long)f[5],b2[j][k+5]+=G[k+5]*(unsigned long long)f[4],
			b2[j][k+6]+=G[k+6]*(unsigned long long)f[7],b2[j][k+7]+=G[k+7]*(unsigned long long)f[6];
		}
	}
	for(int j=0;j<=bl[n-1];++j){
		for(int i=0;i<lim;++i)ad[i]=(b2[j][i]%mod+mod)%mod;
		NTT(ad,lim,1);
		for(int k=0;k<(B<<1);++k)b[k+L[j]]+=ad[k];
	}
	for(int i=0;i<n;++i)cout<<b[i]<<'\n';
	return 0;
}
```
::::
