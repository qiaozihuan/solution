神秘的题

怎么写的都是 dp，剩下那个是单位根反演。

---
题目大意：给定 $a_1,a_2,\cdots,a_n$，求满足 $0\le x_i\le a_i$、$\oplus_{i=1}^n x_i=0$ 且非全 $0$ 的 $x_i$ 的个数。

以下 $a_i$ 均加 $1$ 转为左开右闭区间，且答案加 $1$（保留全 $0$ 方案）。

---

由于异或和为 $0$，一个显然的思路是枚举 $x_1,x_2,\cdots,x_{n-1}$ 并判断 $x_n=\oplus_{i=1}^{n-1} x_i<a_n$。我们发现若 $x_n$ 最高位高于其他所有的最高位，后一个限制始终成立，即答案为 $\prod_{i=1}^{n-1} a_i$。可以把 $a_n$ 拆成若干个 $[t,t+2^i)$ 按位处理，此时 $[0,i)$ 位上的数任取，剩下的异或和为 $a_n$ 相应位。

~~此时直接暴搜~~发现条件并不好做。发现只要有一个数在某位上没有取满（该位上 $a_n$ 为 $1$，$x_n$ 为 $0$），剩下的就可以随意取；即只考虑 $x_n$ 没有取满的情况是主要问题。 \
考虑把 $n$ 改为集合 $S$，按位处理（从 $0$ 开始）。

设第 $k$ 位上有 $c_0$ 个 $1$ 在集合 $S_0$ 位置。若 $S$ 为空，即该位都取满，此时化为与这一位无关的子问题（$c\equiv 0 \pmod 2$）或无解（$c\equiv 1 \pmod 2$）。否则 $|S|\equiv c \pmod 2 \ \land \ |S|\not =0$。取其中任意一个数为先前的 $a_n$ 平衡，则其他的数在 $[0,2^k)$ 间任取。令 $b_i=a_i\bmod 2^k$。方案数为：
$$
\begin{aligned}
&\prod_{i\not \in S_0} b_i\sum_{|S|\equiv c_0 \pmod 2 \ \land \ |S|\not =0} 2^{k(|S|-1)} \prod_{i \in S_0/S} b_i
\\=&2^{-k} \prod_{i\not \in S_0} b_i\sum_{|S|\equiv c_0 \pmod 2 \ \land \ |S|\not =0} 2^{k|S|} \prod_{i \in S_0/S} b_i
\\=&2^{-k} \prod_{i\not \in S_0} b_i \sum_{c\equiv c_0 \pmod 2 \ \land \ c\not =0} \sum_{|S|=c} 2^{k|S|} \prod_{i \in S_0/S} b_i
\\=&2^{-k} \prod_{i\not \in S_0} b_i \sum_{c\equiv c_0 \pmod 2 \ \land \ c\not =0} 2^{kc} [x^c]\prod_{i \in S_0} (x+b_i)
\end{aligned}
$$
即为 $f(x)=\prod_{i \in S_0} (x+b_i)$ 在奇数位或非常数项的偶数位的值。我们知道二者分别为 $\frac{f(x)-f(-x)}2$ 和 $\frac{f(x)+f(-x)}2-f(0)$。代入 $x=2^k$ 就可以 $O(n)$ 求答案。总共时间复杂度为 $O(n\log V)$。
