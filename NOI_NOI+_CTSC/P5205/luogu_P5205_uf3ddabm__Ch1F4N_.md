其实只需要 ntt 板子就可以做这个题了，多项式求逆，多项式 exp 和多项式 ln 都不需要会。

假若 $F=f^2$，显然有 $[x^0]f=\sqrt{[x^0]F}$，然后假设我们已经求出了 $[x^0]f,[x^1]f,[x^2]f,\dots,[x^{n-1}]f$，根据 $[x^n]F=\sum_{i=0}^n [x^i]f \times [x^{n-i}]f$，有 $[x^n]f=\frac{[x^n]F-\sum_{i=1}^{n-1}[x^i]f \times [x^{n-i}]f}{2 \times [x^0]f}$。

利用分治 ntt 优化这个过程，计算 $\sum_{i=1}^{n-1}[x^i]f \times [x^{n-i}]f$ 时，为了避免算重贡献，我们将一对 $(i,n-i)$ 的贡献挂在 $i,n-i$ 中更大的那一者上，具体地我们计算所有满足 $x<y,x+y=n$ 的贡献，将其乘 $2$ 之后加上 $x=y$ 的贡献即可。

考虑在执行 $solve(l,r)$ 时，我们先执行了 $solve(l,mid)$，然后去计算 $y \in [l,mid],x+y \in [mid+1,r]$ 的贡献，相当于 $x \in [1,\min(r-l+1,mid)],y \in [l,mid],x<y$ 的贡献。我们先用一次 ntt 计算出 $x \in [1,\min(r-l+1,mid)],y \in [l,mid]$ 的贡献，然后你发现 $x,y \in [l,\min(r-l+1,mid)]$ 的情况会被多算一次贡献，再用一次 ntt 算出这种情况的贡献并减去即可。

至此我们在 $O(n \log^2 n)$ 的时间内解决了多项式开根的问题。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 5e5+114;
const int mod = 998244353;
int g = 3;
int qpow(int a,int b){
    if(b==0) return 1;
    if(b==1) return a;
    int res=qpow(a,b>>1);
    res=res*res%mod;
    if(b&1) res=res*a%mod;
    return res;
}
namespace NTT{
	const int maxn = 1e6+114;
	int r[maxn];
	int l1,l2,n,lim;
	int a[maxn],b[maxn],c[maxn];
	void init(){
		for(int i=1;i<n;i++){
		    r[i]=((r[i>>1]>>1)|((i&1)<<(lim-1)));
		}
	}
	void ntt(int *f,int op){
		for(int i=0;i<n;i++)
		    if(i<r[i]) swap(f[i],f[r[i]]);
		for(int len=2,k=1;len<=n;len<<=1,k<<=1){
		    int Wn=qpow((op==1)?g:qpow(g,mod-2),(mod-1)/len);
		    for(int i=0;i<n;i+=len){
		        for(int j=0,w=1;j<k;j++,w=w*Wn%mod){
		            int x=f[i+j],y=f[i+j+k]*w%mod;
		            f[i+j]=(x+y)%mod;
		            f[i+j+k]=(x+mod-y)%mod;
		        }
		    }
		}
		if(op==-1){
		    int inv=qpow(n,mod-2);
		    for(int i=0;i<n;i++) f[i]=f[i]*inv%mod;
		}
	}
}
int F[maxn];
int f[maxn];
void Sqrt(int l,int r){
	if(l==r){
		//F[n]=2*f[n]*f[0]+\sum_{i=1}^{n-1} f[i]*f[n-i]
		//前面都是无序对，乘*=2
		f[l]=f[l]*2%mod;
		//如果 n 是偶数额外加上一个 f[n/2]*f[n/2]
		if(!(l&1)) f[l]=(f[l]+f[l/2]*f[l/2]%mod)%mod;
		f[l]=(F[l]+mod-f[l])%mod*qpow(f[0],mod-2)%mod;
		f[l]=f[l]*((mod+1)/2)%mod;
		return ;
	}
	int mid=(l+r)>>1;
	Sqrt(l,mid);
	//i<n-i n-i \in [l,mid]
	//f[l],f[l+1],...,f[mid] 与 f[1],f[2],...,f[min(mid,r-l)] 合并
	//满足前者下标比后者大
	//先不管限制卷到一起
	NTT::n=1,NTT::lim=0;
	while(NTT::n<=2*(r-l+1)) NTT::n<<=1,NTT::lim++;
	NTT::init();
	for(int i=0;i<NTT::n;i++) NTT::a[i]=NTT::b[i]=NTT::c[i]=0;
	for(int i=l;i<=mid;i++) NTT::a[i-l]=f[i];
	for(int i=1;i<=min(mid,r-l+1);i++) NTT::b[i]=f[i];
	NTT::ntt(NTT::a,1);
	NTT::ntt(NTT::b,1);
	for(int i=0;i<NTT::n;i++) NTT::c[i]=NTT::a[i]*NTT::b[i]%mod;
	NTT::ntt(NTT::c,-1);
	for(int i=mid+1;i<=r;i++) f[i]=(f[i]+NTT::c[i-l])%mod;
	//然后发现 i,j \in [l,min(mid,r-l)] 的 i,j 会被额外算一次贡献，于是容斥掉多算的贡献
	if(min(mid,r-l)>=l){
		NTT::n=1,NTT::lim=0;
		while(NTT::n<=2*(r-l+1)) NTT::n<<=1,NTT::lim++;
		NTT::init();
		for(int i=0;i<NTT::n;i++) NTT::a[i]=NTT::b[i]=NTT::c[i]=0;
		for(int i=l;i<=min(mid,r-l+1);i++) NTT::a[i-l]=f[i];
		for(int i=l;i<=min(mid,r-l+1);i++) NTT::b[i]=f[i];
		NTT::ntt(NTT::a,1);
		NTT::ntt(NTT::b,1);
		for(int i=0;i<NTT::n;i++) NTT::c[i]=NTT::a[i]*NTT::b[i]%mod;
		NTT::ntt(NTT::c,-1);
		//i=j
		for(int i=l;i<=min(mid,r-l+1);i++){
			NTT::c[2*i-l]=(NTT::c[2*i-l]+f[i]*f[i]%mod)%mod;
		}
		for(int i=0;i<NTT::n;i++) NTT::c[i]=NTT::c[i]*((mod+1)/2)%mod;
		for(int i=mid+1;i<=r;i++) f[i]=(f[i]+mod-NTT::c[i-l])%mod;
	}
	Sqrt(mid+1,r);
}
int n;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=0;i<n;i++) cin>>F[i];
    f[0]=1;
    if(n>1) Sqrt(1,n-1);
    for(int i=0;i<n;i++) cout<<f[i]<<" ";
    return 0;
}
```
