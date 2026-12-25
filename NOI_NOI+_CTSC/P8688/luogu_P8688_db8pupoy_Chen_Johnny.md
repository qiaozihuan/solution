# P8688 [蓝桥杯 2019 省 A] 组合数问题 题解
此题解为工单中引起争论是否为 AI 的题解，审核的时候麻烦了解一下，谢谢。
## 思路
仔细观察题目后，我们发现题目其实就是求使得 $\begin{pmatrix} 
p\\
q\\
\end {pmatrix} \equiv 0 \pmod k$ 的 $p,q$ 的个数。

那么，我们此时对 $p,q$ 进行进制拆分，不妨设：

$$p=\sum _{i=0}^{u} a_ik^{i} (0 < a_i < k)$$
$$q=\sum _{i=0}^{v} b_ik^{i} (0 < b_i < k)$$

此时，我们由 $p \leqslant q$ 得到 $u \leqslant v$。

此时，我们发现这个式子的左边即 $\begin{pmatrix} 
p\\
q\\
\end{pmatrix} \bmod k$ 可以根据 Lucas 定理实行分解：

$$\begin {pmatrix} p\\ q\\ \end {pmatrix}\equiv \begin {pmatrix} \lfloor p / k \rfloor \\ \lfloor q/k \rfloor\\ \end {pmatrix} \times \begin {pmatrix} p \bmod k \\ q \bmod k\\ \end {pmatrix} \pmod k$$

此时，代入我们前面的进制拆分得到：

$$\begin {pmatrix} p\\ q\\ \end {pmatrix}\equiv \begin {pmatrix}\sum _{i=1}^{u} a_{i}k^{i-1} \\ \sum _{i=1}^{v} b_{i}k^{i-1}\\ \end {pmatrix} \times \begin {pmatrix} a_0 \\ b_0 \\ \end {pmatrix} \pmod k$$

接下来，我们又发现式子的第一项可以再次用 Lucas 定理进行分解：

$$\begin {pmatrix} p\\ q\\ \end {pmatrix}\equiv \begin {pmatrix}\sum _{i=2}^{u} a_{i}k^{i-2} \\ \sum _{i=2}^{v} b_{i}k^{i-2}\\ \end {pmatrix} \times \begin {pmatrix} a_1 \\ b_1 \\ \end {pmatrix}\times \begin {pmatrix} a_0 \\ b_0 \\ \end {pmatrix} \pmod k$$

我们重复刚刚的操作，发现整个式子可以分解为以下形式：

$$\begin {pmatrix} p\\ q\\ \end {pmatrix}\equiv \prod _{i=0} ^{u} \begin {pmatrix} a_i \\ b_i \\ \end {pmatrix} \times \prod _{i=u+1}^{v}\begin {pmatrix} 0\\ b_i\end{pmatrix} \pmod k$$

若此时我们设 $a_i=0(u<i\leqslant v)$，那么整个式子进一步简化：

$$\begin {pmatrix} p\\ q\\ \end {pmatrix}\equiv \prod _{i=0} ^{v} \begin {pmatrix} a_i \\ b_i \\ \end {pmatrix} \pmod k$$

我们进一步对式子进行分析，我们由题意可得：

$$\prod _{p=0} ^{v} \begin {pmatrix} a_i \\ b_i \\ \end {pmatrix} \equiv 0 \pmod k$$

即至少有一个 $\begin {pmatrix} a_i \\ b_i\\ \end {pmatrix} \equiv 0 \pmod k$。

此时，若 $a_i \geqslant b_i$，则我们使用通项公式表示得到：
$$\begin {pmatrix} a_i \\ b_i\\ \end {pmatrix} = \frac {a_i!}{(a_i-b_i)!b_i!} \equiv 0 \pmod k$$

若 $a_i\not=0$， 由定义 $a_i<k$，所以 $a_i! \nmid k$，不存在，因此 $a_i = 0$，又因为 $b_i \leqslant a_i$，所以 $b_i=0$，此时分母为 0，所以这种情况不存在，舍去。

因此可得至少有一个 $p$ 满足 $a_i < b_i$。

我们再次回到当时我们对 $a_i,b_i$ 的定义，其实就是当 $p,q$ 转化为 $k$ 进制数时的每一位。

那此时，题目变转化为：两个数 $p,q (1 \leqslant p \leqslant n, 0 \leqslant q \leqslant \min (p, m))$ 使得其 $k$ 进制下 $p$ 至少有一位比 $q$ 小的数的对数。

那我们是要求两个区间中这些数的个数，所以我们使用数位 DP。

但此时，我们发现好像数位 DP 很难做这种至少有一个的情景。因此我们容斥后使用所有区间内的数的总数减去 $p$ 每位都大与 $q$ 的数的个数。

而区间内的总数也是非常好求：用大区间（不包含 $p \leqslant q$）的数的个数 $nm$ 减去 $p>q$ 的数的个数 $\frac {m(m+1)}{2}$ 即可。

我们先设这个数为 $v$ 位（不足用 0 补齐）。

设 $f_{i,j,k} (j,k = 0/1)$ 代表已处理 $i \to v$ 位，且 $j$ 表示第 $i$ 位在 $p$ 中是否有约束（即 $p\leqslant n$），$k$ 表示第 $i$ 位在 $q$ 中有没有约束（即 $q\leqslant m$） 的数量。

此时，分四种情况：

1. $f_{i,0,0}$，可以选任意数，因此方案数为 $\frac {k(k+1)}{2}$，因此 $f_{i,0,0} = f_{i+1,0, 0} \times \frac {k(k+1)}{2}$；

2. $f_{i,0,1}$，要分两种情况讨论得到 $f_{i,0,1} = k \times f_{i + 1, 0, 1} + \frac {k(k+1)}{2} \times f_{i+1,0,0}$：
    - $a_{i+1}=b_{i+1}$，$q$ 仍然收到限制，数量为 $k$。
    - $a_{i+1}<b_{i+1}$，$q$ 不受到限制，数量为 $\frac {k(k+1)}{2}$。
3. $f_{i,1, 0}$，同样分类讨论得到：$f_{i,1,0}=(k+1)\times f_{i + 1,1,0} + \frac {k(k+1)}{2}\times f_{i+1,0,0}$：
    - $a_{i+1}<k$ 时，$p$ 无限制，数量为 $\frac {k(k+1)}{2}$。
    - $a_{i+1}=k$ 时，$p$ 依旧有限制，数量为 $k+1$。
4. $f_{i,1,1}$，此时情况较多，分类讨论得到 $f_{i,1,1} = \frac {k(k+1)}{2} \times f_{i+1,0,0} +  k \times (f_{i+1,0,1} + f_{i+1,1,0}) + f_{i+1,0,0}$：
    - $b_{i+1} < a_{i+1}<k$ 时，$p,q$ 均没有限制，数量为 $\frac {k(k+1)}{2}$
    - $a_{i+1}=b_{i+1}<k$ 时，$p$ 无限制，$q$ 有限制，数量为 $k$。
    - $b_{i+1}<a_{i+1}=k$ 时，$p$ 有限制，$q$ 无限制，数量依旧为 $k$。
    - $b_{i+1}=a_{i+1}=k$ 时，$p,q$ 均有限制，方案数位 $1$。
## 总结
原本是有的，但是因为 [疑似为 AI](https://www.luogu.com.cn/ticket/GTLJ103283) 删掉了。
