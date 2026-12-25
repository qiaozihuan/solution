[题目传送门](https://www.luogu.com.cn/problem/P4345)
### P4345 [SHOI2015] 超能粒子炮·改=组合数+卢卡斯定理+数学思想

* 简述题意：给定 $n,k \le 10^{18}$，$p=2333$，求 $\sum_{i=0}^{k} C_n^i \bmod p$。

* 前置知识：组合数递推：$ C_m^n=C_{m-1}^n+C_{m-1}^{n-1} $。
  
* 参考代码（请注意边界）：

```cpp
void Getc(){
	c[0][0]=1;
	for(int i=1;i<p;i++) c[i][0]=1;
	for(int i=1;i<p;i++)
		for(int j=1;j<=i;j++)
			c[i][j]=(c[i-1][j]+c[i-1][j-1])%p;
}
```
* 前置知识：[卢卡斯定理](https://oi-wiki.org/math/number-theory/lucas/)：$ C_n^m \bmod p = C_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{m}{p} \rfloor} \times C_{n \bmod p}^{m \bmod p} \bmod p $。
  * 证明：设 $n=sp+q$，$m=tp+r$，其中 $0 \le q,r \le p-1$。
  * 构造多项式 $(1+x)^n=(1+x)^{sp+q}=((1+x)^p)^s\times (1+x)^q$。
  * $\because \forall 1\le i\le p-1$，$C_p^i \equiv 0 \pmod p$。
    
  * $\therefore (1+x)^p =1+C_p^1 x+\cdots+C_p^{p-1}x^{p-1}+x^p \equiv 1+x^p \pmod p$。
  * 因此有 $(1+x)^n\equiv (1+x^p)^s\times (1+x)^q=\sum_{i=0}^s C_s^ix^{ip}\times \sum_{i=0}^q C_q^i x^i$。
  * 比较等式两端 $x^{tp+r}$ 的系数，可得：
  *  $C_n^m=C_{sp+q}^{tp+r}\equiv C_s^t\times C_q^r=C_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{m}{p} \rfloor} \times C_{n \bmod p}^{m \bmod p} \pmod p$。
  *  即定理得证。
* 参考代码：
```cpp
ll lucas(ll n,ll m){
	if(!n) return 1; 
	if(n<m) return 0;
	if(n<p) return c[n][m];
	return lucas(n/p,m/p)*c[n%p][m%p]%p;
}
```
* 回到原题，考虑转化式子：
* 由卢卡斯定理可得，
      $\sum_{i=0}^kC_n^i \\$  
      $\equiv \sum_{i=0}^kC_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{i}{p} \rfloor} \times C_{n \bmod p}^{i \bmod p} \\$  
      $=\sum_{i=0}^{\lfloor \frac{k}{p} \rfloor-1}  C_{\lfloor \frac{n}{p} \rfloor}^i \times \sum_{j=0}^{p-1}  C_{n \bmod p}^j+C_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{k}{p} \rfloor} \times \sum_{j=0}^{k \bmod p} C_{n \bmod p}^j \pmod p$。
  
* 记 $f(n,k)=\sum_{i=0}^kC_n^i$。
* 则 $f(n,k)=f(\lfloor \frac{n}{p} \rfloor,\lfloor \frac{k}{p} \rfloor -1)\times f(n \bmod p,p-1)+C_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{k}{p} \rfloor}\times f(n \bmod p,k \bmod p)$。
* 时间复杂度 $O(p^2+T\log n)$。
* 参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int p=2333,N=p+5;
ll T,n,k,c[N][N],f[N][N];
void Getc(){
	c[0][0]=1;
	for(int i=1;i<p;i++) c[i][0]=1;
	for(int i=1;i<p;i++)
		for(int j=1;j<=i;j++)
			c[i][j]=(c[i-1][j]+c[i-1][j-1])%p;
}
ll lucas(ll n,ll m){
	if(!n) return 1; 
	if(n<m) return 0;
	if(n<p) return c[n][m];
	return lucas(n/p,m/p)*c[n%p][m%p]%p;
}
ll F(ll n,ll k){
	if(n==0||k==0) return 1;
	if(n<p&&k<p) return f[n][k];
	return (f[n%p][p-1]*F(n/p,k/p-1)%p+lucas(n/p,k/p)*f[n%p][k%p]%p)%p;
}
int main(){
	Getc();
	for(int i=0;i<p;i++) f[i][0]=1;
	for(int i=0;i<p;i++)
		for(int j=1;j<p;j++)
			f[i][j]=(f[i][j-1]+c[i][j])%p;
	cin>>T;
	while(T--){
		cin>>n>>k;
		cout<<(ll)(F(n,k))<<"\n";
	}
	return 0;
}

```
[Accepted。](https://www.luogu.com.cn/record/213268899)
