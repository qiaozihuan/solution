### 写在前面

出题人题解。

本篇题解会提供本题所需要的结论的证明过程。

### 正解过程

**Lemma 1**：当 $n$ 是偶数时，不存在 $a_1, a_2, \cdots, a_n$ 使得 $\prod\limits_{i=1}^n(a_i + a_{i+1})=2^{2t+1}(t\in\mathbb N)$。

证明：

对 $n$ 采用数学归纳法。

当 $n=2$ 时，由 $(a_1 + a_2)^2 = 2^{2t+1}$ 无正整数解知成立。

若 $n = k - 2$ 时不存在，则当 $n = k$ 时：

考虑采用反证法。若存在这样长度为 $k$ 的序列，即 $\prod\limits_{i=1}^k(a_i + a_{i+1})=2^{2t+1}$。

那么显然 $a_i + a_{i+1}$ 均可表示为为 $2$ 的正整数次幂。记 $a_i + a_{i+1} = 2^{b_i}$。

不妨设 $a_k = \max\limits_{1 \le i \le k}\{a_i\}$，则我们可以得到下面两条式子：

$$a_{k-1}+a_k \le2a_k<2(a_1+a_k)$$
$$a_1 + a_k \le2a_k<2(a_{k-1}+a_k)$$

于是，$b_{k-1}<b_k + 1$，$b_k < b_{k-1}+1$，故 $ b_k = b_{k-1}$。那么 $a_1 + a_k = a_{k-1}+a_k$，则 $a_1 = a_{k-1}$。

此时我们又有：
$$\begin{aligned}\left[\prod_{i=1}^{k-3}(a_i + a_{i+1})\right](a_{k-2}+a_1)&=\dfrac{\left[\prod\limits_{i=1}^{k}(a_i+a_{i+1})\right](a_{k-2}+a_1)}{(a_{k-2}+a_{k-1})(a_{k-1}+a_k)(a_k+a_1)}\\&=\dfrac{2^{2t+1}}{(a_{k-1}+a_k)(a_k+a_1)}\\&=2^{2t-2b_k+1}\end{aligned}$$
于是，$a_1, a_2, ...a_{k-2}$ 有解，与归纳假设矛盾！故 $n=k$ 时不存在。

---

**Lemma 2**：若要求 $a_i$ 均为奇数，则当 $n$ 是奇数时，不存在 $a_1, a_2,\cdots,a_n$ 使得 $\prod\limits_{i=1}^n(a_i + a_{i+1})=2^{2t}(t\in\mathbb N)$。

证明：

同样对 $n$ 采用数学归纳法。

当 $n=1$ 时，若存在，则 $2a_1=2^{2t}$，即 $a_1=2^{2t-1}$，由 $t\in\mathbb{N}$ 和 $a_i$ 均为奇数知矛盾！

以下同 **Lemma 1**，这里省去归纳过程。

---

**Lemma 3**：若要求 $a_i$ 均为奇数，则当 $n$ 是奇数时，若存在 $a_1, a_2,\cdots,a_n$ 使得 $\prod\limits_{i=1}^n(a_i + a_{i+1})=2^{2t+1}(t\in\mathbb N)$，则 $\min\limits_{1 \le i \le n}\{a_i\}=1$。

证明：

不妨设 $a_1 = \min\limits_{1\le i \le n}\{a_i\}$，当 $a_1\neq 1$ 时，我们对 $n$ 用数学归纳法来说明不存在。

当 $n=1$ 时，显然 $2a_1 \neq 2^{2t+1}$，故不存在。

若 $n=k-2$ 时不存在，则当 $n=k$ 时：

同样采用反证法，若存在 $a_1, a_2,\cdots,a_k$ 使得 $\prod\limits_{i=1}^k(a_i + a_{i+1})=2^{2t+1}(t\in\mathbb N)$。那么首先，在下标 $\bmod\ k$ 意义下，不存在下标 $j$ 使得 $a_j = a_{j+2}$。否则，我们把 $a_j, a_{j+1}$ 去掉，剩下 $k-2$ 个数按照原来的顺序组成一个序列，显然这个序列是满足上面所说的条件的，与归纳假设矛盾！

记 $a_i + a_{i+1} = 2^{b_i}$，那么 $a_1+a_2 = 2^{b_1}$。又因为 $a_2 \ge a_1$，则 $2^{b_1-1}\le a_2<2^{b_1}$。

考虑 $a_3$。由于 $a_2 + a_3 = 2^{b_2}$，且 $2^{b_1-1}\le a_2<2^{b_1}$，故 $b_2 \ge b_1$。但当 $b_2=b_1$ 时，$a_1+a_2=a_2+a_3$，即 $a_1=a_3$，与刚才所说的小结论矛盾，故 $b_2 \ge b_1+1$。此时 $2^{b_1}<a_3<2^{b_2}$，故 $a_2<a_3$，则 $2^{b_2-1}<a_3<2^{b_2}$。

