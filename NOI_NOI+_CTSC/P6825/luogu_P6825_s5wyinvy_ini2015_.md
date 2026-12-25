好久没有写数论推式子了，随机写一个练练手。

直接开始推式子环节：
$$
\begin{aligned}
\sum_{i=1}^n\sum_{j=1}^n\gcd(i,j)^{i+j}&=\sum_{d=1}^n\sum_{i=1}^n\sum_{j=1}^n[\gcd(i,j)==d]d^{i+j}\\
&=\sum_{d=1}^n\sum_{i=1}^{\lfloor \frac n d \rfloor}\sum_{j=1}^{\lfloor \frac n d \rfloor}[\gcd(i,j)==1](d^d)^{i+j} \\
&=\sum_{d=1}^n\sum_{i=1}^{\lfloor \frac n d \rfloor}\sum_{j=1}^{\lfloor \frac n d \rfloor}(d^d)^{i+j}\sum_{k|i,k|j}\mu(k)\\
&=\sum_{k=1}^n\mu(k)\sum_{d=1}^n\sum_{i=1}^{\lfloor \frac n {dk} \rfloor}\sum_{j=1}^{\lfloor \frac n {dk} \rfloor}(d^{dk})^{i+j} \\
&=\sum_{k=1}^n\mu(k)\sum_{d=1}^{\lfloor \frac n k \rfloor}\bigg(\sum_{i=1}^{\lfloor \frac n {dk} \rfloor}(d^{dk})^i\bigg)^2

\end{aligned}
$$
枚举 $k,d$，是一个调和级数，总共枚举 $O(n\log n)$ 次，右边的求和其实是等比数列求和，直接求是 $O(n\log^2 n)$ 的。

发现我们的瓶颈在于快速幂，于是我们先枚举 $d$，然后 $d^{dk}$ 可以使用光速幂处理，逆元可以使用离线 $O(1)$ 逆元，然后这里有个 corner 就是说，你在 $p<n$ 的时候，你可能求的是 $0$ 的逆元，然后你求前缀积就会变成 $0$，这种情况要特判掉。

光速幂预处理 $n^{\frac 1 5}$ 内的幂次，可以做到时间复杂度 $O(n\log n+n^{\frac 6 5})$。

被卡常卡麻了，在这里贴一下完整代码。
```
#include<bits/stdc++.h>
#define ll long long 
using namespace std;
const int S=1<<23;
inline char gc() {
	static char buf[S],*p1=buf,*p2=buf;
	return (p1==p2&&(p2=(p1=buf)+fread(buf,1,S,stdin),p1==p2)?EOF:*p1++);
}
inline int read() {
	int a=0,b=0;char c=gc();
	while(c<'0'||c>'9')b^=(c=='-'),c=gc();
	while(c>='0'&&c<='9')a=a*10-48+c,c=gc();
	return b?-a:a;
}
const int N=1.5e6+5,inf=1e9+7;
int n,p,T;
bool flag[N];
int pri[N],mu[N],cnt;
inline ll fpow(ll a,ll b){
	ll res=1;
	for(;b;b>>=1,a=a*a%p)if(b&1)res=res*a%p;
	return res;
} 
void init(){
	mu[1]=1;
	for(register int i=2;i<=n;i++){
		if(!flag[i]){
			mu[i]=p-1;
			pri[++cnt]=i;
		}
		for(register int j=1;j<=cnt&&i*pri[j]<=n;j++){
			flag[i*pri[j]]=1;
			if(i%pri[j]==0){
				mu[i*pri[j]]=0;
				break;
			}
			mu[i*pri[j]]=p-mu[i];
		}
	}
}
ll iv[N],qr[N],pr[N];
inline void upd(int& x){if(x>=p)x-=p;}
const int B=18;
int chu[N],mo[N]; 
ll pw1[20],pw2[20],pw3[20],pw4[20],pw5[20];
inline void build(const int& w){
	pw1[0]=pw2[0]=pw3[0]=pw4[0]=pw5[0]=1;
	for(register int i=1;i<=B;i++)pw1[i]=pw1[i-1]*w%p;
	for(register int i=1;i<=B;i++)pw2[i]=pw2[i-1]*pw1[B]%p;
	for(register int i=1;i<=B;i++)pw3[i]=pw3[i-1]*pw2[B]%p;
	for(register int i=1;i<=B;i++)pw4[i]=pw4[i-1]*pw3[B]%p;
	for(register int i=1;i<=B;i++)pw5[i]=pw5[i-1]*pw4[B]%p;
}
inline ll qry(int x){
	const int v1=mo[x];
	x=chu[x-v1]; const int v2=mo[x];
	x=chu[x-v2]; const int v3=mo[x];
	x=chu[x-v3]; const int v4=mo[x];
	x=chu[x-v4]; const int v5=mo[x];
	return pw1[v1]*pw2[v2]%p*pw3[v3]%p*pw4[v4]%p*pw5[v5]%p;
}
void solve(){
	n=read(),p=read(); 
	init(); pr[0]=1;
	for(int i=0;i<N;i++)chu[i]=i/B,mo[i]=i%B;
	int ans=0;
	for(register int d=1;d<=n;d++){
		int w=fpow(d,d);
		build(w);
		qr[1]=w;
		for(register int k=2;k*d<=n;k++)qr[k]=qr[k-1]*w%p;
		for(register int k=1;k*d<=n;k++)qr[k]--;
		for(register int k=1;k*d<=n;k++)if(!qr[k])qr[k]=p+1;
		for(register int k=1;k*d<=n;k++)pr[k]=qr[k  ]*pr[k-1]%p;
		iv[n/d]=fpow(pr[n/d],p-2);
		for(register int k=n/d-1;k ;k--)iv[k]=iv[k+1]*qr[k+1]%p;
		for(register int k=1;k*d<=n;k++)iv[k]=iv[k  ]*pr[k-1]%p;
		for(register int k=1;k*d<=n;k++)if(qr[k]>p)iv[k]=0;
		for(register int k=1;k*d<=n;k++){
			ll W=n/d/k,nw=0;
			if(!iv[k])nw=W;
			else nw=(qry(k*W)-1)*iv[k]%p*(qr[k]+1)%p;
			upd(ans+=nw*nw%p*mu[k]%p);
		}
	}
	printf("%d\n",ans);
}
int main(){
	T=read();
	while(T--)solve();
	return 0;
}
//  Think twice,code once
```
