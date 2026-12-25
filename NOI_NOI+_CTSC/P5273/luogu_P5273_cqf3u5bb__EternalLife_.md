## 普通版
#### [模板题](https://www.luogu.com.cn/problem/P5245)
和多项式开根普通版一样（可以理解为推广？），有如下式子：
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
## 加强版
#### [模板题](https://www.luogu.com.cn/problem/P5273)
由于多项式 ln 需保证常数项为 $1$，而此题不保证。

一个朴素的想法是算之前先除以一个 $A(0)$，输出时再乘上，则有
$$
A(x)^k=(\frac{A(x)}{A(0)})^k\times A(0)^k
$$
但万一 $A(0)=0$ 呢？

考虑找到第一个系数不为 $0$ 的项数，令这一项的次数为 $t$。然后把整个多项式降 $t$ 次，再做上述操作即可，最后再升 $t$ 次。则有
$$
A(x)^k = \left( \frac{A(x)}{a_t x^t} \right)^k \times x^{tk} a_t^k
$$
其中 $a_t$ 是 $x^t$ 的系数。

值得注意的是，$x^{tk}$ 中的 $k$ 不应取模，如果 $tk>n$，则输出全 $0$。而由费马小定理可得，$a_t^k$ 中的 $k$ 应对 $p-1$ 取模，其它的 $k$ 对 $p$ 取模。
:::success[Code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=1<<19;
const int P=998244353,G=3;
int n,k1,k2,k;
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
void move(int f[],int g[],int t){
	for(int i=0;i<n;i++){
		if(0<=i-t&&i-t<=n-1) g[i]=f[i-t];
	}
}
int t=-1;
int tmp_a[maxn];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>K;
	for(int i=0;i<n;i++){
		cin>>fa[i],fa[i]%=P;
		if(fa[i]&&t==-1) t=i;
	}
	if(t==-1){
		for(int i=0;i<n;i++) cout<<"0 ";
		return 0;
	}
	for(int i=0;i<(int)K.size();i++){
		k1=(k1*10+(K[i]-'0'))%P; k2=(k2*10+(K[i]-'0'))%(P-1);
	}
	for(int i=0;i<(int)K.size();i++){
		k=k*10+(K[i]-'0');
		if(k>1e9){
			k=-1; break;
		}
	}
	if((k==-1&&t)||k*t>=n){
		for(int i=0;i<n;i++) cout<<"0 ";
		return 0;
	}
	move(fa,tmp_a,-t);
	for(int i=0;i<n;i++) tmp_a[i]=tmp_a[i]*qpow(fa[t],P-2)%P;
	LN(tmp_a,fb,n-t);
	for(int i=0;i<n-t;i++) tmp_a[i]=fb[i]*k1%P;
	EXP(fb,tmp_a,n-t);
	for(int i=0;i<n;i++) fb[i]=fb[i]*qpow(fa[t],k2)%P;
	fill(tmp_a,tmp_a+k*t,0);
	move(fb,tmp_a,k*t);
	for(int i=0;i<n;i++) cout<<tmp_a[i]<<' ';
	return 0;
}
```
:::
时间复杂度 $O(n\log n)$。
