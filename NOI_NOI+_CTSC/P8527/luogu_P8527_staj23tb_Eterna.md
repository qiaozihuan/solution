对于 $\{a\}$ 序列分块，然后一次操作中的散块部分先暴力加上。

然后考虑整块，记 $f_{x,y}$ 为块 $x$ 对 $[y,y+\mathrm{len}]$ 的贡献次数。

可以得出这一个整块 $[e_0,\ldots,e_{\mathrm{len}-1}]$ 对位置 $i$ 的贡献 $c_i=\sum\limits _{k=0}^{\mathrm{len}-1}f_{i-k}e_k$。

是一个卷积形式，直接上 FFT 即可。

设块长为 $B$，复杂度为 $\mathcal{O}(\dfrac{n(m+n\log n)}{B}+mB)$。

不会算不等式，最优复杂度大概是 $\mathcal{O}(n\sqrt{m \log n})$。

```cpp
#include<bits/stdc++.h>
#define rd read()
#define gc pa == pb && (pb = (pa = buf) + fread(buf, 1, 100000, stdin), pa == pb) ? EOF : *pa++
using namespace std;
static char buf[100000], * pa(buf), * pb(buf);
inline int read(){
	unsigned int x=0,s=gc;while(!isdigit(s))s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return x;
}
const double PI=acos(-1);
const int N=200005,B=1200,S=N/B+5;
struct com{
	double a,b;
	inline com operator +(const com &o)const{
		return {a+o.a,b+o.b};
	}
	inline com operator -(const com &o)const{
		return {a-o.a,b-o.b};
	}
	inline com operator *(const com &o)const{
		return {a*o.a-b*o.b,a*o.b+b*o.a};
	}
}a[N];double p[N],q[N];
int n,m,g,t,D[N],E[N],rs[N],bl[N],rev[N],L[S],R[S],f[S][N];
inline void FFT(com *d,int tp){
	for(int i=0;i<t;++i)if(rev[i]<i)swap(d[rev[i]],d[i]);
	for(int L=1;L<t;L<<=1){
		com W={cos(PI/L),sin(PI*tp/L)};
		for(int i=0;i<t;i+=L<<1){
			com w={1,0},a1,a2;
			for(int j=i;j<i+L;w=w*W,++j)
				a1=d[j],a2=d[j+L]*w,
				d[j]=a1+a2,d[j+L]=a1-a2;
		}
	}
}
inline void mul(int *A,int *B){
	for(int i=0;i<t;++i)a[i]={A[i],B[i]};
	FFT(a,1);for(int i=0;i<t;++i)a[i]=a[i]*a[i];
	FFT(a,-1);for(int i=1;i<=n;++i)rs[i]+=(int)(a[i].b/2/t+0.5);
}
inline void BL(int ll,int l,int r,int K){
	for(int j=l;j<=r;++j)rs[K+j-ll]+=E[j];
}
signed main(){
	n=rd;for(int i=1;i<=n;bl[i]=(i-1)/B+1,++i)E[i]=rd;m=rd;
	for(int i=1;i<=bl[n];++i)L[i]=R[i-1]+1,R[i]=min(i*B,n);
	t=1;while(t<=n+B)t<<=1;
	for(int i=0;i<t;++i)rev[i]=(rev[i>>1]>>1)|((i&1)<<__lg(t)-1);
	for(int i=1,l,r,K;i<=m;++i){
		l=rd,r=rd,K=rd;
		if(bl[l]==bl[r])BL(l,l,r,K);
		else{
			BL(l,l,R[bl[l]],K),BL(l,L[bl[r]],r,K),K+=R[bl[l]]-l+1;
			for(int j=bl[l]+1;j<bl[r];K+=R[j]-L[j]+1,++j)++f[j][K];
		}
	}
	for(int i=1;i<=bl[n];++i){
		int tot=0;
		for(int j=L[i];j<=R[i];++j)D[tot++]=E[j];
		mul(f[i],D);
	}
	for(int i=1;i<=n;++i)cout<<rs[i]<<'\n';return 0;
}
```