以此类推，我们可以得知：$a_i$ 严格单调递增。此时 $a_1<a_2<\cdots<a_k<a_1$，矛盾！因此当 $n=k$ 时也不存在。

---



对于每一个正奇数 $m$，我们构造一个序列 $d_{m, 1},d_{m, 2},\cdots d_{m, l_{m}}$ 使得 $d_{m, 1}=1, d_{m,l_{m}}=m$ 且 $\forall\ i\in[1, l_m-1], \exist\ t\in \mathbb{N}, d_{m, i}+d_{m, i+1}=2^t$。构造规则如下：

$m=1$ 时，构造 $l_1 = 1, d_{1, 1}=1$ 即可。

当 $m\neq 1$ 时，记 $2^p < m <2^{p+1}(p \in \mathbb N)$，则令 $l_m = l_{2^{p+1}-m}+1, d_{m, i}=d_{2^{p+1}-m, i}(i = 1, 2,\cdots l_{2^{p+1}-m})，d_{m, l_m} = m$ 即可。不难由第二数学归纳法得出这样的序列是符合要求的。

我们令 $(a_i)=(d_{m, 1}, d_{m, 2}, \cdots d_{m, l_m-1}, d_{m, l_m}, d_{m, l_m-1}, \cdots d_{m, 2}, d_{m, 1})$。由 $d_m$ 序列的定义可知 $\prod\limits_{i=1}^{2l_m-1}(a_i+a_{i+1})=2^{2t+1}$ 对某个 $t \in \mathbb N$ 成立。

下面我们说明：这样的 $(a_i)$ 序列是满足 $\exist\ a_j=m$ 以及题设条件，且序列长度最小的序列。

首先，由 **Lemma 3**，序列中必然存在 $1$，不妨设 $a_1 = 1$。

我们只需要说明序列 $d_m$ 是满足首项和尾项分别为 $1, m$ 且相邻两项之和均为 $2$ 的幂次的最短序列即可。

考虑倒数第二个数 $c$。记 $2^{p} < m < 2^{p+1}$，$m+c =2^q$。那么 $q \ge p+1$。若 $q=p+1$，则可以归纳到 $2^{p+1}-m$ 的情况，命题成立。若 $q \ge p+2$，则易得 $c > m$，再类比 **Lemma 3** 中说明 $a_i$ 严格单调递增的过程可知 此时序列严格单调递减，显然矛盾！

---

下面是题目做法。

记 $m = 2^{f}\cdot g$，其中 $g$ 为奇数。

首先，$n$ 为偶数时，由 **Lemma 1** 知直接输出 `NO` 即可。

否则，$n$ 为奇数。不难得知，若存在构造，则 $a_1, a_2,\cdots a_n$ 分解质因数后 $2$ 的指数是相同的且均为 $f$。若 $2\nmid f$，记 $a_i'=\dfrac{a_i}{2^f}$，那么 $\prod\limits_{i=1}^{n}(a_i'+a_{i+1}')=2^{2t'}(t'\in\mathbb N)$。由 **Lemma 2** 知直接输出 `NO` 即可。

若 $2\mid f$，我们对于 $g$ 递归构造 $d_g$，若 $n < 2l_g-1$ 则无法构造。若 $n \ge 2l_g-1$，我们把前 $2l_g-1$ 个数取作 $d_{g, i}\times2^f$，剩下未填完的数全部填成 $2^f$ 即可。不难发现这种构造方法可行。

over，时间复杂度为 $\mathcal O(T\log m)$。

```cpp
#include <cstdio>
using namespace std;
#define ll long long
#define rep(i, x, y) for(int i = x; i <= y; ++i)
#define per(i, x, y) for(int i = x; i >= y; --i)
inline ll read(){
    ll x = 0, f = 1; char ch = getchar();
    while(ch < '0' || ch > '9'){ if(ch == '-') f = -1; ch = getchar(); }
    while(ch >= '0' && ch <= '9'){ x = x * 10ll + (ch ^ 48); ch = getchar(); }
    return x * f;
}
const int N = 1000010;
ll pw[64], m; int n;
inline void mian(){
	n = read(); m = read();
	if((n & 1) ^ 1){ puts("NO"); return; }
	int cnt = 0; ll x = m;
	while((x & 1) ^ 1) ++cnt, x >>= 1;
	if(cnt & 1){ puts("NO"); return; }
	int len = 0; per(i, 62, 2) if(2ll * x > pw[i]) ++len, x = pw[i] - x;
	puts(2 * len + 1 <= n ? "YES" : "NO"); return;
}
int main(){
	pw[0] = 1ll; rep(i, 1, 62) pw[i] = 2ll * pw[i - 1];
	int qwq = read(); while(qwq--) mian(); return 0;
}
```
