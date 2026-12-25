## 前置知识
[多项式对数函数](https://www.luogu.com.cn/article/duqc812y)
## 引理：多项式牛顿迭代
给定多项式 $G(x,y)$，已知多项式 $f(x)$ 满足：
$G(x, f(x))\equiv 0\pmod{x^{n}}
$ 且存在数值 $f_1$ 使 $G(x, y)$ 满足以下条件：
:::align{center}
$G(0,f_1)=0$

$\frac{\partial G}{\partial 𝑦}(0,f_1)\not\neq0$
:::
求出模 $x^{n}$ 意义下的 $f(x)$。

### 做法：

考虑倍增。

首先当 $n=1$ 时，$[x^{0}]G(x,f(x))=0$ 的解需要单独求出，假设中的 $f_1$ 即为一个解。

假设现在已经得到了模 $x^{\lceil\frac{n}{2}\rceil}$ 意义下的解$f_{\lceil\frac{n}{2}\rceil}(x)$，要求模 $x^{n}$ 意义下的解 $f(x)=f_n(x)$。
将 $G(x,f(x))$ 对 $f(x)$ 在 $f(x)=f_{\lceil\frac{n}{2}\rceil}(x)$ 处进行泰勒展开，有：
:::align{center}
$\sum_{i=0}^{+\infty}\frac{\frac{\partial^i G}{\partial y^i}(x,f_{\lceil\frac{n}{2}\rceil}(x))}{i!}(f(x)-f_{\lceil\frac{n}{2}\rceil}(x))^{i}\equiv 0(\bmod{x^{n}})$
:::
因为 $f(x)-f_{\lceil\frac{n}{2}\rceil}(x)$ 的最低非零项次数最低为 $\lceil\frac{n}{2}\rceil$，故有：
:::align{center}
$\forall 2\leqslant i:(f(x)-f_{\lceil\frac{n}{2}\rceil}(x))^{i}\equiv 0\pmod{x^{n}}$
:::
则：
:::align{center}
$\begin{aligned}
\sum_{i=0}^{+\infty}\frac{\frac{\partial^i G}{\partial y^i}(x,f_{\lceil\frac{n}{2}\rceil}(x))}{i!}(f(x)-f_{\lceil\frac{n}{2}\rceil}(x))^{i}&\equiv G(x,f_{\lceil\frac{n}{2}\rceil}(x))+\frac{\partial G}{\partial y}(x,f_{\lceil\frac{n}{2}\rceil}(x))[f(x)-f_{\lceil\frac{n}{2}\rceil}(x)]\equiv 0\pmod{x^{n}}
\end{aligned}$

$f_n(x)\equiv f_{\lceil\frac{n}{2}\rceil}(x)-\frac{G(x,f_{\lceil\frac{n}{2}\rceil}(x))}{\frac{\partial G}{\partial y}(x,f_{\lceil\frac{n}{2}\rceil}(x))}\pmod{x^{n}}$
:::
所以我们可以递归求解。
## 题解
记 $G(x,y)=\ln y-A(x)$，满足牛顿迭代的限制条件。所以此时：

:::align{center}
$B_n(x)\equiv B_{\lceil\frac{n}{2}\rceil}(x)-\frac{\ln B_{\lceil\frac{n}{2}\rceil}(x)-A(x)}{\frac{1}{B_{\lceil\frac{n}{2}\rceil}(x)}}$

$\equiv B_{\lceil \frac{n}{2}\rceil}(x)(1-\ln B_{\lceil\frac{n}{2}\rceil}+A(x))$
:::
求出对数，递归求解即可。

复杂度 $O(n\log n)$。
## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=5e5+5,mod=998244353,g=3;
int n,A[N],B[N],r[N],c[N],d[N],lim,inv;

int qpow(int a,int b,int res=1){
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}

void init(int nn){
	lim=1;
	while(lim<(nn<<1)) lim<<=1;inv=qpow(lim,mod-2);
	for(int i=0;i<lim;i++) r[i]=(r[i>>1]>>1)|((i&1)*(lim>>1));
	return;
}

void NTT(int *a,int limit,bool type){
	for(int i=0;i<limit;i++)
		if(r[i]>i) swap(a[i],a[r[i]]);
	for(int k=1;k<limit;k<<=1){
		int gn=qpow(g,(mod-1)/(k<<1));
		if(!type) gn=qpow(gn,mod-2);
		for(int i=0;i<limit;i+=(k<<1))
			for(int j=0,G=1;j<k;j++,G=G*gn%mod){
				int x=a[i+j+k]*G%mod,y=a[i+j];
				a[i+j+k]=(y-x+mod)%mod;
				a[i+j]=(x+y)%mod;
			}
	}
	return;
}

void Mul(int *a,int *b,int nn){
	copy(a,a+nn,c),fill(c+nn,c+lim,0),NTT(b,lim,1),NTT(c,lim,1);
	for(int i=0;i<lim;i++) b[i]=b[i]*c[i]%mod;
	NTT(b,lim,0),fill(b+nn,b+lim,0);
	for(int i=0;i<lim;i++) b[i]=b[i]*inv%mod;
	return;
}

void Inv(int *a,int *b,int nn){
	if(nn==1) return b[0]=qpow(a[0],mod-2),void();
	Inv(a,b,(nn+1)>>1),init(nn);
	copy(a,a+nn,c),fill(c+nn,c+lim,0),NTT(b,lim,1),NTT(c,lim,1);
	for(int i=0;i<lim;i++) b[i]=(2-b[i]*c[i]%mod+mod)%mod*b[i]%mod;
	NTT(b,lim,0),fill(b+nn,b+lim,0);
	for(int i=0;i<lim;i++) b[i]=b[i]*inv%mod;
	return;
}

void Ln(int *a,int *b,int nn){
	fill(d,d+N,0),Inv(a,d,nn),copy(a,a+nn,c),fill(c+nn,c+lim,0);
	for(int i=0;i<nn;i++) c[i]=c[i+1]*(i+1)%mod;Mul(c,d,nn);
	for(int i=nn-1;i>0;i--) b[i]=d[i-1]*qpow(i,mod-2)%mod;
	return b[0]=0,fill(b+nn,b+lim,0),void();
}

void Exp(int *a,int *b,int nn){
	if(nn==1) return b[0]=1,void();
	Exp(a,b,(nn+1)>>1),Ln(b,d,nn),init(nn);
	copy(a,a+nn,c),fill(c+nn,c+lim,0),NTT(b,lim,1),NTT(c,lim,1),NTT(d,lim,1);
	for(int i=0;i<lim;i++) b[i]=((b[i]-b[i]*d[i]%mod+mod)%mod+c[i]*b[i]%mod)%mod;
	NTT(b,lim,0),fill(b+nn,b+lim,0);
	for(int i=0;i<lim;i++) b[i]=b[i]*inv%mod;
	return;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i=0;i<n;i++) cin >> A[i];Exp(A,B,n);
	for(int i=0;i<n;i++) cout << B[i] <<" ";
	return 0;
}
