若 $A(0)\ne 0$，则 $A(x)^k\equiv A(0)^k(\dfrac{A(x)}{A(0)})^k\equiv A(0)^k e^{\normalsize k\ln\frac{A(x)}{A(0)}}\pmod {x^{n+1}}$。

若 $\forall i\in[0,t),[x^i]A(x)=0(t>0)$，则 $A(x)^k\equiv(\dfrac{A(x)}{x^t})^kx^{tk}\pmod {x^{n+1}}$，先将 $A(x)$ 左移 $t$ 位，按 $A(0)\ne 0$ 时的方法计算后再右移 $tk$ 位即可。若 $tk>n$，直接全部赋值为 $0$。

但是此题中 $k$ 的范围过大，需要取模。令 $P=998244353$

$A(x)^k\equiv A(0)^k e^{\normalsize k\ln\frac{A(x)}{A(0)}}\equiv A(0)^{k\bmod (P-1)} e^{(k\bmod P)\normalsize\ln \frac{A(x)}{A(0)}}\pmod P$

注意：

1. 读入时要同时记录模 $P$ 和模 $P-1$ 下的值。
2. “若 $tk>n$，直接全部赋值为 $0$”中的 $k$ 不能取模。判断方法是：若 $t>0,\log_{10}k>5$，则 $tk>10^5\ge n$；若 $\log_{10}k\le5$，则 $k=k \bmod P$，可以直接判断。

### 代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define clr(f,n) memset(f,0,sizeof(int)*(n))
#define cpy(f,g,n) memcpy(f,g,sizeof(int)*(n))
#define bceil(n) (1<<(__lg(n-1)+1))
using namespace std;
int read(){
	int a=0;char ch=getchar();
	while(ch<'0'||ch>'9') ch=getchar();
	while(ch>='0'&&ch<='9') a=(a<<3)+(a<<1)+(ch^'0'),ch=getchar();
	return a;
} 
void write(int a){
	if(a>9) write(a/10); 
	putchar(a%10+'0');
}
const int MAXN=1e6+10,P=998244353,G=3,Gi=332748118;
int l,r[MAXN],inv[MAXN],sav[MAXN<<1];
ll qpow(ll a,ll b=P-2){
	if(a==1) return 1;
	ll ans=1;
	while(b){if(b&1) ans=ans*a%P;a=a*a%P;b>>=1;}
	return ans;
}
void tpre(int lim){
    if(l==lim) return;l=lim;
    for(int i=0;i<lim;i++) r[i]=(r[i>>1]>>1)|((i&1)?lim>>1:0);
}
void px(int *A,int *B,int n){for(int i=0;i<n;i++) A[i]=1ll*A[i]*B[i]%P;} 
void NTT(int *A,int lim,int type){
	tpre(lim);
	static ull f[MAXN<<1],w[MAXN];w[0]=1;
	for(int i=0;i<lim;i++) f[i]=(((ll)P<<5)+A[r[i]])%P;
	for(int mid=1;mid<lim;mid<<=1){
		ull Wn=qpow(type+1?G:Gi,(P-1)/(mid+mid));
		for(int i=1;i<mid;i++)w[i]=w[i-1]*Wn%P;
		for(int j=0;j<lim;j+=mid+mid){
			for(int k=0;k<mid;k++){
				int x=w[k]*f[j|mid|k]%P;
				f[j|mid|k]=f[j|k]+P-x;
				f[j|k]+=x;
			}   
		}if(mid==(1<<10)){for(int i=0;i<lim;i++) f[i]%=P;}
	}if(type-1){
		ull inv=qpow(lim);
		for(int i=0;i<lim;i++) A[i]=f[i]%P*inv%P;
	}else for(int i=0;i<lim;i++) A[i]=f[i]%P;
}
void mul(int *A,int *B,int la,int lb){//乘法 
	int lim=bceil(la+la);
	cpy(sav,B,lim);clr(sav+la,lim-la);
    NTT(A,lim,1);NTT(sav,lim,1);
    px(A,sav,lim);NTT(A,lim,-1);
    clr(A+lb,lim-lb);clr(sav,lim);
} 
void invp(int *A,int lim){//逆元 
	int n=bceil(lim);
	static int w[MAXN<<1],r[MAXN<<1];
	w[0]=qpow(A[0]);
	for (int ln=2;ln<=n;ln<<=1){
		for(int i=0;i<(ln>>1);i++) r[i]=w[i];
		cpy(sav,A,ln);NTT(sav,ln,1);NTT(r,ln,1);px(r,sav,ln);
		NTT(r,ln,-1);clr(r,ln>>1);cpy(sav,w,ln);NTT(sav,ln,1);
	    NTT(r,ln,1);px(r,sav,ln);NTT(r,ln,-1);
	    for(int i=ln>>1;i<ln;i++) w[i]=(w[i]*2ll-r[i]+P)%P;
	}cpy(A,w,lim);clr(sav,n);clr(w,n);clr(r,n);
}
void dao(int *A,int lim){//导数 
	for(int i=1;i<lim;i++) A[i-1]=1ll*A[i]*i%P;
	A[lim-1]=0;
}
void inv_init(int lim){
	inv[1]=1;
	for(int i=2;i<=lim;i++) inv[i]=1ll*inv[P%i]*(P-P/i)%P;
}
void jifen(int *A,int lim){//积分 
	for(int i=lim;i;i--) A[i]=1ll*A[i-1]*inv[i]%P;
	A[0]=0;
}
void lnp(int *A,int lim){//ln 
	static int w[MAXN<<1];
	cpy(w,A,lim);
	invp(w,lim);dao(A,lim);
	mul(A,w,lim,lim);
	jifen(A,lim-1);
	clr(w,lim);
}
void exp(int *A,int lim){//exp
	static int s[MAXN<<1],s2[MAXN<<1];
	int n=bceil(lim);
	s2[0]=1;
	for(int ln=2;ln<=n;ln<<=1){
		cpy(s,s2,ln>>1);lnp(s,ln);
		for(int i=0;i<ln;i++) s[i]=(A[i]-s[i]+P)%P;
		s[0]=(s[0]+1)%P;
		mul(s2,s,ln,ln);
	}cpy(A,s2,lim);clr(s,n);clr(s2,n);
}
void power(int *A,int lim,ll k,ll k_,ll len){
	int a,inv,t=0;
	while(A[t]==0) t++;a=qpow(A[t],k_);inv=qpow(A[t]);
	if(t!=0&&len>=6||t*k>lim){clr(A,lim);return;}
	for(int i=0;i+t<lim;i++) A[i]=1ll*A[i+t]*inv%P;
	lnp(A,lim);
	for(int i=0;i<lim;i++) A[i]=1ll*A[i]*k%P;
	exp(A,lim);
	for(int i=lim-1-t*k;i>=0;i--) A[i+t*k]=1ll*A[i]*a%P;
	clr(A,t*k);
}
int n,len,a[MAXN],b[MAXN];ll k,k_;
string str;
int main(){
    n=read();cin>>str;len=str.length();
    inv_init(n);
    for(int i=0;i<len;i++) k=((1ll*k*10%P)+str[i]-'0')%P;
    for(int i=0;i<len;i++) k_=((1ll*k_*10%(P-1))+str[i]-'0')%(P-1);
    for(int i=0;i<n;i++) a[i]=read();
    if(str=="0") clr(a,n),a[0]=1;
	else power(a,n,k,k_,len);
    for(int i=0;i<n;i++){write(a[i]);putchar(' ');} 
    return 0;
}
```
