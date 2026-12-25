这里给出一个（可能）比较好想但是略难实现的做法。

要求的式子可以这样转化（$[p]$ 为艾弗森括号，其值在 $p$ 成立时为 $1$，不成立时为 $0$，其中 $p$ 为一个命题）：

$$
\begin{aligned}
&\sum\limits_{i=1}^n\sum\limits_{j=1}^i \gcd(j,j \oplus i)^{k}\\
=&\sum\limits_{j=1}^n\sum\limits_{i=j}^n \gcd(j,j \oplus i)^{k}\\
=&\sum\limits_{j=1}^n\sum\limits_{i=j}^n \gcd(j,j \oplus i)^{k}\\
=&\sum\limits_{j=1}^n\sum\limits_{i \ge 0} \gcd(j,i)^{k}[j \le i \oplus j \le n]
\end{aligned}
$$

注意到可以对每个 $d$ 求出 $\sum\limits_{j=1}^n\sum\limits_{i \ge 0} [(d |\gcd(j,i)) \land (j \le i \oplus j \le n)]$ 的值然后容斥算出答案，于是可以首先枚举一个 $j$，再枚举 $j$ 的因子 $d$，然后对所有 $i$ 计算上式并按 $d$ 累加。

记 $t$ 为 $n$ 在二进制表示下的最高位位置，并令 $m=2^t$。我们把 $i,j$ 按照是否 $<m$ 分成四类并分别计算。

### 1. $i,j<m$

此时 $i \oplus j \le n$ 的限制必定满足，于是我们只需要求 $\sum\limits_{i=0}^{m-1}[(d | i) \land (j \le i \oplus j)]$。对于 $i > 0$ 的情况，考虑 $i$ 的二进制下最高位，它必定满足 $j$ 的对应二进制位为 $0$，于是只需要枚举 $j$ 中所有 $0$ 的位置并计算贡献。最后算上 $i=0$ 的情况。

### 2. $j<m$，$i \ge m$

此时 $j \le i \oplus j$ 的限制必定满足，考虑类似数位 dp 的过程，对于 $i<n$ 的情况，枚举 $n$ 在二进制下的某一位，钦定 $i$ 在这一位与 $n \oplus j$ 不同，更高的位置与 $n \oplus j$ 相同。如果 $n$ 在这一位上为 $1$，那么 $i \oplus j$ 在这一位上为 $0$，于是更低位就可以任意填。最后算上 $i=n$ 的情况。

### 3. $i,j \ge m$

此时 $j \le i \oplus j$ 的限制必定不满足，贡献为 $0$。

### 4. $i<m$，$j \ge m$

可以把原本的限制条件转为 $[j \le i \oplus j]-[n < i \oplus j]$，于是 $j<m$ 时的两种做法可以分别解决这两个条件。

注意到枚举因子的复杂度是 $T(n)=\sum\limits_{k=1}^{n}\lfloor\frac{n}{k}\rfloor=\Theta(n \log n)$，于是总时间复杂度为 $\Theta(n (\log n)^2)$。

[Code](https://oier.team/record/66b7312ce8c4e274b2018a42)
