求 ${\mathrm{C}}_n^m \bmod{p}$，$p$ 不一定是质数。

首先有组合数公式：

$${\mathrm{C}}_n^m=\frac{n!}{(n-m)!m!}$$

但是在 $p$ 为合数时上面的方法遇到了困难：不一定有逆元。

这时可以先对 $p$ 质因数分解，得到若干形如 $P^Q$（$P$ 为质数）的数的乘积，显然这些数两两互质，因此对每一个求出 ${\mathrm{C}}_n^m$ 对它取模的结果，用 CRT 合并即可。现在问题转化为求出：
$${\mathrm{C}}_n^m \bmod{P^Q}=\frac{n!}{(n-m)!m!} \bmod{P^Q}$$

$P^Q$ 这个数满足不被 $P$ 整除的数就是跟它互质的数。所以我们可以把三个阶乘中的 $P$ 质因子全部取出单独处理，以 $n!$ 为例，也就是转换为如下形式：

$$n!=F(n)\times P^{G(n)}\ (\gcd(F(n),P)=1)$$

其中，$G(n)$，即 $n!$ 中的 $P$ 因子个数，求解方法是：将 $n$ 不断除以 $P$ 下取整，直到结果为 $0$，再将每次下取整的结果加起来。这样有 $i$ 个 $P$ 因子的数恰好贡献 $i$ 次。例如 $P=3$ 时 $G(10)=\lfloor \frac{10}{3}\rfloor+\lfloor \frac{10}{3^2}\rfloor=3+1=4$。

而 $F(i)$ 则是 $n!$ 去除所有 $P$ 因子的剩余部分，显然，所有不被 $P$ 整除的数会被原封不动的乘进 $F(i)$，但这些数太多了，不能暴力乘。由于只需要 $F(i) \bmod P^Q$ 的结果，而 $P^Q\leq p \leq 10^6$，可以以 $P^Q$ 为一周期，暴力计算其中一周期，其它周期乘积与它模 $P^Q$ 同余，未形成完整的周期的数暴力乘即可。

而被 $P$ 整除的数，也就是 $1\times P,\ 2\times P,\ \dots,\ \lfloor \frac{n}{P} \rfloor \times P$ 要先除掉所有 $P$ 因子才能乘进去，先将这些数都除以 $P$，得到 $1,2,\ \dots,\ \lfloor \frac{n}{P} \rfloor$。现在要求这些数去掉 $P$ 因子后的乘积，正是 $F(\lfloor \frac{n}{P} \rfloor)$。因此可以用递归求解 $F(n)$。

因为 $F(n)$ 不被 $P$ 整除，所以与 $P^Q$ 互质，一定有逆元，可用 exgcd 求。最终，组合数模 $P^Q$ 转化成如下形式：

$${\mathrm{C}}_n^m \bmod{P^Q}=\frac{n!}{(n-m)!m!}=\frac{F(n)}{F(n-m)F(m)}\times P^{G(n)-G(n-m)-G(m)} \bmod{P^Q}$$

**记得开 `__int128`。**

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N=1000005;
int n,m,mod,a[N],p[N],pq[N],c;
inline int fp(int x,int y,int m){
	int r=1;
	while(y){
		if(y&1)r=r*x%m;
		x=x*x%m;
		y>>=1;
	}
	return r;
}
int exgcd(int a,int b,int &x,int &y,int c){
	if(!b){
		x=c/a,y=0;
		return a;
	}
	int t=exgcd(b,a%b,y,x,c);
	y-=a/b*x;
	return t;
}
int F(int a,int p,int pq){
	if(!a) return 1;
	int x=F(a/p,p,pq);
	int y=1;
	for(int i=1;i<=pq;i++){
		if(i%p) y=(y*i)%pq;
	}
	y=fp(y,a/pq,pq);
	int z=1;
	for(int i=a/pq*pq+1;i<=a;i++){
		if(i%p) z=(__int128(1)*z*i)%pq; //此处须开__int128！！！ 
	}
	return (((x*y)%pq)*z)%pq;
}
inline int G(int x,int p){
	int r=0;
	while(x) r+=(x/=p);
	return r;
}
inline int cc(int n,int m,int p,int pq){
	int x=0,y=0;
	exgcd(F(n-m,p,pq)*F(m,p,pq)%pq,pq,x,y,1);
	int g=fp(p,G(n,p)-G(n-m,p)-G(m,p),pq);
	x=(x%pq+pq)%pq;
	return ((F(n,p,pq)*g)%pq*x)%pq;
}
inline int C(int n,int m){
	if(n<m) return 0;
	int r=0;
	for(int i=1;i<=c;i++){
		int k=mod/pq[i],x=0,y=0;
		exgcd(k,pq[i],x,y,1);
		x=(x%pq[i]+pq[i])%pq[i];
		(r+=((cc(n,m,p[i],pq[i])*k)%mod*x)%mod)%=mod;
	}
	return r;
}
inline void init(){
	int t=mod;
	for(int i=2;i*i<=t;i++){
		if(t%i==0){
			++c;
			p[c]=i;
			pq[c]=1;
			while(t%i==0){
				t/=i;
				pq[c]*=i;
			}
		}
	}
	if(t!=1){
		++c;
		p[c]=pq[c]=t;
	}
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m>>mod;
    init();
    cout<<C(n,m);
    return 0;
}
```
