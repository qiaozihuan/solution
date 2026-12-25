对于任意 $n$ 次多项式 $A(x)$，设 $A_r(x)=\displaystyle\sum_{i=0}^n[x^{n-i}]A(x)x^i$。

$\displaystyle A_r(x)=\sum_{i=0}^n[x^{n-i}]A(x)(\dfrac{1}{x})^{n-i}x^n=x^nA(\dfrac{1}{x})$

将 $\dfrac{1}{x}$ 代入题目中式子：

$$\begin{aligned}
F(\dfrac{1}{x})&=Q(\dfrac{1}{x})\times G(\dfrac{1}{x})+R(\dfrac{1}{x})\\
\\
x^n\times F(\dfrac{1}{x})&=x^n\times Q(\dfrac{1}{x})\times G(\dfrac{1}{x})+x^n\times R(\dfrac{1}{x})\\
\\
x^nF(\dfrac{1}{x})&=x^{n-m} Q(\dfrac{1}{x})\times x^mG(\dfrac{1}{x})+x^{n-m+1}\times x^{m-1}R(\dfrac{1}{x})\\
\\
F_r(x)&= Q_r(x)\times G_r(x)+x^{n-m+1}R_r(x)\\
\\
F_r(x)&\equiv Q_r(x)\times G_r(x)\pmod {x^{n-m+1}}\\
\\
Q_r(x)&\equiv F_r(x)\times G_r^{-1}(x)\pmod {x^{n-m+1}}\\
\\
\end{aligned}$$

直接套板子计算 $Q_r(x)$ ，翻转即为 $Q(x)$，$R(x)=F(x)-Q(x)\times G(x)$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
#define clr(f,n) memset(f,0,sizeof(int)*(n))
#define cpy(f,g,n) memcpy(f,g,sizeof(int)*(n))
using namespace std;
const int siz=1<<18;char buf[siz],*p1=buf,*p2=buf,obuf[siz],*p3=obuf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,siz,stdin),p1==p2)?EOF:*p1++
#define putchar(x) (p3-obuf<siz)?(*p3++=x):(fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=x)
int read(){
	int a=0,f=1;char ch=getchar();
	while(!((ch>='0'&&ch<='9')||ch=='-')) ch=getchar();
	if(ch=='-') f=-1,ch=getchar();
	while(ch>='0'&&ch<='9') a=(a<<3)+(a<<1)+(ch^'0'),ch=getchar();
	a*=f;return a;
} 
void write(int a){
	if(a<0){putchar('-'),a=-a;}
	if(a>9) write(a/10); 
	putchar(a%10+'0');
}
const int MAXN=1e6+10,P=998244353,G=3,Gi=332748118;
int l,r[MAXN],inv[MAXN],sav[MAXN<<1];
int qpow(int a,int b=P-2){
	if(a==1) return 1;
	if(a==-1) return b&1?-1:1; 
	int ans=1;a%=P;
	while(b){if(b&1) ans=ans*a%P;a=a*a%P;b>>=1;}
	return ans;
}
void tpre(int lim){for(int i=0;i<lim;i++) r[i]=(r[i>>1]>>1)|((i&1)?lim>>1:0);}
void px(int *A,int *B,int n){for(int i=0;i<n;i++) A[i]=A[i]*B[i]%P;} 
void NTT(int *A,int lim,int type){
	tpre(lim);
	static ull f[MAXN<<1],w[MAXN<<1];w[0]=1;
	for(int i=0;i<lim;i++) f[i]=((P<<5)+A[r[i]])%P;
	for(int mid=1;mid<lim;mid<<=1){
		ull Wn=qpow(type==1?G:Gi,(P-1)/(mid+mid));
		for(int i=1;i<mid;i++)w[i]=w[i-1]*Wn%P;
		for(int j=0;j<lim;j+=mid+mid){
			for(int k=0;k<mid;k++){
				int x=w[k]*f[j|mid|k]%P;
				f[j|mid|k]=f[j|k]+P-x;
				f[j|k]+=x;
			}   
		}if(mid==(1<<10)){for(int i=0;i<lim;i++) f[i]%=P;}
	}if(type==-1){
		ull inv=qpow(lim);
		for(int i=0;i<lim;i++) A[i]=f[i]%P*inv%P;
	}else for(int i=0;i<lim;i++) A[i]=f[i]%P;
}
void mul(int *A,int *B,int la,int lb){//乘法 
	int limit=1;while(limit<=la+la) limit<<=1;
	cpy(sav,B,lb);
    NTT(A,limit,1);NTT(sav,limit,1);
    px(A,sav,limit);NTT(A,limit,-1);
    clr(A+lb,limit-lb);clr(sav,limit);
} 
void invp(int *A,int lim){//逆元 
	int n=1;while(n<lim) n<<=1;
	static int w[MAXN<<1],r[MAXN<<1];
	w[0]=qpow(A[0]);
	for (int ln=2;ln<=n;ln<<=1){
		for(int i=0;i<(ln>>1);i++) r[i]=w[i];
		cpy(sav,A,ln);NTT(sav,ln,1);NTT(r,ln,1);px(r,sav,ln);
		NTT(r,ln,-1);clr(r,ln>>1);cpy(sav,w,ln);NTT(sav,ln,1);
	    NTT(r,ln,1);px(r,sav,ln);NTT(r,ln,-1);
	    for(int i=ln>>1;i<ln;i++) w[i]=(w[i]*2-r[i]+P)%P;
	}cpy(A,w,lim);clr(sav,n);clr(w,n);clr(r,n);
}
void rev(int *A,int lim){
    cpy(sav,A,lim);
    for (int i=0;i<lim;i++) A[i]=sav[lim-i-1];
    clr(sav,lim);
}
void mof(int *A,int *B,int n,int m){
	static int q[MAXN<<1],t[MAXN<<1]; 
	int l=n-m+1;
	rev(B,m);cpy(q,B,l);rev(B,m);
	rev(A,n);cpy(t,A,l);rev(A,n);
	invp(q,l);mul(q,t,l,l);rev(q,l);
	mul(B,q,n,n);
	for(int i=0;i<m-1;i++) B[i]=(A[i]-B[i]+P)%P;
	clr(B+m-1,l);cpy(A,q,l);clr(A+l,n-l); 
}//A<-A/B,B<-A%B.
int n,m,a[MAXN],b[MAXN];
signed main(){
    n=read()+1;m=read()+1; 
    for(int i=0;i<n;i++) a[i]=read();
    for(int i=0;i<m;i++) b[i]=read();
	mof(a,b,n,m);
    for(int i=0;i<n-m+1;i++){write(a[i]);putchar(' ');} 
    putchar('\n');
    for(int i=0;i<m-1;i++){write(b[i]);putchar(' ');} 
    fwrite(obuf,p3-obuf,1,stdout);
    return 0;
}
```
