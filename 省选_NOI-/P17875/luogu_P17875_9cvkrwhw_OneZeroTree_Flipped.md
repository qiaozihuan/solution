## 题目大意

有 $n$ 个整数 $a_i$，每个 $b_i$ 独立均匀地从 $[0,a_i]$ 中随机选取。求满足
$$
b_1\oplus b_2\oplus\cdots\oplus b_n = a_1\oplus a_2\oplus\cdots\oplus a_n
$$
的概率，即合法方案数除以 $\prod (a_i+1)$，结果对 $10^9+7$ 取模。

## 关键转化
说是你拿到了这个题感觉就像物理物理，云里雾里，但是如果你学过一点点必修一数学，你就会有换元的思想……然后，然后就水灵灵地：

令
$$
c_i = a_i \oplus b_i.
$$
So，原条件等价于
$$
c_1\oplus c_2\oplus\cdots\oplus c_n = 0. \tag{1}
$$

我注意到单个 $c_i$ 的取值范围。对于 $0\le b_i\le a_i$：

- 若 $b_i=a_i$，则 $c_i=0$。
- 若 $b_i<a_i$，设 $b_i$ 与 $a_i$ 的最高不同二进制位为 $k$。则 $a_i$ 的第 $k$ 位为 $1$，$b_i$ 的第 $k$ 位为 $0$，高于 $k$ 的位相同，低于 $k$ 的位 $b_i$ 任意。瞪眼法可得 $c_i = a_i\oplus b_i$ 满足：
  - 第 $k$ 位为 $1$；
  - 高于 $k$ 的位全为 $0$；
  - 低于 $k$ 的位任意。

So，$c_i$ 的非零最高位恰好是 $b_i$ 首次小于 $a_i$ 的位。

### How to 枚举全局最高位

若 $c_i$ 不全为 $0$，令所有非零 $c_i$ 中的最高位为 $k$。瞪眼法可得：

- 所有 $c_i$ 的最高位不超过 $k$；
- 至少有一个 $c_i$ 的最高位恰好为 $k$；
- 由于异或和的第 $k$ 位必须为 $0$，最高位为 $k$ 的 $c_i$ 的个数必须为偶数，设 $a_i$ 的第 $k$ 位为 $kth$。

记
$$
I_k = \{i \mid kth = 1\}.
$$
∵只有 $I_k$ 中的学生才可能选择让 $c_i$ 的最高位为 $k$。设这些学生构成集合为 $D\subseteq I_k$。则 $D$ 必须满足 $|D|$ 为偶数（废话？）。

- 对于 $i\in D$，$c_i$ 的低 $k$ 位有 $2^k$ 种选择。

- 对于 $i\notin D$，其 $c_i$ 的最高位小于 $k$，即 $b_i$ 与 $a_i$ 在 $\ge k$ 的位上相同。此时 $b_i$ 的低 $k$ 位只需不超过 $a_i$ 的低 $k$ 位，共有
  $$
    L_i = (a_i \bmod 2^k) + 1
  $$
  种选择。

按住 $D$ 后，所有 $c_i$ 的低 $k$ 位需要异或为 $0$。因为 $|D|>0$，可以按住其他变量，最后一个 $D$ 中变量的低 $k$ 位由异或条件唯一确定。因此方案数为
$$
\left(\prod_{i\notin D} L_i\right) \cdot (2^k)^{|D|-1}.
$$
于是最高位为 $k$ 的合法方案数为这么个鬼畜东西：
$$
S_k = \sum_{\substack{D\subseteq I_k\\ |D|\text{ 偶数},\,D\ne\varnothing}}
2^{k(|D|-1)} \prod_{i\notin D} L_i. \tag{2}
$$

### How to 化简求和

换元
$$
P = \prod_{i=1}^n L_i,\qquad x_i = \frac{2^k}{L_i}\quad (i\in I_k).
$$
将 $\prod_{i\notin D} L_i = P \big/ \prod_{i\in D} L_i$ 代入 (2) 式（设 $O$ 为全体偶数集）：
$$
S_k = \frac{P}{2^k}
\sum_{\substack{D\subseteq I_k\\ |D|\in O,\,D\ne\varnothing}}
\prod_{i\in D} x_i.
$$
Turn into：
$$
E = \sum_{\substack{D\subseteq I_k\\ |D|\text{ 偶数}}} \prod_{i\in D} x_i.
$$
由必修一（？）恒等式：
$$
E = \frac{\prod_{i\in I_k}(1+x_i) + \prod_{i\in I_k}(1-x_i)}{2}.
$$
我注意到 $D=\varnothing$ 对应乘积 $1$，直接相委而去，可得
$$
S_k = \frac{P}{2^k}\left(
\frac{\prod_{i\in I_k}(1+x_i) + \prod_{i\in I_k}(1-x_i)}{2} - 1
\right). \tag{3}
$$

所有 $c_i=0$（即所有 $b_i=a_i$）的情况单独贡献 $1$ 种方案。所以总合法方案数为
$$
1 + \sum_{k=0}^{29} S_k. \tag{4}
$$
所以概率为
$$
\frac{1+\sum S_k}{\prod_{i=1}^n (a_i+1)} \pmod{10^9+7}. \tag{5}
$$

证毕！
