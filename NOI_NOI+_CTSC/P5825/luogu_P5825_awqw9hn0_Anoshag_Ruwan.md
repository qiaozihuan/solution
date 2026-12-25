欧拉数模板题。~~尽管看这题时不知道什么是欧拉数~~

设答案为 $f(n,k)$。一个有 $x$ 个升高的排列可以拆成 $x+1$ 个单调递减连续段，于是想到将 $1$~$n$ 的自然数划分为 $k$ 个非空集合，每个集合内部降序排序再以任意顺序拼接，方案数为 $\begin{Bmatrix}n\\k\end{Bmatrix}k!$，当然，这样产生的排列升高一定是拼接处，但并不是每个拼接处都会产生升高，枚举升高个数和非升高拼接处位置，则有 $\begin{Bmatrix}n\\k\end{Bmatrix}k!=\sum\limits_{i<k}f(n,i)\tbinom{n-1-i}{k-1-i}$。

由于答案显然是对称的，将 $i$ 替换为 $n-1-i$ 则有$\begin{Bmatrix}n\\k\end{Bmatrix}k!=\sum\limits_{i \geq 0}f(n,i)\tbinom{i}{n-k}$。

这个形式就可以考虑二项式反演了，令 $g(k)=\begin{Bmatrix}n\\n-k\end{Bmatrix}(n-k)!$，则 $g(k)=\sum\limits_{i \geq k}f(n,i)\tbinom{i}{k}$，反演得 $f(n,k)=\sum\limits_{i \geq k}(-1)^{i-k}g(i)\tbinom{i}{k}$，先卷积处理第二类斯特林数，然后使用减法卷积（将其中一个数列翻转再卷积）即可。

想证明欧拉数经典表达式 $n^m=\sum\limits_{i \geq 0}f(m,i)\tbinom{n+i}{m}$ 也不难，将开始的式子直接代入$\sum\limits_{i \geq 0}\binom{n}{i}\begin{Bmatrix}n\\i\end{Bmatrix}i!$ 则有 $n^m=\sum\limits_{i \geq 0}\binom{n}{i}\sum\limits_{j<i}f(m,j)\tbinom{m-1-j}{i-1-j}$。

$n^m=\sum\limits_{i \geq 0}f(m,i)\sum\limits_{j>i}\tbinom{n}{j}\tbinom{m-1-i}{m-j}$，后面是范德蒙德卷积的形式。

关键是切入的组合意义，推式子难度挺简单的。

```cpp
#include<cstdio>
#include<algorithm>
#include<cmath>
#include<cstring>
using namespace std;
long long frc[200011],k1,inv[200011],p=998244353,q[600011],r[600011],a[600011],b[600011];
inline long long add(long long x,long long y){return x+y>=p?x+y-p:x+y;}
inline long long ksm(long long x,long long y){
	long long k=1,l=x;
	while(y){if(y&1)k=k*l%p;l=l*l%p,y>>=1;}
	return k;
}
inline void bter(){
	for(int i=0;i<k1;i++)r[i]=(r[i>>1]>>1)|(i&1?k1>>1:0);}
inline void bz(long long *f){
	for(int i=0,k=ksm(k1,p-2);i<k1;i++)
		f[i]=f[i]*k%p;
}
inline void ntt(long long *f,bool m){
	long long i,j,k,l,h;
	for(i=0;i<k1;i++)
		if(i<r[i])swap(f[i],f[r[i]]);
	for(i=1;i<k1;i<<=1){
		l=ksm(m?3:332748118,(p-1)/(i<<1));
		for(j=q[0]=1;j<i;j++)q[j]=q[j-1]*l%p;
		for(j=0;j<k1;j+=i<<1)
			for(h=j;h<j+i;h++)
				k=q[h-j]*f[h+i]%p,f[h+i]=add(f[h],p-k),f[h]=add(f[h],k);}
}
int main()
{
	long long i,j,k,m,n;scanf("%lld",&n);
	for(i=frc[0]=1;i<=n;i++)
		frc[i]=frc[i-1]*i%p;
	for(i=n,inv[i]=ksm(frc[i],p-2);i;i--)
		inv[i-1]=inv[i]*i%p;
	for(k1=1;k1<=n<<1;k1<<=1);
	for(i=0;i<=n;i++)
		a[i]=i&1?p-inv[i]:inv[i],b[i]=ksm(i,n)*inv[i]%p;
	bter();ntt(a,1);ntt(b,1);
	for(i=0;i<k1;i++)
		a[i]=a[i]*b[i]%p;
	ntt(a,0);bz(a);//第二类斯特林数 
	for(i=0;i<k1;i++)
		b[i]=i<=n?a[n-i]*frc[i]%p*frc[n-i]%p:0;
	memset(a,0,sizeof(a));
	for(i=0;i<=n;i++)
		a[n-i]=i&1?p-inv[i]:inv[i];
	ntt(a,1);ntt(b,1);
	for(i=0;i<k1;i++)
		a[i]=a[i]*b[i]%p;
	ntt(a,0);bz(a);
	for(i=n;i<=n<<1;i++)
		printf("%lld ",a[i]*inv[i-n]%p);
	printf("\n");
	return 0;
}
```
