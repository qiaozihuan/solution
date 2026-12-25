我，蛋又来写题解了。

我们尝试枚举 $y=\lfloor \dfrac{x^2}{n} \rfloor$ 的值来化式子。

$$\sum_{x=1}^n \lfloor \dfrac{x^2}{n} \rfloor=\sum_{y=1}^n y(\lceil \sqrt{(y+1)n}\rceil-\lceil \sqrt{yn}\rceil)=n\lceil \sqrt{(n+1)n}\rceil -\sum_{y=1}^n\lceil\sqrt{yn}\rceil$$

然后总的和式就是 $n\lceil \sqrt{(n+1)n}\rceil+\sum_{x=1}^n(\lfloor\sqrt{yn}\rfloor-\lceil\sqrt{yn}\rceil)$。

因为 $(n+1)n$ 一定不是平方数所以 $n\lceil \sqrt{(n+1)n}\rceil=n\lfloor \sqrt{(n+1)n}\rfloor+n$。

然后易证如果 $yn$ 是平方数，$\lfloor\sqrt{yn}\rfloor-\lceil\sqrt{yn}\rceil=0$，否则此式为 $-1$，然后我们可以继续推。

$$n\lceil \sqrt{(n+1)n}\rceil+\sum_{x=1}^n(\lfloor\sqrt{yn}\rfloor-\lceil\sqrt{yn}\rceil)=n\lfloor \sqrt{(n+1)n}\rfloor+n-\sum_{x=1}^n [xn\not=k^2]=n\lfloor \sqrt{(n+1)n}\rfloor + \sum_{x=1}^n [xn=k^2]$$

考虑如何求 $\sum_{x=1}^n [xn=k^2]$。

可以尝试求 $>n$ 的是 $n$ 的倍数的最小的完全平方数 $t$，然后 $\lfloor \dfrac{n}{\sqrt{t}} \rfloor$ 是答案。

因为 $t$ 乘一个完全平方数小于等于 $n^2$ 的数的数量就为答案。

那那个完全平方数小于等于 $\dfrac{n^2}{t}$，于是答案为 $\lfloor \dfrac{n}{\sqrt{t}} \rfloor$。

尝试对 $n$ 质因数分解为 $p_1^{\alpha_1}p_2^{\alpha_2}\dots p_k^{\alpha_k}$，那么 $t$ 显然为 $n\prod_{i=1}^k p_i^{\alpha_i\bmod 2}$。

但是质因数分解是 $O(T\sqrt{n})$ 的，过不去啊。

到这里，有些人用起了 Pollard-Rho 算法，而我直接开卡。

分解质因数函数开头直接用 Fermat 素性测验乱验几次特判质数，再特判完全平方数。

接着，你瞪半个小时可以瞪出来如果一个数排去所有小于 $x^{\frac{1}{3}}$ 的因子后值为 $x$。如果 $x$ 不为完全平方数，剩下的因子的 $\alpha_i$ 必为 $1$。

这个易证吧，因为大于 $x^{\frac{1}{3}}$ 的因子最多只有俩，所以只能要么构成完全平方数，要么 $\alpha_i$ 必为 $1$。

然后极小极小常数的 $O(Tn^{\frac{1}{3}})$ 可以卡过（可能是因为主要是开头的时候排除了质数和完全平方数）。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
inline __int128 read(){
	__int128 x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	return x*f;
}
inline void write(__int128 x){
	if(x<0){
		putchar('-');
		write(-x);
		return;
	}
	if(x<10){
		putchar(x%10+'0');
		return;
	}
	write(x/10);
	putchar((x%10)^48);
}
__int128 n;
const int mod=1e9+7;
inline __int128 power(__int128 x,__int128 y,__int128 m){
	if(y==0) return 1;
	__int128 tot=power(x,y>>1,m);
	if(y&1) return tot*tot%m*x%m;
	else return tot*tot%m;
}
inline bool isprime(__int128 x){
	for(int i=1;i<=10;i++){
		__int128 t=rand()+8;
		if(t%x==0) continue;
		if(power(t,x-1,x)!=1) return 0;
	}
	return 1;
}
inline int divddd(int x){
	if(isprime(x)) return 1;
	if((int)(sqrtl(x))*(int)(sqrtl(x))==x) return x;
	int y=1,n=x;
	for(int i=2;i*i<=x;i++){
		if(i*i*i>x){
			if((int)(sqrtl(x))*(int)(sqrtl(x))==x) return n/y;
			else return n/x/y;
		}
		if(x%i==0){
			int cnt=0;
			while(x%i==0) cnt++,x/=i;
			if(cnt&1) y*=i;
		}
	}
	if(x!=1) y*=x;
	return n/y;
}
inline void solve(){
	n=read();
	int t=sqrtl(n*n+n),p=sqrtl(divddd(n));
	t%=mod,n%=mod,p%=mod;
	cout<<(long long)((n*t%mod+p)%mod)<<"\n";
}
signed main() {
	srand(time(0));
	int t=read();
	while(t--) solve();
	return 0;
}
```
