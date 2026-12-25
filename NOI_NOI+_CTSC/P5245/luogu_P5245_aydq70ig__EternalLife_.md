# 多项式乘法逆

#### [模板题](https://www.luogu.com.cn/problem/P4238)

这里用的是[牛顿迭代法](https://baike.baidu.com/item/%E7%89%9B%E9%A1%BF%E8%BF%AD%E4%BB%A3%E6%B3%95/10887580)，牛顿迭代一般用于求一个函数的根（即与 $x$ 轴的交点）。

牛顿迭代公式：

$$
x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}
$$

其中，$f'(x)$ 是 $f(x)$ 的导数。

可以理解为利用函数在某点的切线来逼近函数本身，并通过不断求解该切线与 $x$ 轴的交点来迭代逼近方程的真实根。

回到本题，我们考虑移项。

$$
F(x)-\frac{1}{G(x)}\equiv0\pmod{x^n}
$$

然后令 $H(t)=F(x)-\frac{1}{t}$，则有

$$
H(G(x))\equiv0\pmod{x^n}
$$

然后套牛顿迭代公式，得

$$
G_{n+1}(x)=G_n(x)-\frac{H(G_{n}(x))}{H'(G_{n}(x))}
$$

又由于 $H(G_n(x))=F(x)-\frac{1}{G_n(x)}$，$H'(G_n(x))=\frac{1}{G_n(x)^2}$，则有

$$
G_{n+1}(x)=G_{n}(x)-\frac{F(x)-\frac{1}{G_n(x)}}{\frac{1}{G_n(x)^2}}
$$

化简，得

$$
G_{n+1}(x)=2G_n(x)-G_n(x)^2F(x)
$$

然后递推做 NTT 即可。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=3e6+10;
const int P=998244353,G=3;
int n;
int a[maxn],b[maxn],c[maxn];
int rev[maxn],bit,tot;
int qpow(int x,int k){
	int base=1;
	while(k){
		if(k&1) base=base*x%P;
		x=x*x%P;
		k>>=1;
	}
	return base%P;
}
const int Gi=qpow(G,P-2);
void NTT(int a[],int type){
	for(int i=0;i<tot;i++){
		if(i<rev[i]) swap(a[i],a[rev[i]]);
	}
	for(int mid=1;mid<tot;mid<<=1){
		int wi;
		if(type==1) wi=qpow(G,(P-1)/(mid<<1));
		else wi=qpow(Gi,(P-1)/(mid<<1));
		for(int i=0;i<tot;i+=mid*2){
			int wk=1;
			for(int j=0;j<mid;j++,wk=wk*wi%P){
				int x=a[i+j],y=wk*a[i+j+mid]%P;
				a[i+j]=(x+y)%P;
				a[i+j+mid]=(x-y+P)%P;
			}
		}
	}
	if(type==-1){
		int inv_n=qpow(tot,P-2);
		for(int i=0;i<tot;i++) a[i]=a[i]*inv_n%P;
	}
}
void INV(int b[],int a[],int n){
	if(n==1){
		b[0]=qpow(a[0],P-2);
		return;
	}
	INV(b,a,(n+1)>>1);
	int len=1;
	bit=0;
	while(len<(n<<1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) c[i]=a[i]; for(int i=n;i<tot;i++) c[i]=0;
	NTT(b,1); NTT(c,1);
	for(int i=0;i<tot;i++) b[i]=(2-b[i]*c[i]%P+P)%P*b[i]%P;
	NTT(b,-1);
	for(int i=n;i<tot;i++) b[i]=0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=0;i<n;i++) cin>>a[i],a[i]%=P;
	INV(b,a,n);
	for(int i=0;i<n;i++) cout<<b[i]<<' ';
	return 0;
}
```
:::

:::info[时间复杂度分析]
设 $T(n)$ 为计算 $n$ 次多项式逆元的总时间。则有：

$$
T(n) = T\left(\left\lceil \frac{n}{2} \right\rceil\right) + O(n \log n)
$$

展开递归：

$$
T(n) = \sum_{k=0}^{\lfloor \log_2 n \rfloor} O\left( \frac{n}{2^k} \log \frac{n}{2^k} \right)
$$

令 $n_k = \frac{n}{2^k}$，则：

$$
T(n) = O\left( \sum_{k=0}^{\lfloor \log n \rfloor} n_k \log n_k \right)
$$

由于 $n_k \log n_k = \frac{n}{2^k} (\log n - k)$，求和：

$$
\sum_{k=0}^{\lfloor \log n \rfloor} \frac{n}{2^k} (\log n - k) = n \left( \log n \sum_{k=0}^{\lfloor \log n \rfloor} \frac{1}{2^k} - \sum_{k=0}^{\lfloor \log n \rfloor} \frac{k}{2^k} \right)
$$

已知 $\sum_{k=0}^{\infty} \frac{1}{2^k} = 2$，$\sum_{k=0}^{\infty} \frac{k}{2^k} = 2$，因此括号内为 $O(1)$。故：

$$
T(n) = O(n \log n)
$$
:::

# 多项式 ln

#### [模板题](https://www.luogu.com.cn/problem/P4725)

考虑求导，则有

$$
\begin{aligned}
\ln (A(x))'&=\ln'(A(x))A'(x)\\
&=\frac{A'(x)}{A(x)}
\end{aligned}
$$

这个东西用多项式乘法逆即可，然后再积分回去即可。

求导代码：

```
void DIFF(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i-1]=i*f[i]%P;
	g[n-1]=0;
}
```

积分代码：

```
void INTG(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i]=f[i-1]*qpow(i,P-2)%P;
	g[0]=0;
}
```

:::success[Code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=6e6+10;
const int P=998244353,G=3;
int n;
int fa[maxn],fb[maxn];
int c[maxn],d[maxn],e[maxn],tmp[maxn];
int rev[maxn],bit,tot;
int qpow(int x,int k){
	int base=1;
	while(k){
		if(k&1) base=base*x%P;
		x=x*x%P;
		k>>=1;
	}
	return base%P;
}
const int Gi=qpow(G,P-2);
void NTT(int a[],int type){
	for(int i=0;i<tot;i++){
		if(i<rev[i]) swap(a[i],a[rev[i]]);
	}
	for(int mid=1;mid<tot;mid<<=1){
		int wi;
		if(type==1) wi=qpow(G,(P-1)/(mid<<1));
		else wi=qpow(Gi,(P-1)/(mid<<1));
		for(int i=0;i<tot;i+=mid*2){
			int wk=1;
			for(int j=0;j<mid;j++,wk=wk*wi%P){
				int x=a[i+j],y=wk*a[i+j+mid]%P;
				a[i+j]=(x+y)%P;
				a[i+j+mid]=(x-y+P)%P;
			}
		}
	}
	if(type==-1){
		int inv_n=qpow(tot,P-2);
		for(int i=0;i<tot;i++) a[i]=a[i]*inv_n%P;
	}
}
void INV(int b[],int a[],int n){
	if(n==1){
		b[0]=qpow(a[0],P-2);
		return;
	}
	INV(b,a,(n+1)>>1);
	int len=1;
	bit=0;
	while(len<(n<<1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) c[i]=a[i];
	for(int i=n;i<tot;i++) c[i]=0;
	for(int i=(n+1)/2;i<tot;i++) b[i]=0;
	NTT(b,1); NTT(c,1);
	for(int i=0;i<tot;i++) b[i]=(2-b[i]*c[i]%P+P)%P*b[i]%P;
	NTT(b,-1);
	for(int i=n;i<tot;i++) b[i]=0;
}
void MUL(int a[],int b[],int c[],int n,int m){
	int len=1;
	bit=0;
	while(len<(n+m-1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) d[i]=a[i];
	for(int i=n;i<tot;i++) d[i]=0;
	for(int i=0;i<m;i++) e[i]=b[i];
	for(int i=m;i<tot;i++) e[i]=0;
	NTT(d,1); NTT(e,1);
	for(int i=0;i<tot;i++) c[i]=d[i]*e[i]%P;
	NTT(c,-1);
}
void DIFF(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i-1]=i*f[i]%P;
	g[n-1]=0;
}
void INTG(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i]=f[i-1]*qpow(i,P-2)%P;
	g[0]=0;
}
void LN(int f[],int g[],int n){
	int df[maxn],inv_f[maxn],mul_res[maxn];
	for(int i=0;i<n;i++) tmp[i]=f[i];
	DIFF(f,df,n);
	INV(inv_f,tmp,n);
	MUL(df,inv_f,mul_res,n,n);
	INTG(mul_res,g,n);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=0;i<n;i++) cin>>fa[i],fa[i]%=P;
	LN(fa,fb,n);
	for(int i=0;i<n;i++) cout<<fb[i]%P<<' ';
	return 0;
}
```
:::

