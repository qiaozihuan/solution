### Problem

给 $n$，求 ${{n}\brace{0}},{{n}\brace{1}},\dots,{{n}\brace{n}}$。

### Solution

目前只看到了容斥的做法。这里提供另一种思路。

尝试按行递推，我们有转移式：
$$
{{n}\brace{m}} = m{{n-1}\brace{m}}+{{n-1}\brace{m-1}}
$$
写出生成函数 $F_i = \sum {{i}\brace{j}}x^j$ 间的递推式：
$$
F_i = x(F_{i-1}'+F_i)
$$
将两边同时乘上 $e^x$，有：
$$
e^xF_i = x(e^xF_{i-1})'
$$
发现 $F \gets xF'$ 等于把 $x^i$ 处系数乘上 $i$。因此 $e^xF_n$ 是好求的，然后跑一个多项式求逆即可。

upd on 6.24：这里的多项式求逆可以改为乘 $e^{-x}$，展开后形式与容斥相同。

[AC Link（手动展开 $e^{-x}$）](https://www.luogu.com.cn/record/282799494)

附一份求逆的简要代码：

```cpp
int main() {
	scanf("%d", &n);
	Poly f(n + 1);
	for (int i = 0; i <= n; i++) f[i] = ifac[i] * QPow(i, n) % P;
	Poly g(n + 1);
	for (int i = 0; i <= n; i++) g[i] = ifac[i];
	(f *= g.Inv()).resize(n + 1);
	for (int i = 0; i <= n; i++) printf("%lld%c", f[i], " \n"[i == n]);
	return 0;
}
