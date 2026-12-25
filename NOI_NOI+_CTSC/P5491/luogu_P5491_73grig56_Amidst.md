## 定义

对于正整数 $p$ 和整数 $a$，如果 $\gcd(a,p)=1$ 且同余方程 $x^2 \equiv a \pmod p$ 有解，则称 $a$ 为 $p$ 的二次剩余。

## 一些定理

**定理一**：设 $p$ 是奇质数，$a$ 是 $[1, p − 1]$ 之间的整数，则同余方程 $x^2 \equiv a$ 或者无解，或者有两个不同余的解。

**证明**：若有一个解 $x$，则 $-x$ 也是解，且 $x$ 与 $-x$ 不同余。对于两个解 $x_1,x_2$，根据平方差公式有

$$(x_1-x_2)(x_1+x_2)\equiv 0 \pmod p$$

由于 $x_1 \ne x_2$，所以只能是 $x_1+x_2 =0$，于是得到 $x_1=-x_2$。

所以我们在求解 $x^2\equiv a$ 的时候只需要求出一个解。

----

**定理二**：设 $p$ 是奇质数，则 $1,2,\dots,p-1$ 中恰有 $\frac{p-1}{2}$ 个二次剩余。

**证明**：考虑原根。令 $g$ 为 $p$ 的一个原根。显然 $p$ 的二次剩余有且仅有 $g_0,g_2,g_4,\dots,g_{p-3}$。

----

**定理三（欧拉判别法）**：对于奇质数 $p$ 和整数 $a$，如果 $\gcd(a, p) = 1$，则 $a$ 是二次剩余当且仅当 $a^{\frac{p−1}{2}} \equiv 1 \pmod p$，否则 $a^{\frac{p−1}{2}} \equiv -1 \pmod p$。

**证明**：我们先考虑 $a$ 为二次剩余时的情况。不妨先证明充分性。

由于 $a$ 为 $p$ 的二次剩余，有 $x^2 \equiv a \pmod p$，则 $a^{\frac{p-1}{2}} \equiv (x^2)^{\frac{p-1}{2}} \equiv x^{p-1} \pmod p$，根据费马小定理有 $x^{p-1} \equiv 1 \pmod p$，故 $a^{\frac{p-1}{2}}\equiv 1 \pmod p$。

再证明必要性。

考虑原根。令 $g$ 为 $p$ 的一个原根。根据原根的性质，我们可以钦定 $g^k \equiv a \pmod p$，由于 $a^{\frac{p−1}{2}} \equiv 1 \pmod p$，所以 $(g^k)^{\frac{p-1}{2}} \equiv 1 \pmod p$，根据原根性质，有 $p-1 \mid \frac{k \times (p-1)}{2}$，于是有 $2\mid k$，即 $k$ 为偶数，所以必然存在 $x\equiv g^{\frac k 2} \pmod p$，故存在 $x^2 \equiv g^k \equiv a \pmod p$，从而 $a$ 是 $p$ 的二次剩余。

再考虑 $a$ 为非二次剩余的情况。根据费马小定理有 $a^{p-1}\equiv 1 \pmod p$，所以 $a^{\frac{p-1}{2}} \equiv \pm 1 \pmod p$，由于 $a$ 为二次剩余和 $a^{\frac{p−1}{2}} \equiv 1 \pmod p$ 等价，所以 $a$ 为非二次剩余时 $a^{\frac{p−1}{2}} \equiv -1 \pmod p$。

----

**定理四**：对于奇素数 $p$ 和任意整数 $a$ 和 $b$，有

$$(a+b)^p \equiv a^p + b^p \pmod p$$

**证明**：首先可以二项式定理展开，有

$$(a+b)^p \equiv \sum_{i=0}^{p}\binom{p}{i} a^i b^{p-i}$$

我们发现当 $i\ne 0 \land i \ne p$ 时 $\dbinom{p}{i}$ 始终有因子 $p$，故 $\dbinom{p}{i} a^i b^{p-i} \equiv 0 \pmod p$。

所以我们最后只剩下了两项，即

$$(a+b)^p \equiv \binom{p}{0} a^0 b^p + \binom{p}{p} a^p b^0 \equiv a^p + b^p \pmod p$$

## Cipolla 算法

我们现在需要解方程 $x^2\equiv n \pmod p$，其中 $p$ 是奇素数。

先找到一个数 $a$ 使得 $a^2-n$ 不为 $p$ 的二次剩余，根据定理二，非二次剩余的数量约为 $\frac{p}{2}$，所以我们可以随机一个 $[1,p]$ 之间的数，期望 $2$ 次可以找到。

然后考虑推广到一个形如复数域的东西，我们钦定在这个域中可以找到一个数 $w$ 使得 $w^2 \equiv a^2-n \pmod p$，于是 $w^2$ 为 $p$ 的非二次剩余。

这个过程其实相当于有理数开根无法开尽于是将结果推广到实数或复数的过程。

考虑 $w$ 这个数的性质，首先有 $w^{p-1} \equiv -1 \pmod p$。

考虑证明。由于 $w^2$ 是 $p$ 的非二次剩余，根据定理三（欧拉判别法），有

$$(w^2)^{\frac{p-1}{2}} \equiv -1 \pmod p$$

简单变形即可得到 $w^{p-1} \equiv -1 \pmod p$。

于是我们可以得到最后的解了：

$$(\pm(a+w)^{\frac{p+1}{2}})^2 \equiv (a+w)^p (a+w) \equiv (a^p + w^p)(a+w) \equiv (a^p - w) (a+w) \equiv (a - w)(a + w) \equiv a^2 - w^2 \equiv n\pmod p$$

即我们求出了 $x\equiv \pm (a+w)^{\frac{p+1}{2}}$。

## 代码

需要实现一个复数类。

```cpp
pair<int,int> quadrasique(int x)
{
	x%=mod;
	if(quick_pow(x,(mod-1)/2)==mod-1)
		return make_pair(-1,-1);
	mt19937 mt(chrono::system_clock::now().time_since_epoch().count());
	int s=mt()%(mod-1)+1;
	while(quick_pow(w=(s*s%mod-x+mod)%mod,mod-1>>1)<=1)
		s=mt()%(mod-1)+1;
	fcomplex<int> tmp=fcomplex<int>(s,1);
	tmp=quick_pow(tmp,mod+1>>1);
	return make_pair(tmp.x,mod-tmp.x);
}
```
