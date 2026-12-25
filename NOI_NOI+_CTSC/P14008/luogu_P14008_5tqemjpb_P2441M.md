## 题意

对于一个序列，定义其权值为其所有极长颜色段的长度的平方和。有长度为 $n$ 的序列 $a$，其中 $a_i$ 在 $[l_i,r_i]$ 内等概率随机生成，求 $a$ 的期望权值，答案对 $998244353$ 取模。$1\leq n\leq 2\times 10^6$，$1\leq l_i\leq r_i\leq 9\times 10^8$。

## 题解

赛时想错方向了，写了完全没有前途的 $\mathcal{O}(n\log{n})$ 做法。感觉想对方向就非常板了。

直接考虑序列权值的组合意义，不难看出其实就是对有序二元组 $(l,r)$ 计数，使得 $a[\min(l,r),\max(l,r)]$ 中所有元素相同。

容易得到 $\mathcal{O}(n^2)$ 的做法：设 $p_i=\dfrac{1}{r_i-l_i+1}$。固定左端点 $L$，枚举 $R=L,\cdots,n$，求出 $[L,R]$ 内所有取值区间的交集，也就是维护 $l'=\max\limits_{i=L}^Rl_i,r'=\min\limits_{i=L}^Rr_i$。那么 $[L,R]$ 中所有元素相同的概率就是

$$
\max(r'-l'+1,0)\prod_{i=L}^Rp_i
$$

$\mathcal{O}(n)$ 预处理 $p_i$ 的前缀积 $pre$ 和前缀积的逆元 $pre^{-1}$ 即可 $\mathcal{O}(1)$ 计算上式。

这样求出的答案 $ans$ 只考虑了 $l\leq r$ 的二元组，实际答案应该是 $2ans-n$。

考虑优化。化一下我们要计算的式子：

$$
\begin{align*}
&\sum_{L=1}^n\sum_{R=L}^n\max\left(\min_{i=L}^Rr_i-\max_{i=L}^Rl_i+1,0\right)\frac{pre_{R}}{pre_{L-1}}\\
=&\sum_{L=1}^npre_{L-1}^{-1}\sum_{R=L}^n\max\left(\min_{i=L}^Rr_i-\max_{i=L}^Rl_i+1,0\right)pre_{R}
\end{align*}
$$

这个对 $0$ 取 $\max$ 有点恶心，不妨先考虑没有这个对 $0$ 取 $\max$ 怎么做。这就是典中典了，对 $L$ 从大到小扫描线，维护第二个 $\sum$ 的值。前缀 $\min/\max$ 相关，我们开两个单调栈，弹栈/加入数时对应加减贡献即可，需要预处理 $pre$ 的后缀和数组 $S$。

考虑加上这个对 $0$ 取 $\max$ 怎么做。不难发现当 $L$ 固定时，交集长度关于 $R$ 单调不增，所以被取 $\max$ 影响到的 $R$ 必然是一段后缀，而当 $L$ 减小时，这个后缀的起点必然不会右移。由此自然地考虑把单调栈改成单调队列。具体来说，令 $P,Q$ 分别表示处理 $r,l$ 的单调队列，里面存下标。我们用 $P_{hd_P-1}=Q_{hd_Q-1}=p$ 表示这个后缀的起点，初始时 $p=n+1$，然后不断执行以下操作直到 $r_{P_{hd_P}}\geq l_{Q_{hd_Q}}$：

- 删去 $[\max(P_{hd_P},Q_{hd_Q}),p-1]$ 这一段的贡献。
- 在两个单调队列上弹出该段。先令 $p\leftarrow \max(P_{hd_P},Q_{hd_Q})$，然后弹出 $P_{hd_P},Q_{hd_Q}$ 中的较大者，若相等则两者都弹出。注意更新 $p$ 时需要对应更新 $P_{hd_P-1}$ 和 $Q_{hd_Q-1}$。

可以结合代码理解。

时间复杂度 $\mathcal{O}(n)$。

## 代码

```cpp
#include <iostream>

using namespace std;

typedef long long ll;
typedef pair<int, int> pii;
const int N = 2e6 + 5, MOD = 998244353;

inline int add(int x, int y) { return x += y, x >= MOD ? x - MOD : x; }
inline int sub(int x, int y) { return x -= y, x < 0 ? x + MOD : x; }
inline void cadd(int &x, int y) { x += y, x < MOD || (x -= MOD); }
inline void csub(int &x, int y) { x -= y, x < 0 && (x += MOD); }

int n, sum, ans, l[N], r[N], pre1[N], pre2[N], S[N], a[N];
int hd1, tl1, q1[N], hd2, tl2, q2[N];

inline int qpow(int a, int b) {
	int res = 1;
	for (; b; b >>= 1) {
		if (b & 1) res = (ll)res * a % MOD;
		a = (ll)a * a % MOD;
	}
	return res;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> n;
    for (int i = 1; i <= n; ++i) cin >> l[i] >> r[i];
    pre2[0] = 1;
    for (int i = 1; i <= n; ++i) pre2[i] = (ll)pre2[i - 1] * (r[i] - l[i] + 1) % MOD;
    pre1[n] = qpow(pre2[n], MOD - 2);
    for (int i = n - 1; ~i; --i) pre1[i] = (ll)pre1[i + 1] * (r[i + 1] - l[i + 1] + 1) % MOD;
    for (int i = n; i; --i) S[i] = add(S[i + 1], pre1[i]);
    hd1 = hd2 = 1, tl1 = tl2 = 0, q1[0] = q2[0] = n + 1;
    for (int i = n; i; --i) {
    	cadd(sum, pre1[i]);
    	while (hd1 <= tl1 && r[q1[tl1]] >= r[i]) csub(sum, (ll)r[q1[tl1]] * sub(S[q1[tl1]], S[q1[tl1 - 1]]) % MOD), --tl1;
    	q1[++tl1] = i, cadd(sum, (ll)r[i] * sub(S[i], S[q1[tl1 - 1]]) % MOD);
    	while (hd2 <= tl2 && l[q2[tl2]] <= l[i]) cadd(sum, (ll)l[q2[tl2]] * sub(S[q2[tl2]], S[q2[tl2 - 1]]) % MOD), --tl2;
    	q2[++tl2] = i, csub(sum, (ll)l[i] * sub(S[i], S[q2[tl2 - 1]]) % MOD);
    	while (hd1 <= tl1 && hd2 <= tl2 && r[q1[hd1]] < l[q2[hd2]]) {
    		csub(sum, (ll)(sub(r[q1[hd1]], l[q2[hd2]]) + 1) * sub(S[max(q1[hd1], q2[hd2])], S[q1[hd1 - 1]]) % MOD);
    		if (q1[hd1] == q2[hd2]) ++hd1, ++hd2;
    		else if (q1[hd1] < q2[hd2]) q1[hd1 - 1] = q2[hd2++];
    		else q2[hd2 - 1] = q1[hd1++];
    	}
    	cadd(ans, (ll)sum * pre2[i - 1] % MOD);
    }
    cout << sub((ans << 1) % MOD, n);
    return 0;
}
```
