~~鸡你太美~~

设$f(x)$为钦定$x$组鸡你太美的方案数，$g(x)$为恰好存在$x$组鸡你太美的方案数，容易得到：

$$f(x)=\sum_{i=x}\dbinom{i}{x}g(i)$$

二项式反演后得到：

$$g(x)=\sum_{i=x}(-1)^{i-x}\dbinom{i}{x}f(i)$$

我们最后求的就是$g(0)$，接下来我们考虑求$f(x)$

注意到各个鸡你太美并不重叠，所以只钦定$x$组鸡你太美的方案数可以这样计算：将每个鸡你太美组缩成一个人，这样还剩下$n-3x$个人，再在其中选择$x$个，即：$\dbinom{n-3x}{x}$

后面的计算是一个可重集排列数，可以使用$\text{EGF}$构造+$\text{NTT}$卷积完成，如果我们设有$x$组鸡你太美时可重集排列数为$A_x$，你们都想看的最终答案是：

$$g(x)=\sum_{i=x}(-1)^{i-x}\dbinom{i}{x}A_x\dbinom{n-3x}{x}$$

$A_x$的计算是$nlogn$的，因此这样做最终复杂度是$n^2logn$，可以通过这个题
```
#include<iostream>
#include<cstdio>
#include<cstring>
#include<cmath>
#include<algorithm>
#include<queue>
#define db double
#define INF 2147483647
#define LLINF 9223372036854775807
#define LL long long
using namespace std;
int inline read(){
    int num=0,neg=1;char c=getchar();
    while(!isdigit(c)){if(c=='-')neg=-1;c=getchar();}
    while(isdigit(c)){num=(num<<3)+(num<<1)+c-'0';c=getchar();}
    return num*neg;
}
const int maxn=10010,mod=998244353,G=3;
int invG,n,a,b,c,d,ans,R[maxn],len,x;
int ksm(int x,int y){
	int ans=1;while(y){if(y&1)ans=1ll*ans*x%mod;x=1ll*x*x%mod;y>>=1;}return ans;
}
void NTT(int *A,int flag){
    for(int i=0;i<x;i++)if(i<R[i])swap(A[i],A[R[i]]);
    for(int mid=1;mid<x;mid<<=1){
        int g;if(flag)g=ksm(G,(mod-1)/(mid<<1));
        else g=ksm(invG,(mod-1)/(mid<<1));
        for(int j=0;j<x;j+=(mid<<1)){
            int sum=1;
            for(int k=0;k<mid;k++){
                int A1=A[j+k],A2=1ll*sum*A[j+k+mid]%mod;
                A[j+k]=(A1+A2)%mod;A[j+k+mid]=((A1-A2)%mod+mod)%mod;sum=1ll*sum*g%mod;
            }
        }
    }
    if(!flag){
        int X=ksm(x,mod-2);
        for(int i=0;i<x;i++)A[i]=1ll*A[i]*X%mod;
    }
}
void polymul(int *a,int *b,int n,int m){
    x=1;len=0;while(n+m>=x)x<<=1,len++;
    for(int i=0;i<x;i++)R[i]=(R[i>>1]>>1)|((i&1)<<len-1);
    NTT(a,1);NTT(b,1);for(int i=0;i<=x;i++)a[i]=1ll*a[i]*b[i]%mod;NTT(a,0);
}
int fac[maxn],inv[maxn],facinv[maxn];
int A[maxn],B[maxn],C[maxn],D[maxn],num[maxn];
int calc(int x,int y){
	return 1ll*fac[x]*facinv[y]%mod*facinv[x-y]%mod;
}
int solve(int a,int b,int c,int d,int x){
	memset(A,0,sizeof(A));memset(B,0,sizeof(B));
	memset(C,0,sizeof(C));memset(D,0,sizeof(D));
	for(int i=0;i<=a;i++)A[i]=num[i];
	for(int i=0;i<=b;i++)B[i]=num[i];
	for(int i=0;i<=c;i++)C[i]=num[i];
	for(int i=0;i<=d;i++)D[i]=num[i];
	polymul(A,B,a,b);polymul(A,C,a+b,c);polymul(A,D,a+b+c,d);
	return 1ll*A[n-4*x]*fac[n-4*x]%mod*calc(n-3*x,x)%mod;
}
int main()
{
	n=read();a=read();b=read();c=read();d=read();invG=ksm(G,mod-2);
	fac[1]=fac[0]=inv[1]=facinv[1]=facinv[0]=1;
	for(int i=2;i<=n;i++){
		fac[i]=1ll*fac[i-1]*i%mod;
		inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
		facinv[i]=1ll*facinv[i-1]*inv[i]%mod;
	}for(int i=0;i<=n;i++)num[i]=facinv[i];int tot=0;
	while(a>=0&&b>=0&&c>=0&&d>=0){
		int sum=solve(a,b,c,d,tot);
		if(tot&1)ans=(ans-sum+mod)%mod;else ans=(ans+sum)%mod;
		a--;b--;c--;d--;++tot;
	}printf("%d",ans);return 0;
}
```
