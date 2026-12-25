场上犯蠢没调出来选手简单写一下题解。

首先还是考虑拆位来做，且只考虑按位 and 这个子问题，那么问题就变成：

> 给定一个 `01` 序列 $a$，求其一个循环移位 $a'$，使得 $\sum_{i=0}^{m-1}a'_i b_i$ 最大（$m=2^n$），求这个最大值。 
> 
> 其中 $b_i= [\lfloor i/ 2^d \rfloor \bmod 2=1]$，即 $i$ 的二进制下第 $d$ 位是 $1$ 则 $b_i=1$。

直接求最大值并不好做，不妨对于所有循环移位，都求出这个式子的值。

这个式子和卷积有点类似，如果将序列 $a$ 翻转，那么其与 $b$ 卷积结果的 $m-1$ 位置就是不进行移位的结果。进一步，再将 $a$ 翻转后的序列复制一份，接在其后面再与 $b$ 计算卷积，然后提取结果的 $m,m+1,\cdots,2m-1$ 项即可。

如果直接用 FFT 来计算卷积，总复杂度为 $\Theta(m \log^2 m)$，想要优化就需要考虑序列 $b$ 的一些性质。
****
比如 $d=2$ 时，序列 $b$ 应该长这样：  

$$0,0,0,0,1,1,1,1,0,0,0,0,1,1,1,1,\cdots$$  

对于一般的情况也一样，都是一段 $1$ 接着一段 $0$ 的循环，且 $1$ 和 $0$ 的长度相同。由此可以直接写出 $b$ 序列的生成函数：

$$x^{2^d} \frac{1-x^{2^d}}{1-x} \frac{1-x^m}{1-x^{2^{d+1}}}$$
这个生成函数做卷积是容易处理的，细节可以看代码。
****
现在已经完成了按位 and 的这个子问题，剩下两个只需要用性质：
$$(a \oplus b)+2(a  \ \&\  b)=a+b$$
$$(a \oplus b)+(a \ \& \ b)=a \ | \ b$$
证明很简单，按位考虑一下即可。于是这题就做完了。

```cpp
#include<cstdio>
#include<iostream>
#include<cstring>
#include<algorithm>
#define p 998244353
#define N 2097159
#define ll long long
using namespace std;

inline void convovle(const int *f,int m,int d,ll *R){ // 对于序列 f 计算它和参数为 d 时的序列 b 卷积
	static ll g[N];
	memset(g,0,sizeof(g));
	for(int i=(1<<d);i<2*m;++i) g[i] = f[i-(1<<d)];

	for(int i=1;i<2*m;++i) g[i] += g[i-1];
	for(int i=2*m-1;i>=(1<<d);--i) g[i] -= g[i-(1<<d)];

	for(int i=(2<<d);i<2*m;++i) g[i] += g[i-(2<<d)];
	for(int i=2*m-1;i>=m;--i) g[i] -= g[i-m];

	for(int i=0;i<2*m;++i) R[i] = g[i];
}

void solve(const int *a,int n){
	static int f[N];
	static ll ans[N],h[N];
	memset(ans,0,sizeof(ans));
	int m = 1<<n;
	ll sum = (ll)m*(m-1)/2;
	for(int i=0;i<m;++i) sum += a[i];
	for(int d=0;d<n;++d){
		memset(f,0,sizeof(f));
		memset(h,0,sizeof(h));
		for(int i=0;i<m;++i) f[i] = (a[i]>>d)&1;
		reverse(f,f+m);
		for(int i=m;i<2*m;++i) f[i] = f[i-m];
		convovle(f,m,d,h);
		for(int i=0;i<m;++i) ans[i] += h[i+m]<<d;
	}
	ll _and = 0,_xor = 0,_or = 0;
	for(int i=0;i<m;++i){
		_xor = max(_xor,sum-2*ans[i]);
		_and = max(_and,ans[i]);
		_or = max(_or,sum-ans[i]);
	}
	printf("%lld %lld %lld",_xor,_and,_or);
}

int n;
int a[N];

int main(){
	scanf("%d",&n);
	for(int i=0;i<(1<<n);++i) scanf("%d",&a[i]);
	solve(a,n);
	return 0;
}

```
