## 题目描述

已知数论函数 $g$，且 $f_0=1$，对于数论函数 $f$ 有 $f_i=\sum_{j=1}^{i} f_{i-j}g_j$，求 $f$。

## 解题思路

显然这题要取模，所以相比于叫分治 FFT 其实不如叫分治 NTT。

对于一般的“静态卷积”，即类似于 $f_i=\sum_{j=1}^{i} g1_{i-j}g2_j$ 这种别人卷自己的形式直接套用 NTT 即可，但是对于题目要求的“动态卷积”这种自己卷自己的就有点麻烦了，因为对于求第 $f_i$ 咱得首先知道 $0...i-1$ 的 $f$ 值，于是就有了解决这类问题的分治算法。

对于这种前面贡献后面的，把他看成 dp 的话就类似于一类用 CDQ 优化的经典问题，但是不同的是转移时对后面 dp 值产生贡献的每一项前的系数是不一样的（这系数就是 $g$）。CDQ 分治时设当前区间 $[l,r]$，中点为 $mid$，那么 $[l,mid]$ 的 $f$ 是已知的，将 $[l,mid]$ 的 $f$ 与 $[1,r-l]$ 的 $g$ 相卷就可以求出其对 $[mid,r]$ 的贡献。

$998244353$ 与 $1004535809$ 的原根都是 $3$，所以咱就不用多打个找原根了。

## Code

显然看代码更有效果。

```
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define uint unsigned int
#define i128 __int128
#define ld long double
#define fir first
#define sec second
#define pii pair<int,int>
#define pll pair<ll,ll>
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define lowbit(x) (x&-x)
using namespace std;
namespace FastIO{
	const int Size=1<<21;
	char ibuf[Size],obuf[Size],*p1=ibuf,*p2=ibuf,*p3=obuf;
	#define getchar() (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,Size,stdin),p1==p2)?EOF:*p1++)
	#define putchar(x) (p3-obuf<Size?(*p3++=(x)):(fwrite(obuf,1,p3-obuf,stdout),p3=obuf,*p3++=(x)))
	inline void flush(){if(p3>obuf) fwrite(obuf,1,p3-obuf,stdout),p3=obuf;}
	template<class T>
	T read(T&x){
		x=0;bool f=false;char ch=getchar();
		while(!isdigit(ch)) f|=!(ch^'-'),ch=getchar();
		while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch&0xF),ch=getchar();
		x=(f?-x:x);return x;
	}template<class T>
	int reads(T*s){
		char ch=getchar();int len=0;
		while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();
		while(ch!=' '&&ch!='\n'&&ch!=EOF&&ch!='\r') s[len++]=ch,ch=getchar();
		s[len]='\0';return len;
	}template<class T>
	T readd(T&x){
		x=0;bool f=false;char ch=getchar();
		while(!isdigit(ch)) f|=!(ch^'-'),ch=getchar();
		while(isdigit(ch)) x=x*10+(ch&0xF),ch=getchar();
		if(ch=='.'){ch=getchar();T d=1;while(isdigit(ch)) d*=0.1,x+=d*(ch&0xF),ch=getchar();}
		x=(f?-x:x);return x;
	}template<class T>
	void write(T x,char ch=' '){
		if(x<0) putchar('-'),x=-x;
		char tmp[41];int cnt=0;
		while(x>9) tmp[cnt++]=x%10+'0',x/=10;tmp[cnt++]=x+'0';
		while(cnt) putchar(tmp[--cnt]);putchar(ch);
	}template<class T>
	void writes(T x,int l=0,int r=-1){
		if(~r){for(int i=l;i<=r;i++) putchar(x[i]);}
		else{for(int i=l;x[i];i++) putchar(x[i]);}
	}template<class T>
	void writed(T x,int p=6,char ch=' '){
		if(x<0) putchar('-'),x=-x;
		T d=0.5;for(int i=0;i<p;i++) d*=0.1;x+=d;
		i128 g=(i128)(x);p?write(g,'.'):write(g,ch);
		if(p){T f=x-g;for(int i=0,d;i<p;i++) f*=10,d=(int)(f),putchar(d+'0'),f-=d;putchar(ch);}
	}
}
using namespace FastIO;
const int N=3e6+10,G=3,invG=332748118,MOD=998244353;
const ll INF=0x3f3f3f3f3f3f3f3f;
const double PI=acos(-1);
int rev[N],a[N],b[N],lim,len,n,m,T;
ll ab[N],A[N],B[N],f[N],g[N];
inline void pls(ll&a,ll b){a+=b;if(a>=MOD) a-=MOD;}
inline void sub(ll&a,ll b){a-=b;if(a<0) a+=MOD;}
ll qpow(ll a,ll b){ll res=1;while(b){if(b&1) res=res*a%MOD;a=a*a%MOD,b>>=1;}return res;}
void init(int n){
	lim=1,len=0;
	while(lim<n) lim<<=1,len++;
	for(int i=0;i<=lim;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(len-1));	
}
void NTT(ll*a,int n,int f){
	for(int i=0;i<n;i++){
		if(i<rev[i]) swap(a[i],a[rev[i]]);
	}
	for(int i=1;i<n;i<<=1){
		ll T=qpow(f==1?G:invG,(MOD-1)/(i<<1));
		for(int j=0;j<n;j+=(i<<1)){
			ll t=1;
			for(int k=0;k<i;k++,t=t*T%MOD){
				ll x=a[j+k],y=a[j+k+i]*t%MOD;
				a[j+k]=(x+y)%MOD,a[j+k+i]=(x-y+MOD)%MOD;
			}
		}
	}
	if(f==-1){
		ll invn=qpow(n,MOD-2);
		for(int i=0;i<n;i++) a[i]=a[i]*invn%MOD;
	}
}
void CDQ(int l,int r){
	if(l==r){pls(f[l],g[l]);return;} //f[0]产生的贡献，建议不把f[0]一起卷积
	int mid=(l+r)>>1;
	CDQ(l,mid);
	init(r-l+1);
	for(int i=0;i<lim;i++) A[i]=B[i]=0; 
	for(int i=l;i<=mid;i++) A[i-l]=f[i];
	for(int i=1;i<=r-l;i++) B[i-1]=g[i];
	NTT(A,lim,1),NTT(B,lim,1);
	for(int i=0;i<lim;i++) A[i]=A[i]*B[i]%MOD;
	NTT(A,lim,-1);
	for(int i=mid+1;i<=r;i++) pls(f[i],A[i-l-1]);
	CDQ(mid+1,r);
}
int main(){
	read(n);
	for(int i=1;i<n;i++) read(g[i]);
	f[0]=1;
	CDQ(1,n); //习惯做到n，但是题目只用做到n-1
	for(int i=0;i<n;i++) write(f[i]);
	putchar('\n');
	flush();
	return 0;
}
```