# 多项式 exp

#### [模板题](https://www.luogu.com.cn/problem/P4726)

令 $\ln G(x)=F(x)$，则有

$$
F(x)-\ln G(x)=0
$$

考虑牛顿迭代，令 $H(t)=F(x)-\ln t$，则有

$$
H(G(x))=0\\
G_{n+1}(x)=G_n(x)-\frac{H(G_{n}(x))}{H'(G_{n}(x))}\\
G_{n+1}(x)=G_n(x)-\frac{F(x)-\ln G_n(x)}{-\frac{1}{G_n(x)}}\\
G_{n+1}(x)=G_n(x)(1+F(x)-\ln G_n(x))\\
$$

多项式乘法 + 多项式 ln + 多项式乘法逆即可。

:::success[Code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=6e6+10;
const int P=998244353,G=3;
int n;
int fa[maxn],fb[maxn];
int c[maxn],d[maxn],e[maxn],tmp[maxn];
int rev[maxn],bit,tot;
int ln_G[maxn],tmp_G[maxn];  
int qpow(int x,int k){
	int base=1;
	while(k){
		if(k&1) base=base*x%P;
		x=x*x%P;
		k>>=1;
	}
	return base%P;
}
const int Gi=qpow(G,P-2);
void NTT(int a[],int type){
	for(int i=0;i<tot;i++){
		if(i<rev[i]) swap(a[i],a[rev[i]]);
	}
	for(int mid=1;mid<tot;mid<<=1){
		int wi;
		if(type==1) wi=qpow(G,(P-1)/(mid<<1));
		else wi=qpow(Gi,(P-1)/(mid<<1));
		for(int i=0;i<tot;i+=mid*2){
			int wk=1;
			for(int j=0;j<mid;j++,wk=wk*wi%P){
				int x=a[i+j],y=wk*a[i+j+mid]%P;
				a[i+j]=(x+y)%P;
				a[i+j+mid]=(x-y+P)%P;
			}
		}
	}
	if(type==-1){
		int inv_n=qpow(tot,P-2);
		for(int i=0;i<tot;i++) a[i]=a[i]*inv_n%P;
	}
}
void INV(int b[],int a[],int n){
	if(n==1){
		b[0]=qpow(a[0],P-2);
		return;
	}
	INV(b,a,(n+1)>>1);
	int len=1;
	bit=0;
	while(len<(n<<1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) c[i]=a[i];
	for(int i=n;i<tot;i++) c[i]=0;
	for(int i=(n+1)/2;i<tot;i++) b[i]=0;
	NTT(b,1); NTT(c,1);
	for(int i=0;i<tot;i++) b[i]=(2-b[i]*c[i]%P+P)%P*b[i]%P;
	NTT(b,-1);
	for(int i=n;i<tot;i++) b[i]=0;
}
void MUL(int a[],int b[],int c[],int n,int m){
	int len=1;
	bit=0;
	while(len<(n+m-1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) d[i]=a[i];
	for(int i=n;i<tot;i++) d[i]=0;
	for(int i=0;i<m;i++) e[i]=b[i];
	for(int i=m;i<tot;i++) e[i]=0;
	NTT(d,1); NTT(e,1);
	for(int i=0;i<tot;i++) c[i]=d[i]*e[i]%P;
	NTT(c,-1);
}
void DIFF(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i-1]=i*f[i]%P;
	g[n-1]=0;
}
void INTG(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i]=f[i-1]*qpow(i,P-2)%P;
	g[0]=0;
}
void LN(int f[],int g[],int n){
	int df[maxn],inv_f[maxn],mul_res[maxn];
	for(int i=0;i<n;i++) tmp[i]=f[i];
	DIFF(f,df,n);
	INV(inv_f,tmp,n);
	MUL(df,inv_f,mul_res,n,n);
	INTG(mul_res,g,n);
}
void EXP(int g[],int f[],int n){
	if(n==1){
		g[0]=1;
		return;
	}
	EXP(g,f,(n+1)>>1);
	LN(g,ln_G,n);
	for(int i=0;i<n;i++) tmp_G[i]=(f[i]-ln_G[i]+P)%P;
	tmp_G[0]=(tmp_G[0]+1)%P;
	MUL(g,tmp_G,g,n,n);
	for(int i=n;i<tot;i++) g[i]=0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=0;i<n;i++) cin>>fa[i],fa[i]%=P;
	EXP(fb,fa,n);
	for(int i=0;i<n;i++) cout<<fb[i]%P<<' ';
	return 0;
}
```
:::

# 多项式开根

#### [模板题](https://www.luogu.com.cn/problem/P5205)

注意到 $A(x)^{\frac{1}{2}}=\exp(\frac{1}{2}\ln(A(x)))$。

然后套上面两个模板即可。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=1<<19;
const int P=998244353,G=3;
int n;
int fa[maxn],fb[maxn];
int c[maxn],d[maxn],e[maxn],tmp[maxn],tmp2[maxn];
int rev[maxn],bit,tot;
int ln_G[maxn],tmp_G[maxn];  
int qpow(int x,int k){
	int base=1;
	while(k){
		if(k&1) base=base*x%P;
		x=x*x%P;
		k>>=1;
	}
	return base%P;
}
const int Gi=qpow(G,P-2);
void NTT(int a[],int type){
	for(int i=0;i<tot;i++){
		if(i<rev[i]) swap(a[i],a[rev[i]]);
	}
	for(int mid=1;mid<tot;mid<<=1){
		int wi;
		if(type==1) wi=qpow(G,(P-1)/(mid<<1));
		else wi=qpow(Gi,(P-1)/(mid<<1));
		for(int i=0;i<tot;i+=mid*2){
			int wk=1;
			for(int j=0;j<mid;j++,wk=wk*wi%P){
				int x=a[i+j],y=wk*a[i+j+mid]%P;
				a[i+j]=(x+y)%P;
				a[i+j+mid]=(x-y+P)%P;
			}
		}
	}
	if(type==-1){
		int inv_n=qpow(tot,P-2);
		for(int i=0;i<tot;i++) a[i]=a[i]*inv_n%P;
	}
}
void INV(int b[],int a[],int n){
	if(n==1){
		b[0]=qpow(a[0],P-2);
		return;
	}
	INV(b,a,(n+1)>>1);
	int len=1;
	bit=0;
	while(len<(n<<1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) c[i]=a[i];
	for(int i=n;i<tot;i++) c[i]=0;
	for(int i=(n+1)/2;i<tot;i++) b[i]=0;
	NTT(b,1); NTT(c,1);
	for(int i=0;i<tot;i++) b[i]=(2-b[i]*c[i]%P+P)%P*b[i]%P;
	NTT(b,-1);
	for(int i=n;i<tot;i++) b[i]=0;
}
void MUL(int a[],int b[],int c[],int n,int m){
	int len=1;
	bit=0;
	while(len<(n+m-1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) d[i]=a[i];
	for(int i=n;i<tot;i++) d[i]=0;
	for(int i=0;i<m;i++) e[i]=b[i];
	for(int i=m;i<tot;i++) e[i]=0;
	NTT(d,1); NTT(e,1);
	for(int i=0;i<tot;i++) c[i]=d[i]*e[i]%P;
	NTT(c,-1);
}
void DIFF(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i-1]=i*f[i]%P;
	g[n-1]=0;
}
void INTG(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i]=f[i-1]*qpow(i,P-2)%P;
	g[0]=0;
}
void LN(int f[],int g[],int n){
	static int df[maxn],inv_f[maxn],mul_res[maxn];
	for(int i=0;i<n;i++) tmp[i]=f[i];
	DIFF(f,df,n);
	INV(inv_f,tmp,n);
	MUL(df,inv_f,mul_res,n,n);
	INTG(mul_res,g,n);
}
void EXP(int g[],int f[],int n){
	if(n==1){
		g[0]=1;
		return;
	}
	EXP(g,f,(n+1)>>1);
	for(int i=0;i<n;i++) tmp_G[i]=g[i];
	LN(tmp_G,ln_G,n);
	for(int i=0;i<n;i++) tmp_G[i]=(f[i]-ln_G[i]+P)%P;
	tmp_G[0]=(tmp_G[0]+1)%P;
	MUL(g,tmp_G,g,n,n);
	for(int i=n;i<tot;i++) g[i]=0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=0;i<n;i++) cin>>fa[i],fa[i]%=P;
	LN(fa,fb,n);
	for(int i=0;i<n;i++) fa[i]=fb[i]*qpow(2,P-2)%P;
	EXP(fb,fa,n);
	for(int i=0;i<n;i++) cout<<fb[i]%P<<' ';
	return 0;
}
```
:::
# 多项式快速幂
和多项开根一样（可以理解为推广？），有如下式子：
$$
A(x)^k=\exp(k\ln(A(x)))
$$
值得注意的是，这道题 $1\le k\le10^{10^5}$，要先对 $k$ 取模再算。
:::success[Code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=1<<19;
const int P=998244353,G=3;
int n,k;
string K;
int fa[maxn],fb[maxn];
int c[maxn],d[maxn],e[maxn],tmp[maxn],tmp2[maxn];
int rev[maxn],bit,tot;
int ln_G[maxn],tmp_G[maxn];  
int qpow(int x,int k){
	int base=1;
	while(k){
		if(k&1) base=base*x%P;
		x=x*x%P;
		k>>=1;
	}
	return base%P;
}
const int Gi=qpow(G,P-2);
void NTT(int a[],int type){
	for(int i=0;i<tot;i++){
		if(i<rev[i]) swap(a[i],a[rev[i]]);
	}
	for(int mid=1;mid<tot;mid<<=1){
		int wi;
		if(type==1) wi=qpow(G,(P-1)/(mid<<1));
		else wi=qpow(Gi,(P-1)/(mid<<1));
		for(int i=0;i<tot;i+=mid*2){
			int wk=1;
			for(int j=0;j<mid;j++,wk=wk*wi%P){
				int x=a[i+j],y=wk*a[i+j+mid]%P;
				a[i+j]=(x+y)%P;
				a[i+j+mid]=(x-y+P)%P;
			}
		}
	}
	if(type==-1){
		int inv_n=qpow(tot,P-2);
		for(int i=0;i<tot;i++) a[i]=a[i]*inv_n%P;
	}
}
void INV(int b[],int a[],int n){
	if(n==1){
		b[0]=qpow(a[0],P-2);
		return;
	}
	INV(b,a,(n+1)>>1);
	int len=1;
	bit=0;
	while(len<(n<<1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) c[i]=a[i];
	for(int i=n;i<tot;i++) c[i]=0;
	for(int i=(n+1)/2;i<tot;i++) b[i]=0;
	NTT(b,1); NTT(c,1);
	for(int i=0;i<tot;i++) b[i]=(2-b[i]*c[i]%P+P)%P*b[i]%P;
	NTT(b,-1);
	for(int i=n;i<tot;i++) b[i]=0;
}
void MUL(int a[],int b[],int c[],int n,int m){
	int len=1;
	bit=0;
	while(len<(n+m-1)) len<<=1,bit++;
	tot=len;
	for(int i=0;i<tot;i++) rev[i]=(rev[i>>1]>>1)|((i&1)<<(bit-1));
	for(int i=0;i<n;i++) d[i]=a[i];
	for(int i=n;i<tot;i++) d[i]=0;
	for(int i=0;i<m;i++) e[i]=b[i];
	for(int i=m;i<tot;i++) e[i]=0;
	NTT(d,1); NTT(e,1);
	for(int i=0;i<tot;i++) c[i]=d[i]*e[i]%P;
	NTT(c,-1);
}
void DIFF(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i-1]=i*f[i]%P;
	g[n-1]=0;
}
void INTG(int f[],int g[],int n){
	for(int i=1;i<n;i++) g[i]=f[i-1]*qpow(i,P-2)%P;
	g[0]=0;
}
void LN(int f[],int g[],int n){
	static int df[maxn],inv_f[maxn],mul_res[maxn];
	for(int i=0;i<n;i++) tmp[i]=f[i];
	DIFF(f,df,n);
	INV(inv_f,tmp,n);
	MUL(df,inv_f,mul_res,n,n);
	INTG(mul_res,g,n);
}
void EXP(int g[],int f[],int n){
	if(n==1){
		g[0]=1;
		return;
	}
	EXP(g,f,(n+1)>>1);
	for(int i=0;i<n;i++) tmp_G[i]=g[i];
	LN(tmp_G,ln_G,n);
	for(int i=0;i<n;i++) tmp_G[i]=(f[i]-ln_G[i]+P)%P;
	tmp_G[0]=(tmp_G[0]+1)%P;
	MUL(g,tmp_G,g,n,n);
	for(int i=n;i<tot;i++) g[i]=0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>K;
	for(int i=0;i<(int)K.size();i++) k=(k*10+(K[i]-'0'))%P;
	for(int i=0;i<n;i++) cin>>fa[i],fa[i]%=P;
	LN(fa,fb,n);
	for(int i=0;i<n;i++) fa[i]=fb[i]*k%P;
	EXP(fb,fa,n);
	for(int i=0;i<n;i++) cout<<fb[i]%P<<' ';
	return 0;
}
```
:::
