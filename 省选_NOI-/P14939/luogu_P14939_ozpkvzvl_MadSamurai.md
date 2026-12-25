先把判 $0/1$ 化简。对 $b \ge a$，条件 $b \oplus a > b - a$ 等价于减法 $b - a$ 出现过借位，也等价于 $a$ 不是 $b$ 的子集：$(a\mathbin{\mathrm{and}}b) \neq a$。所以矩阵元素就是：$b < a$ 一定是 $0$；$b \ge a$ 时若 $(a \mathbin{\mathrm{and}}b) = a$ 还是 $0$，否则是 $1$。

先看 $e = 0$。容易证明所有 $0$ 格子四连通在一起，所以答案只等于 $0$ 的总数。下三角 $b < a$ 的格子数是 $\frac{4^n - 2^n}{2}$，上三角里满足 $(a\mathbin{\mathrm{and}}b) = a$ 的格子每位有 $(0,0), (0,1), (1,1)$ 三种组合，所以是 $3^n$。两部分不交，得到

$$
Z(n) = 3^n + \frac{4^n - 2^n}{2} \pmod{998244353}.
$$

再看 $e = 1$。此时 $y \ge x$ 且存在某位 $x_i = 1, y_i = 0$，因此做 $y - x$ 的二进制减法一定会借位，并且借位会向高位传播。连通块只由“借位传播到的最高位”决定，记为层数 $t \ge 1$，则该连通块大小为 $F(t) = (2^t - 1) \cdot 2^{t-1}$。

做到这里只有 79 分，两个 subtask 出现 TLE，实现上要卡 $q = 10^7$，两处必须都是 $O(1)$。第一是 $t$ 的优化，可以用超前借位逻辑做 $6$ 轮倍增，直接得到借位闭包 $m$，然后 $t = \operatorname{msb}(m) + 1$。第二是 $Z(n)$ 里的幂，考虑用光速幂，指数先取 $e = n \pmod{MOD-1}$，把 $e$ 按 $15\operatorname{-bit}$ 分成两段 $e = d_0 + d_1 \cdot 2^{15}$，预处理 $2^d, 2^{d \cdot 2^{15}}$ 和 $3^d, 3^{d \cdot 2^{15}}$ 四张小表，查询时常数次乘法得到 $2^e, 3^e$，并用 $(2^e)^2$ 当作 $4^e$。

下面是赛后经过光速幂优化的赛时代码。

```cpp
#include<bits/stdc++.h>
#include<iostream>
using namespace std;
#define MOD 998244353
typedef unsigned long long ull;
typedef long long ll;
extern "C" int work(ull n,ull x,ull y){
	static bool inited=0;
	static int f[70];
	const int B=15;
	const int SZ=1<<B;
	static int t20[SZ],t21[SZ],t30[SZ],t31[SZ];
	if(!inited){
		ll p2=1;
		for(int t=1;t<=63;t++){
			p2=p2*2%MOD;
			f[t]=(p2-1+MOD)%MOD*(p2*499122177%MOD)%MOD;
		}
		t20[0]=1;
		t30[0]=1;
		for(int i=1;i<SZ;i++)t20[i]=(ll)t20[i-1]*2%MOD;
		for(int i=1;i<SZ;i++)t30[i]=(ll)t30[i-1]*3%MOD;
		int sh2=(ll)t20[SZ-1]*2%MOD;
		int sh3=(ll)t30[SZ-1]*3%MOD;
		t21[0]=1;
		t31[0]=1;
		for(int i=1;i<SZ;i++)t21[i]=(ll)t21[i-1]*sh2%MOD;
		for(int i=1;i<SZ;i++)t31[i]=(ll)t31[i-1]*sh3%MOD;
		inited=1;
	}
	ull a=x,b=y;
	if((ll)b<(ll)a||((a&b)==a)){
		ull e=n%(MOD-1);
		int d0=(int)(e&(SZ-1));
		int d1=(int)(e>>B);
		ll p2=(ll)t20[d0]*t21[d1]%MOD;
		ll p3=(ll)t30[d0]*t31[d1]%MOD;
		ll p4=p2*p2%MOD;
		ll zz=(p4-p2+MOD)%MOD*499122177%MOD;
		zz=(zz+p3)%MOD;
		return (int)zz;
	}
	ull g=(~b)&a;
	ull p=(~b)|a;
	ull m=g;
	ull pr=p;
	for(int sh=1;sh<64;sh<<=1){
		m|=pr&(m<<sh);
		pr&=(pr<<sh);
	}
	if(!m)return 1;
	int t=63-__builtin_clzll(m)+1;
	return f[t];
}
```
