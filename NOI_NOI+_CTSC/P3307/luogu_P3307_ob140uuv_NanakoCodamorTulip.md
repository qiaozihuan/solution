此题分三步，先解决珠子种类数，然后解决相邻问题，最后用 Burnside 引理解决本质不同的方案数。
## 珠子种类数
首先这题有个非常喵的特性，就是它的棱柱是 $3$，恰好可以通过从小到大枚举数来规避重复情况，若四棱柱往上，就必须祭出 Burnside 引理了。\
显然要计算如下式子：
$$\sum_{1\le i\le j\le k\le a}[\gcd(i,j,k)=1]$$
显然套莫反：
$$\sum_{d=1}^{a}\mu(d)\sum_{1\le i\le j\le k\le a}[d|\gcd(i,j,k)]$$
$\gcd$ 性质化简：
$$\sum_{d=1}^{a}\mu(d)\sum_{1\le i\le j\le k\le a}[d|i,j,k]$$
只有整除有贡献，不妨设 $i=di'，j=dj'，k=dk'$：
$$\sum_{d=1}^{a}\mu(d)\sum_{1\le di'\le dj'\le dk'\le a}1$$
令 $h=\lfloor\frac{a}{d}\rfloor$ 化简一下：
$$\sum_{d=1}^{a}\mu(d)\sum_{1\le i'\le j'\le k'\le h}1$$
考虑后面这一坨，就是在 $[1,h]$ 中可重地选择三个数。\
这个用插板法、容斥、构造双射都可以，这里介绍最简单的插板：\
在每个位置中间放隔板，再放入三个物品，这样共有 $h+2$ 个 位置，在 $h+2$ 个位置选三个放物品，其他位置放隔板，完美表达了所有放的情况，所以可以化简为：
$$\sum_{d=1}^{a}\mu(d)\binom{h+2}{3}=\sum_{d=1}^{a}\mu(d)\frac{h(h+1)(h+2)}{6}$$
先线性筛预处理 $\mu$ 的前缀和，然后根据 $h=\lfloor\frac{a}{d}\rfloor$ 整除分块算贡献即可 $O(a+T\sqrt a)$ 得出，不整除分块跑 $Ta$ 暴力因为 `__int128` 巨大常数会直接 TLE。
## 长为 $x$ 的环的个数（不要求本质不同）
设珠子有 $k$ 种，设答案为 $f(x)$，那么容易得出：
$$f(x)=f(x-1)(k-2)+f(x-2)(k-1)$$
插入一个不同的的和在两个相同的之间插一个都是可以的。\
常系数线性递推方程，直接套特征根求解的套路：
$$r^2=(k-2)r+k-1$$
解得：
$$r_1=k-1，r2=-1$$
构造通解形式：
$$f(x)=c_1(k-1)^{x}+c_2(-1)^{x}$$
带入初始条件：
$$f(1)=c_1(k-1)-c_2=0$$
$$f(2)=c_1(k-1)^2+c_2=k(k-1)$$
解得：
$$c_1=1，c_2=k-1$$
带入得：
$$f(x)=(k-1)^x+(k-1)(-1)^x$$
快速幂可以 $O(\log x)$ 求。\
这一步不会可以直接无脑上矩阵快速幂，复杂度一样的。
## 项链答案
显然套 Burnside 引理：\
群为 $(G=\{$平移 $i$ 位$|1\le i\le n\}，\times)$。\
被作用集合 $H$ 为非本质不同但不相同的（即不考虑循环同构）且相邻位置不相同的项链的集合。\
计算如下式子：
$$\frac{1}{n}\sum_{g\in G}|H^g|$$
对于每个群中元素计算不动点个数。\
经典结论：平移 $k$ 步同构，必有 $\frac{n}{\gcd(n,k)}$ 个循环，即 $\gcd(n,k)$ 长的循环节。\
那么只需要考虑一个循环节即可，发现就是 $f(\gcd(n,k))$。\
这里可能有的一个问题是，将环的公式直接套到了环上部分链的情况，思考一下，这样才是对的，因为环上的链也要求首尾不同，因为循环节的存在。
那么答案就是：
$$\frac{1}{n}\sum_{1\le k\le n} f(\gcd(n,k))$$
因为 $n\le 10^{14}$，所以还要做一些数论方面的优化。\
先把前面的常数去掉，然后考虑枚举 $\gcd$：
$$\sum_{d|n}f(d)\sum_{1\le k\le n}[\gcd(n,k)=d]$$
常见处理手段，此时有贡献的 $n,k$ 必然被 $d$ 整除：
$$\sum_{d|n}f(d)\sum_{1\le k\le n}[\gcd(\frac n d,\frac k d)=1]$$
令 $k'=\frac k d$：
$$\sum_{d|n}f(d)\sum_{1\le k'\le \frac n d}[\gcd(\frac n d,k')=1]$$
后者即 $[1,\frac n d]$ 内与 $\frac n d$ 互质的数的个数，即 $\varphi(\frac n d)$。
$$sum=\sum_{d|n}f(d)\varphi(\frac n d)$$
先质因数分解再 dfs 枚举质因子算 $\varphi$ 即可 $O(\sqrt n)$ 解决。
## 取模
本题取模问题发生在最后一步 $sum\times\frac{1}{n}$。\
在 $\bmod\ p=10^9+7$ 下，$n$ 可能为 $p$ 倍数导致没有逆元，办法是可以对 $p^2$ 取模。\
若 $p|n$，则 $sum \bmod p^2$ 一定被 $p$ 整除，则 $\frac{sum}n \bmod p=\frac{\frac{sum}p}{\frac n p}$，分母 $\le p$ 一定有逆元。\
若不整除的话，$sum，n$ 对 $p$ 取模直接求逆元即可。\
注意要开 `__int128`。
## 总结
本题考查线性递推、莫比乌斯反演、组合数学、欧拉函数、Burnside 定理，范围广而且都是一些经典的算法和变换，不失为一道好题。\
Logic checked by GPT5.6sol。
## Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int p=1e9+7,pp=p*p,N=1e7;
int qpow(int x,int y,const int mod){
	int res=1;
	while(y){
		if(y&1)res=(__int128)res*x%mod;
		x=(__int128)x*x%mod,y/=2;
	}
	return res;
}
signed pr[670000],mu[N+1],cnt;
bool np[N+1];
void Euler(){
	mu[1]=1;
	for(int i=2;i<=N;i++){
		if(!np[i]){
			pr[++cnt]=i;
			mu[i]=-1;
		}
		for(int j=1;j<=cnt&&i*pr[j]<=N;j++){
			np[i*pr[j]]=true;
			if(i%pr[j]==0)break;
			mu[i*pr[j]]=-mu[i];
		}
	}
	for(int i=1;i<=N;i++){
		mu[i]+=mu[i-1];
	}
}
int count(int a){
	int res=0;
	for(int l=1,r,h;l<=a;l=r+1){
		h=a/l,r=a/h;
		res=(res+(__int128)h*(h+1)*(h+2)/6%pp*((mu[r]-mu[l-1]+pp)%pp)%pp)%pp;
	}
	return res;
}
int calc(int m,int d){
	return ((__int128)qpow(m-1,d,pp)+((d&1)?1-m:m-1)+pp)%pp;
}
int fac[64],c[64],tot,ans;
void dfs(int x,int n,int phi,int&m){
	if(x==tot+1){
		ans=(ans+(__int128)phi*calc(m,n))%pp;
		return;
	}
	int curp=phi,curf=1;
	for(int i=0;i<=c[x];i++,curf*=fac[x]){
		dfs(x+1,n/curf,curp,m);
		if(i==0)curp*=fac[x]-1;
		else curp*=fac[x];
	}
}
int T,n,a;
signed main(){
	Euler();
	cin>>T;
	while(T--){
		cin>>n>>a;
		int m=count(a),r=n;
		tot=ans=0;
		for(int i=2;i*i<=r;i++){
			if(r%i!=0)continue;
			fac[++tot]=i;
			while(r%i==0){
				c[tot]++,r/=i;
			}
		}
		if(r>1)fac[++tot]=r,c[tot]=1;
		dfs(1,n,1,m);
		if(n%p==0){
			ans=(ans/p)*qpow(n/p,p-2,p)%p;
		}else{
			ans=ans%p*qpow(n%p,p-2,p)%p;
		}
		cout<<ans<<'\n';
		for(int i=1;i<=tot;i++){
			c[i]=0;
		}
	}
}
```
