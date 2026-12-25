> 部分内容参考自《代数学引论》第一卷。

## 前置知识

定义**幂和** ${\bf p}_k(X_{1:n})=S(X_1^k)=\sum_i X_i^k$。

定义初等对称多项式 

$$s_k=\sum _{a_1<a_2<\dots<a_k}\prod_i X_{a_i}$$

根据对称多项式基本定理，任何对称多项式都可以被拆分为初等对称多项式的线性组合（保证权为次数时唯一）。幂和可以通过下面的公式展开为初等对称多项式。

**牛顿公式**：

若 $1\le k\le n$：
$$
{\bf p}_k-{\bf p}_{k-1}s_1+\dots +(-1)^{k-1}{\bf p}_1s_{k-1}+(-1)^kks_k=0
$$
若 $k>n$：
$$
{\bf p}_k-{\bf p}_{k-1}s_1+\dots +(-1)^{n-1}{\bf p}_{k-n+1}s_{n-1}+(-1)^n{\bf p}_{k-n}s_n=0
$$

证明：首先不难证明，对于 $k\ge n$，有：

$$
X_i^k-s_1X_i^{k-1}+\dots +(-1)^ns_nX^{k-n}_i=0
$$
对其求和得到 $k\ge n$ 时的公式。考虑 $k<n$：

进而考察齐次对称多项式 $f_{k,n}$：
$$
f_{k,n}=\sum_{i\ge 1} {\bf p}_is_{k-i}(-1)^{k-i}+(-1)^kks_k
$$
对 $n-k$ 归纳。$n=k$ 时已经证明成立。

依靠归纳假设，不难证明 $f_{k,n}(X_1,X_2,\dots ,X_{n-1},0)=0$。

故所以 $X_n\mid f_{k,n}$。根据对称性所以 $s_n\mid f_{k,n}$。而 $\deg f_{k,n}<\deg s_n$，故 $f_{k,n}=0$。证毕。

而根据韦达定理：

设

$$a_i=[X^{n-i}]\prod_{i=1}^n (X-X_i)$$

则

$$a_i=(-1)^is_i(X_{1:n})$$

那么对于 $k\in [1,n]\cap \mathbb Z$，有：

$$
{\bf p}_k+{\bf p}_{k-1}a_1+\dots +{\bf p}_1a_{k-1}+ka_k=0$$

## Solution

在本题中，希望求出幂和 ${\bf p}_k(c_{1:n}),k=1,2,\dots n$，则先可使用分治 NTT 求出

$$a_i=[X^{n-i}]\prod (X-c_i)$$

然后根据公式

$$\left(\sum_{k=1}^n {\bf p_k}x^k\right)\left(\sum_{i=0}^n a_ix^i\right)\bmod x^{n+1}=-\sum_{i=0}^n ia_ix^i $$

通过多项式求逆得出答案。

```cpp
// Problem: P7431 [THUPC2017] 小 L 的计算题
// Platform: Luogu
// URL: https://www.luogu.com.cn/problem/P7431
// Memory Limit: 500 MB
// Time Limit: 3000 ms
// Author:British Union
// Long live UOB and koala
// 
// Powered by CP Editor (https://cpeditor.org)

#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=1e6+5,mod=998244353,g=3,ig=(mod+1)/3;
int lim,L,r[maxn];
void predo(int n){
	lim=1,L=0;
	while(lim<=n)lim<<=1,L++;
	for(int i=1;i<lim;i++)r[i]=(r[i>>1]>>1)|((i&1)<<L-1);
}
#define Poly vector<int> 
int qp(int a,int b){
	if(b==0)return 1;
	int T=qp(a,b>>1);T=T*T%mod;
	if(b&1)return T*a%mod;
	return T;
}
int Ttt[maxn];
void ntt(Poly &a,int tp){
	for(int i=0;i<lim;i++)if(r[i]>i)swap(a[i],a[r[i]]);
	for(int mid=1;mid<lim;mid<<=1){
		int wn=qp(tp==1?g:ig,(mod-1)/(mid<<1));
		Ttt[0]=1;
		for(int i=1;i<mid;i++)Ttt[i]=Ttt[i-1]*wn%mod;
		for(int j=0;j<lim;j+=(mid<<1)){
			int W=1;
			for(int k=0;k<mid;k++,W=Ttt[k]){
				int x=a[j+k],y=a[j+k+mid]*W%mod;
				a[j+k]=(x+y)%mod,a[j+k+mid]=(x-y+mod)%mod;
			}
		}
	}
	if(tp==-1){
		int I=qp(lim,mod-2);
		for(int i=0;i<lim;i++)a[i]=a[i]*I%mod;
	}
}
Poly operator +(Poly a,Poly b){
	Poly c(max(a.size(),b.size()));
	for(int i=0;i<c.size();i++){
		c[i]=0;
		if(a.size()>i)c[i]+=a[i];
		if(b.size()>i)c[i]+=b[i];
		c[i]%=mod;
	}
	return c;
}
Poly operator -(Poly a,Poly b){
	Poly c(max(a.size(),b.size()));
	for(int i=0;i<c.size();i++){
		c[i]=0;
		if(a.size()>i)c[i]+=a[i];
		if(b.size()>i)c[i]-=b[i]-mod;
		c[i]%=mod;
	}
	return c;
}
Poly operator *(Poly a,Poly b){
	Poly A=a,B=b,c;
	predo(a.size()+b.size());
	A.resize(lim),B.resize(lim);c.resize(lim);
	ntt(A,1);ntt(B,1);
	for(int i=0;i<lim;i++)c[i]=A[i]*B[i]%mod;
	ntt(c,-1);
	c.resize(a.size()+b.size()-1);
	return c;
}
Poly inv(Poly &a,int len){
	if(len==1){
		Poly b(1);
		b[0]=qp(a[0],mod-2);
		return b;
	}
	Poly b=inv(a,(len+1)>>1),c(len);
	for(int i=0;i<len;i++)c[i]=a[i];
	predo(len*2-1);
	b.resize(lim),c.resize(lim);
	ntt(c,1);ntt(b,1);
	for(int i=0;i<lim;i++)b[i]=(2-b[i]*c[i]%mod+mod)%mod*b[i]%mod;
	ntt(b,-1);b.resize(len);
	return b;
}
Poly f[200005];
Poly solve(int l,int r){
	if(l==r)return f[l];
	int mid=l+r>>1;
	return solve(l,mid)*solve(mid+1,r);
}
inline int read(){
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
int n,T;
int pow1(int x){
	return x%2?mod-1:1;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	T=read();
	while(T--){
		n=read();
		for(int i=1;i<=n;i++){
			int a;a=read();
			f[i]={mod-a,1};
		}
		Poly F=solve(1,n),F2=F,H(n+1);
		for(int i=0;i<=n;i++)F[i]=F2[n-i],H[i]=mod-i*F2[n-i]%mod;
		Poly G=inv(F,n+1);
		G=G*H;
		int ans=0;
		for(int i=1;i<=n;i++)ans^=G[i];
		cout<<ans<<endl;
	}
	return 0;
}
```
