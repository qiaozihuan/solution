令

$$
f(n)=\sum_{i=1}^n \sum_{j=i+1}^n (i+j)^k
$$

不难发现 $f$ 是一个次数不超过 $(k+2)$ 的关于 $n$ 的多项式，所以可以拉格朗日插值。

最后答案是 $\frac{2f(n)}{n}$。

但是当 $n$ 是 $m$ 的倍数时发现 $n$ 没有逆元！！

仔细分析一下，$f(0)=0$，也就是说 $f$ 的常数项是 $0$。

那么，我们额外定义 $g(n)=\dfrac{f(n)}{n}$，发现 $g(n)$ 也是一个多项式，因为 $f$ 没有常数项，所以 $g(n)$ 不会出现什么 $\frac{1}{n}$ 这种东西。

于是对着 $g$ 拉格朗日插值，输出 $2g(n)$ 就好啦。

```cpp
#include <bits/stdc++.h>
#define int long long
#define FAST ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
using namespace std;
const int p = 998244353;

int fpm(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=(res*a)%p;
		a=(a*a)%p;
		b>>=1; 
	}
	return res;
}
int n,k;
/*
一共有 n^{n-2} 棵树
n^{n-2}*(n-1) / n/(n-1)
n^{n-3}*2
*/
int s[20000010];
int y[10000010];
int fac[10000010]; 

int La(int m,int n){
	if(m<=n)return y[m];
	//普通的拉格朗日插值 
	int res=0;
	s[n+1]=1;
	
	for(int j=n;j>=1;j--)s[j]=(s[j+1]*(m-j+p))%p;
	int A=1;
	
	for(int i=1;i<=n;i++){
		int B=fac[i-1]*fac[n-i]%p*((n-i)&1?p-1:1)%p;
		res=(res+A*s[i+1]%p*B%p*y[i])%p;
		A=(A*(m-i+p))%p;
	}
	return res;
}
int zhi[5000010];
bool vis[20000010];
int idx;

void solve(int m){
	s[0]=s[1]=1;
	for(int i=2;i<=m;i++){
		if(vis[i]==0){
			zhi[++idx]=i;
			s[i]=fpm(i,k);
		}
		for(int j=1;i*zhi[j]<=m;j++){
			s[i*zhi[j]]=s[i]*s[zhi[j]]%p;
			vis[i*zhi[j]]=1;
			if(i%zhi[j]==0)break;
		}
	}
}

signed main()
{
    string N;
    cin>>N>>k;
	if(N=="1")cout<<0;
	else if(N=="2")cout<<fpm(3,k);
	else{
        for(auto i : N)n=(n*10+i-'0')%p;
        if(n==0)n=p;
        
		int ans=0;
		solve(2*k+8);
		for(int i=1;i<=2*k+8;i++)s[i]=(s[i-1]+s[i])%p;
		
		fac[0]=fac[1]=1;
		for(int i=2;i<=k+4;i++)fac[i]=(fac[p%i]*(p-p/i))%p;//这个时候 fac 只是逆元 
		for(int i=1;i<=k+4;i++){
			y[i]=((s[i+i-1]-s[i]+p)+y[i-1])%p;
		}
		for(int i=1;i<=k+4;i++){
			y[i]=y[i]*fpm(i,p-2)%p;
		}
		for(int i=1;i<=k+4;i++)fac[i]=(fac[i-1]*fac[i])%p;//这个时候 fac 变成阶乘逆元了 
		cout<<La(n,k+4)*2%p;
	}
	return 0;
}
```
