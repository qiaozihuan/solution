提供一种更加好想但较为难写的数位 DP 思路。

定义 $f(i)$ 表示 $i$ 位任选（可以有前导零），所有数的所有子串的和；$g(i)$ 表示 $i$ 位任选（也可以有前导零），所有数的所有**前缀**子串的和。转移 $g$ 的时候枚举新加的位 $x$，计算这一位的影响（原来的位有 $B^{i-1}$ 种，对于每种情况，$x$ 的影响次数为 $\sum_{j\in[0..i)}B^j$），和原来的位的影响（新加的位有 $B$ 种情况，每种情况的影响都是 $g(i-1)$），然后相加（注意等差数列相加需要优化掉，不然复杂度不对）：
$$
\begin{aligned}
g(i)&=B^{i-1}\times\left(\sum_{x\in[0..B)}\sum_{j\in[0..i)}x\times B^j\right)+B\times g(i-1)\\
&=B^{i-1}\times\left(\sum_{j\in[0..i)}B^j\right)\times\frac{B(B+1)}{2}+B\times g(i-1)\\
f(i)&=B\times f(i-1)+g(i)
\end{aligned}
$$
因为很多地方都要用到 $\sum_{j\in[0..i]}B^j$，所以预处理它，记 $h(i)=\sum_{j\in[0..i]}B^j$。 

考虑计算 $<x=\overline{a_na_{n-1}\cdots a_1}$ 的答案，答案分为两部分：

- 数的位数小于 $n$：

  枚举位数和最高位（最高位不能为 $0$），然后计算答案（使用类似 $f$ 和 $g$ 的转移方法）：
  $$
  \begin{aligned}
  &\sum_{i\in[1..n)}\sum_{x\in[1..B)}\left(f(i-1)+x\times B^{i-1}\times h(i-1)+g(i-1)\right)\\
  =&\sum_{i\in[1..n)}\left((B-1)\times f(i-1)+\frac{B(B-1)}{2}\times B^{i-1}\times h(i-1)+(B-1)\times g(i-1)\right)
  \end{aligned}
  $$

- 数的位数等于 $n$：

  枚举 $i$ 表示数的 $n$ 到 $i+1$ 位与 $x$ 相同，第 $i$ 位小于 $a_i$，后面的位都可以任取。记录辅助变量 $\text{suf}(i)$ 表示 $n$ 到 $i+1$ 位的所有后缀子串的和；$\text{csuf}(i,x)$ 表示 $n$ 到 $i+1$ 位与 $x$ 相同，最后一位为 $x$ 的所有后缀子串的和，$\text{sum}(i)$ 表示 $n$ 到 $i+1$ 位的所有子串的和，答案计算：
  $$
  \begin{aligned}
  \text{suf}(i)&=(l-i+1)\times a_i +b\times \text{suf}(i+1) \\
  \text{csuf}(i,x)&=(l-i+1)\times x +b\times \text{suf}(i+1) \\
  \text{sum}(i)&=\text{sum}(i+1)+\text{suf}(i) \\
  \text{ans}&=\sum_{i=n}^1\sum_{x=[i=1]}^{a_i-1}\text{sum}(i)\times B^{i-1}+f(i-1)+\text{csuf}(i)\times h(i-1)\times B^{i-1}+(l-i+1)\times g(i-1)
  \end{aligned}
  $$
  解释一下 $\text{ans}$ 的计算：
  
  - 与 $x$ 无关的答案：
    - $i$ 位以前：任取位有 $B^{i-1}$ 种取法，对于每种取法，和都是 $\text{sum}(i)$，所以贡献是 $\text{sum}(i)\times B^{i-1}$；
    - $i$ 位以后：任取位的答案就是预处理的答案 $f(i-1)$；
  - 与 $x$ 有关的答案：
    - $\text{csuf}$ 的贡献：任取位有 $B^{i-1}$ 种取法，对于每种取法，贡献次数都是 $h(i-1)$，所以贡献为 $\text{csuf}(i)\times h(i-1)\times B^{i-1}$；
    - 其他的贡献：有 $l-i+1$ 个前缀，每个前缀贡献都是 $g(i-1)$，所以贡献为 $(l-i+1)\times g(i-1)$。
  
  因为要让复杂度正确，所以这个式子也要等差数列优化，但是优化过后的式子太丑了，所以这里就不放了，需要就直接看代码（代码注释的那一部分就是原本的式子）。
  
```cpp
#include <cstdio>
#define int long long
const int maxl = 1e5 + 3;
const int mod = 20130427;
int b, l[2], s[2][maxl];
int f[maxl], g[maxl];
int smb[maxl], pwb[maxl];
int solve(int t) {
	for (int i = 1; i <= l[t]; i++) {
		g[i] = (b * (b - 1) / 2 % mod * smb[i - 1] % mod * pwb[i - 1] % mod + b * g[i - 1] % mod) % mod;
		f[i] = (b * f[i - 1] % mod + g[i]) % mod;
	}
	int res = 0;
	for (int i = 1; i < l[t]; i++)
		res = (res + (b - 1) * f[i - 1] % mod + b * (b - 1) / 2 % mod * smb[i - 1] % mod * pwb[i - 1] % mod + (b - 1) * g[i - 1] % mod) % mod;
	int sum = 0, suf = 0;
	for (int i = l[t]; i >= 1; i--) {
		// int csuf;
		// for (int x = i == l[t]; x < s[t][i]; x++) {
		// 	csuf = ((l[t] - i + 1) * x % mod + b * suf % mod) % mod;
		// 	res = (res + sum * pwb[i - 1] % mod + f[i - 1] + csuf * smb[i - 1] % mod * pwb[i - 1] % mod + (l[t] - i + 1) * g[i - 1]) % mod;
		// }
		int rep = s[t][i] - (i == l[t]);
		res = (res +
			rep * sum % mod * pwb[i - 1] % mod +
			rep * f[i - 1] % mod +
			(s[t][i] * (s[t][i] - 1) / 2 % mod * (l[t] - i + 1) % mod +
			rep * b % mod * suf % mod) % mod * smb[i - 1] % mod * pwb[i - 1] % mod +
			rep * (l[t] - i + 1) % mod * g[i - 1] % mod
		) % mod;
		suf = ((l[t] - i + 1) * s[t][i] % mod + b * suf % mod) % mod;
		sum = (sum + suf) % mod;
	}
	return res;
}
signed main() {
	scanf("%lld", &b);
	pwb[0] = smb[0] = 1;
	for (int i = 1; i < maxl; i++) smb[i] = (smb[i - 1] + (pwb[i] = pwb[i - 1] * b % mod)) % mod;
	for (int t = 0; t < 2; t++) {
		scanf("%lld", &l[t]);
		for (int i = l[t]; i >= 1; i--) scanf("%lld", &s[t][i]);
	}
	for (int i = 1; i <= l[1] + 1; i++) {
		if (s[1][i] < b - 1) { s[1][i]++; break; }
		s[1][i] = 0;
	}
	if (s[1][l[1] + 1]) l[1]++;
	printf("%lld\n", (solve(1) - solve(0) + mod) % mod);
	return 0;
}
```
