先来考虑 $p(a,b)$ 的性质。

首先能到达整个棋盘等价于能到达 $(0,1)$，那么我们设 $4$ 种移动状态（$(+a,+b),(+a,-b),(-a,+b),(-a,-b)$）次数分别为 $a_1,a_2,a_3,a_4$，那么有：

$$\begin{cases}a(a_1+a_2-(a_3+a_4))=0\\b(a_1+a_3-(a_2+a_4))=1\end{cases}$$

这个系数似乎观察不出什么规律，我们令 $x=a_1-a_4,y=a_2-a_3$，然后拆括号，化简有：

$$\begin{cases}a(x+y)=0\\b(x-y)=1\end{cases}$$

两边相加知：

$a(x+y)+b(x-y)=1$。

那么等价于 $ax+by=1$ 这个方程有**奇偶性相同的解**，那么首先就有 $\gcd(a,b)=1$。如何体现奇偶性呢，首先注意到 $x,y$ 显然不会同时为偶数，因此它们都是奇数，我们令 $x=2X+1,y=2Y+1$，那么有：$(2X+1)a+(2Y+1)b=2(Xa+Yb)+(a+b)=1$。这样就很清晰了，因为第一坨是偶数，所以第二坨一定是奇数。

那么问题就等价于 $f(n,n)=\sum\limits_{a=1}^n\sum\limits_{b=1}^n[\gcd(a,b)=1\land 2\nmid(a+b)]$。不妨假设 $a$ 为偶数，那么 $b$ 就是奇数，最终答案 $\div 2$ 即可，注意到 $\gcd(2n,2m+1)=\gcd(n,2m+1)$，那么有 $f(n,n)=\sum\limits_{a=1}^{\lfloor\frac{n}{2}\rfloor}\sum\limits_{b=1}^n[\gcd(a,b)\land 2\nmid b]$

首先有个非常简单的容斥：

$f(n,n)=\sum\limits_{a=1}^{\lfloor\frac{n}{2}\rfloor}\sum\limits_{b=1}^m[\gcd(a,b)=1]-\sum\limits_{a=1}^{\lfloor\frac{n}{2}\rfloor}\sum\limits_{b=1}^m[\gcd(a,b)=1\land 2\mid b]$

因为 $b$ 是偶数所以 $a$ 显然不是偶数，那么我们继续，令 $s(n,m)=\sum\limits_{a=1}^{n}\sum\limits_{b=1}^m[\gcd(a,b)=1]$，有：

$f(n,m)=s(\lfloor\dfrac{n}{2}\rfloor,m)-\sum\limits_{a=1}^{\lfloor\frac{n}{2}\rfloor}\sum\limits_{b=1}^m[\gcd(a,b)=1\land 2\nmid a\land 2\mid b]$

你会发现后边这一坨其实就是等价于 $f$ 的一个子问题，那么有：$f(n,m)=s(\lfloor\dfrac{n}{2}\rfloor,m)-f(m,\lfloor\dfrac{n}{2}\rfloor)$。

现在还剩下 $s$ 的求解，套用莫反知：

$$s(n,m)=\sum\limits_{i=1}^{n}\sum\limits_{j=1}^m[\gcd(i,j)=1]\\=\sum\limits_{i=1}^{n}\sum\limits_{j=1}^m\sum\limits_{d\mid \gcd(a,b)}\mu(d)$$

考虑枚举 $\gcd$，有：

$$s(n,m)=\sum\limits_{d=1}^{\min\{n,m\}}\mu(d)\lfloor\dfrac{n}{d}\rfloor\lfloor\dfrac{m}{d}\rfloor$$

整除分块即可，对于 $\mu(d)$ 的前缀和可以用杜教筛求解，具体的时间复杂度其实就是一个多次查询的杜教筛，应该是 $O(n^{\frac{2}{3}})$ 的。

```cpp
#include<bits/stdc++.h>
#define int unsigned long long
#define endl '\n'
using namespace std;
const int N=1e7+5,INF=1e7;
int T,n,prime[N],cnt,Smu[N];
bool flg[N];
unordered_map<int,int> mp_mu;
void Euler(int n){
	Smu[1]=1,flg[1]=1;
	for(int i=2;i<=n;++i){
		if(!flg[i]){
			Smu[i]=-1;
			prime[++cnt]=i;
		}
		for(int j=1;j<=cnt&&i*prime[j]<=n;++j){
			flg[i*prime[j]]=1;
			if(i%prime[j]==0){
				Smu[i*prime[j]]=0;
				break;
			}
			Smu[i*prime[j]]=-Smu[i];
		}
	}
	for(int i=2;i<=n;++i) Smu[i]+=Smu[i-1];
}
int Sum_mu(int n){
	if(n<=INF) return Smu[n];
	if(mp_mu.count(n)) return mp_mu[n];
	int ans=1;
	for(int l=2,r;l<=n;l=r+1){
		r=n/(n/l);
		ans-=(r-l+1)*Sum_mu(n/l);
	}
	return mp_mu[n]=ans;
}
int s(int n,int m){
	int ans=0;
	for(int l=1,r;l<=min(n,m);l=r+1){
		r=min(n/(n/l),m/(m/l));
		ans+=(Sum_mu(r)-Sum_mu(l-1))*(n/l)*(m/l);
	}
	return ans;
}
int f(int n,int m){
	if(n==1) return 0;
	if(m==1) return n/2;
	return s(n/2,m)-f(m,n/2);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	Euler(INF);
	cin>>T;
	while(T--){
		cin>>n;
		cout<<f(n,n)*2<<endl;
	}
	return 0;
}
```
