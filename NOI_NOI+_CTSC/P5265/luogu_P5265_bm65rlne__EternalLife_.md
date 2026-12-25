实用性为 $0$。
#### [模板题](https://www.luogu.com.cn/problem/P5265)
依旧求导，则有
$$
\arcsin(A(x))'=\frac{A'(x)}{\sqrt{1-A(x)^2}}\pmod{x^n}\\
\arctan(A(x))'=\frac{A'(x)}{1+A(x)^2}\pmod{x^n}
$$
多项式开根 + 乘法逆解决，最后积分回去即可。
:::success[Code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=1<<19;
const int P=998244353,G=3;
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
void SQRT(int f[],int g[],int n){
	LN(f,g,n);
	for(int i=0;i<n;i++) f[i]=g[i]*qpow(2,P-2)%P;
	EXP(g,f,n);
}
int f1[maxn],f2[maxn],f3[maxn];
void ASIN(int f[],int g[],int n){
	DIFF(f,f1,n);
	MUL(f,f,f2,n,n);
	for(int i=0;i<n;i++){
		if(i==0) f2[i]=(1-f2[i]+P)%P;
		else f2[i]=(-f2[i]+P)%P;
	}
	SQRT(f2,f3,n); INV(f2,f3,n);
	MUL(f1,f2,f3,n,n);
	INTG(f3,g,n);
}
void ATAN(int f[],int g[],int n){
	DIFF(f,f1,n);
	MUL(f,f,f2,n,n);
	f2[0]=(1+f2[0])%P;
	INV(f3,f2,2*n);
	MUL(f1,f3,f2,n,2*n);
	INTG(f2,g,n);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int n,type;
	cin>>n>>type;
	for(int i=0;i<n;i++) cin>>fa[i],fa[i]%=P;
	if(!type){
		ASIN(fa,fb,n);
		for(int i=0;i<n;i++) cout<<fb[i]%P<<' ';
	}
	else{
		ATAN(fa,fb,n);
		for(int i=0;i<n;i++) cout<<fb[i]%P<<' ';
	}
	return 0;
}
```
:::
然后来讲一下如何上面两个式子怎么来的。
:::info[$\arcsin$]
设 $y=\arcsin x$，则 $x=\sin y$，其中 $y\in[-\frac{\pi}{2},\frac{\pi}{2}]$。

两边对 $x$ 求导，则有
$$
1=\cos y\times y'
$$
那么
$$
y'=\frac{1}{\cos y}=\frac{1}{\sqrt{1-\sin^2 y}}=\frac{1}{\sqrt{1-x^2}}
$$
因此 
$$
\arcsin' x=\frac{1}{\sqrt{1-x^2}}
$$
而 $\arcsin(A(x))$ 是个复合函数，则
$$
\begin{aligned}
\arcsin(A(x))'&=\arcsin'(A(x))\times A(x)'\\
&=\frac{1}{\sqrt{1-A(x)^2}}\times A(x)'\\
&=\frac{A(x)'}{\sqrt{1-A(x)^2}}
\end{aligned}
$$
:::
:::info[$\arctan$]
设 $y=\arctan x$，则 $x=\tan y$，$y\in(-\frac{\pi}{2},\frac{\pi}{2})$。

两边对 $x$ 求导，则有
$$
1=\sec^2 y\times\frac{dy}{dx}
$$
由于 $\sec^2y=1+\tan^2y=1+x^2$，所以
$$
\frac{dy}{dx}=\frac{1}{1+x^2}
$$
因此
$$
\arctan' x=\frac{1}{1+x^2}
$$
而 $\arctan(A(x))$ 是个复合函数，则
$$
\begin{aligned}
\arctan(A(x))'&=\arctan'A(x)\times A(x)'\\
&=\frac{1}{1+A(x)^2}\times A(x)'\\
&=\frac{A(x)'}{1+A(x)^2}
\end{aligned}
$$
:::
