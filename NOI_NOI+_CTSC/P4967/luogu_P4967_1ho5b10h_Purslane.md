# Solution

简单数学题。不过有一个很坑的地方——一个位置可以灌水当且仅当存在一条**从它到上方开阔地区的连通路径，满足深度严格不降，如图所示：**

![](https://s21.ax1x.com/2025/03/25/pEDkfMQ.png)

紫色是一个合法的路径，而蓝色并不是。

有以下的归纳结构，设答案为 $a_n$，把图形分成若干块（不妨设整体为 $n$ 阶 H 曲线）：

![](https://s21.ax1x.com/2025/03/25/pEDk0rd.png)

1. 紫色部分。显然他们都能被灌上水。而这部分总数为 $2^n+2^{n-1}-2$；
2. 下面两个小区域，发现他们能被灌上水（也就是存在合法路径）和小区块内存在合法路径是等价的，所以为 $2a_{n-1}$；
3. 上面两个小区域。发现这个有一点小复杂，因为记录了不太一样的东西（通过 $a$ 无法推出），所以设为 $b$，也就是 $2b_{n-1}$。

也就是

$$
a_n = 2^n+2^{n-1}-2 + 2a_{n-1}+2b_{n-1} (*)
$$

$b$ 的实际含义是，将图形逆时针旋转九十度之后，得到的图形，能从右边或者上边钻出来的个数（仍然通过合法路径连接）。

![](https://s21.ax1x.com/2025/03/25/pEDAAQe.png)

那么得到 $b_n$ 的递推式为：

$$
b_n = 2^{n-1}-1 + a_{n-1} + 2 b_{n-1} (**)
$$

二阶递推！如果你和我一样是文化课选手，应该很容易处理这个式子：

尝试在 $(*)$ 中凑出 $b_{n-1}-2b_{n-2}$ 的形式，也就是

$$
a_n - 2 a_{n-1} = 2 + 2 a_{n-1}-4a_{n-2} + 2b_{n-1} - 4b_{n-2}
$$

而 $b_{n-1}-2b_{n-2} = 2^{n-2} - 1 + a_{n-2}$，所以有

$$
a_n - 2 a_{n-1} = 2 + 2 a_{n-1} - 4a_{n-2} + 2^{n-1}-2 + 2a_{n-2}
$$

即

$$
a_n = 4 a_{n-1} - 2 a_{n-2} + 2^{n-1}
$$

再把后面那个东西消掉：

$$
2a_{n-1} = 8 a_{n-2} - 4 a_{n-3} + 2^{n-1}
$$

所以有

$$
a_n  = 6a_{n-1}-10 a_{n-2} + 4 a_{n-3}
$$

特征方程是 $x^3 - 6x^2 + 10x - 4 =0$，肉眼观察得到根：$2$、$2 \pm \sqrt 2$。

所以 $a_n = A 2^n + B (2 + \sqrt 2)^n + C(2-\sqrt 2)^n$。通过~~翻看题解~~解线性方程组得到

$$
a_n = \dfrac{(2+\sqrt 2)^{n+1} + (2 - \sqrt 2)^{n+1}}{4} - 2^n
$$

通过~~翻看题解~~ Cipolla 得知，$2$ 是模 $9223372036854775783$ 意义下的二次剩余，且一个二次剩余的值为 $5534023222971858929$。所以可以直接将 $n$ 对 $9223372036854775782$ 取模。

复杂度 $O(\log n)$。所以有人要说了，如果不存在二次剩余怎么办？可以扩域，并且能证明周期性仍然存在。

注意这个模数贴近 LONG_LONG_MAX，所以需要精细实现或者直接开 __int128。

```cpp
#include<bits/stdc++.h>
#define Int __int128
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const Int MOD=9223372036854775783,sq=5534023222971858929;
Int qpow(Int base,int p) {
	Int ans=1;
	while(p) {
		if(p%2) ans=ans*base%MOD;
		base=base*base%MOD,p/=2;	
	}
	return ans;
}
string S;
int n,ans;
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>S;
	for(auto ch:S) n=((Int)n*10+ch-'0')%(MOD-1);
	ans=((qpow(2+sq,n+1)+qpow(2-sq,n+1))%MOD*qpow(4,MOD-2)%MOD-qpow(2,n))%MOD;
	cout<<(int)((ans%MOD+MOD)%MOD);
	return 0;
}
```
