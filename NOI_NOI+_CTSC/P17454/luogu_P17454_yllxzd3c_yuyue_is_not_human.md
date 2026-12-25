> 这个唐人推导的时候喜欢写 $\hat T(z)$ 而不是 $\hat T$，致歉！

我去这真是题吗。  
$f$ 对应一个外向基环树森林。$f^k(x)=x$ 意味着 $x$ 在环上且环长 $L\mid k$。  
令 $\hat T(z)$ 为有根标号树的 $\text{EGF}$，由 $\text{Cayley}$ 公式 $t_n=n^{n-1}$ 即 $\hat T(z)=ze^{\hat T(z)}$。  
我们记 $a_{n,p}$ 表示 $n$ 个点时恰有 $p$ 个 $k$ 阶迭代不动点的 $f$ 数量，以及 $\hat F(z,x)$ 满足  
$$
\hat F(z,x)=\sum_{n\ge 1}\sum_{p\in[0,n]}\frac{a_{n,p}}{n!}z^nx^p.
$$

注意到我们可以把环上每条边移除形成若干颗有根树，所以单个 $L$ 环的 $\text{EGF}$ 实际上是 $\frac{\hat T(z)^L}{L}$，**注意环是循环的要除以 $L$，赛时被阴了。**  
我们用 $x^L$ 标记 $L\mid k$ 是否满足，则  
$$
\hat F(z,x)=\exp\left(\sum_{L\nmid k}\frac{\hat T(z)^L}{L}+\sum_{L\mid k}\frac{x^L\hat T(z)^L}{L}\right)
=\frac{1}{1-\hat T(z)}\exp\left(\sum_{L\mid k}\frac{(x^L-1)\hat T(z)^L}{L}\right).
$$

令  
$$
E(x)=\exp\left(\sum_{L\mid k}\frac{x^L}{L}\right),\quad
A(t)=\exp\left(-\sum_{L\mid k}\frac{t^L}{L}\right),\quad
G(t)=\frac{A(t)}{1-t}.
$$
那么  
$$
\hat F(z,x)=E(x\hat T(z))G(\hat T(z)).
$$
提取 $x^p$：  
$$
[x^p]\hat F(z,x)=e_p\hat T(z)^pG(\hat T(z)),\quad E(x)=\sum_{p\ge 0}e_px^p.
$$
于是  
$$
\frac{a_{n,p}}{n!}=e_p\,[z^n]\hat T(z)^pG(\hat T(z)).
$$
这不拉反吗。对于公式  
$$
[z^n]\Psi(\hat T(z))=\frac{1}{n}[t^{n-1}]\Psi'(t)\phi(t)^n
$$
我们取  
$$
\Psi(t)=t^pG(t),
$$
$$
\Psi'(t)=t^{p-1}\bigl(pG(t)+tG'(t)\bigr).
$$

设 $G(t)=\sum_m g_mt^m$，则 $pG+tG'=\sum_m(p+m)g_mt^m$。于是  
$$
[z^n]\hat T(z)^pG(\hat T(z))
=\frac{1}{n}\sum_{m=0}^{n-p}(p+m)g_m\frac{n^{\,n-p-m}}{(n-p-m)!}.
$$

得到  
$$
a_{n,p}=e_p\,(n-1)!\sum_{m=0}^{n-p}(p+m)g_m\frac{n^{\,n-p-m}}{(n-p-m)!}.
$$

其中 $g_m=\sum_{j\le m}a_j$，$a_j=[t^j]A(t)$。

然后用两个递推求 $E(x),A(t)$ 系数：  
$E(x)=\exp\left(\sum_{d\mid k}\frac{x^d}{d}\right)$：

$$
m\,e_m=\sum_{\substack{d\mid k\\d\le m}}e_{m-d},\quad e_0=1.
$$

$A(t)=\exp\left(-\sum_{d\mid k}\frac{t^d}{d}\right)$：

$$
m\,a_m=-\sum_{\substack{d\mid k\\d\le m}}a_{m-d},\quad a_0=1.
$$

做完了。总时间复杂度是 $O(n\tau(k))$ 量级的，总之过了。  
代码写的有点丑……

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define vint vector<int>
const int N=1000010,mod=1e9+7;
int T,n,k,p,fc[N],iv[N],inv[N],a[N];
int Pow(int a,int b=mod-2){int r=1;for(;b;b>>=1,a=a*a%mod) if(b&1) r=r*a%mod;return r;}
vint getd(int x){
	vector<int> d;
	for(int i=1;i*i<=x;i++) if(x%i==0){
		d.push_back(i);if(i*i!=x) d.push_back(x/i);
	}sort(d.begin(),d.end());
	return d;
}
signed main(){
	for(int i=fc[0]=1;i<N;i++) fc[i]=fc[i-1]*i%mod;
	iv[N-1]=Pow(fc[N-1]);for(int i=N-2;i>=0;i--) iv[i]=iv[i+1]*(i+1)%mod;
	inv[1]=1;for(int i=2;i<N;i++) inv[i]=mod-(mod/i)*inv[mod%i]%mod;
	cin>>T;while(T--){
		cin>>n>>k>>p;
		auto d=getd(k);
		// e_p=[x^p]exp(sum_{d|k}x^d/d)
		a[0]=1;
		for(int i=1;i<=p;i++){
			int s=0;
			for(int x:d){if(x>i) break;s=(s+a[i-x])%mod;}
			a[i]=s*inv[i]%mod;
		}
		int ep=a[p],r=n-p;
		// A(t)=exp(-sum_{d|k}t^d/d)
		a[0]=1;
		for(int i=1;i<=r;i++){
			int s=0;
			for(int x:d){if(x>i) break;s=(s+a[i-x])%mod;}
			a[i]=(mod-s)*inv[i]%mod;
		}
		// G(t)=A(t)/(1-t)，系数是前缀和
		int s=0,tot=Pow(n,r),pre=0;
		for(int i=0;i<=r;i++){
			pre=(pre+a[i])%mod;
			s=(s+pre*(p+i)%mod*tot%mod*iv[r-i]%mod)%mod;
			tot=tot*inv[n]%mod;
		}
		cout<<ep*fc[n-1]%mod*s%mod<<'\n';
	} 
}

/*
？！拉反反拉！？ 
*/

```
