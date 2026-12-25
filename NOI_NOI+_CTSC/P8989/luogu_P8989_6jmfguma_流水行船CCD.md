模拟赛考到了，推出 $E$ 的式子，但猜错贪心结论。

## 思路

首先特判 $n=1$ 的情况，此时答案为 $0$。由于本题变量太多，考虑分析新增的边的特征和共性。

- **观察 1**：新增的边一定形如 $i \to 1$。

感性理解：因为你希望它走的更远，显然你每个点让他绕回 $1$ 是最远的。

有了**观察 1** 之后，此时 $1 \to n$ 的步数期望仅跟每一个点的新增度数有关，不妨设一个点的新增度数为 $d_i$，接下来考虑列出答案 $E$ 的式子。

设 $p_i$ 为从 $1$ 至 $i$ 不走回头路的概率，则有：

$$
p_i = \prod_{j=1}^{i-1} \frac{1}{d_j+1}
$$

发现从 $1$ 走到 $n$ 的路径是若干个圈+一条路径，枚举第一次在哪里走回头路形成圈，不难列出步数的期望 $E$ 的式子：

$$
\begin{aligned}
E &= p_n(n-1) + \sum_{i=1}^{n-1} p_i\frac{d_i}{d_i+1}(i+E)\\
&= p_n(n-1) + (1-p_n)E + \sum_{i=1}^{n-1} p_i\frac{d_i}{d_i+1}i\\
&= (n-1) +\sum_{i=1}^{n-1} \frac{p_i}{p_n}\frac{i\cdot d_i}{d_i+1}\\
&= (n-1)+\sum_{i=1}^{n-1}i\cdot d_i \prod_{j=i+1}^{n-1}(d_j+1)
\end{aligned}
$$

虽然该式子具有正确性，但与其他题解的式子 $E =\sum_{i=1}^{n-1} \prod_{j=i}^{n-1} (d_j+1)$ 不同，且更为复杂，难以化简。因此本题对于贪心结论的证明请详见其他题解。（我试图将该式子化简为题解中的式子，但失败了，有大佬会的可以私信教我）

注意到 $n,m$ 大的离谱，这提示我们去观察性质，大概率有一个贪心策略可以确定 $d$ 的值。

- **观察 2**：$d_i$ 非降。

感性理解：因为你越靠后连边可以让他绕的圈更大。

此时可以写一个暴力去枚举 $d$ 打表（~~我考场暴力程序错了~~），通过找规律不难发现最优的分配 $d$ 的策略是固定的，如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/534k7ww4.png)

- **观察 3**：当 $m\ge n-2$ 时最优的 $d$ 一定形如 $D-1,D,D,\cdots D,D+1,D+1,\cdots,D+1$，也就是把 $d$ 分为段内值相同的三段。

感性理解：因为我们希望 $d$ 尽可能的平均，这样可以最大化 $E$ 式子中的 $\prod$ 的值，但是 $1$ 实在太劣了（前面乘的系数 $i$ 只有 $1$），因此不如把 $d_1$ 的值分一些到后面去。提现到理性证明上，对应条件 $d_i-d_{i-1}\le1$，$d_1 \ne d_2$ 和 $d_{n-1}-d_1\le 2$，证明很复杂，在此不证了。

设这三段的 $d$ 值分别为 $d_{1,2,3}$，长度分别为 $l_{1,2,3}$，写出三段带权等比数列对答案的贡献，推式子/矩阵快速幂即可优化，这里选择推式子，过程如下：

- **Case 1**：

$$
\begin{aligned}
S_1 &= d_1 (d_2+1)^{l_2} (d_3+1)^{l_3}\\
\end{aligned}
$$

- **Case 2**：

$$
\begin{aligned}
S_2 &= d_2(d_3+1)^{l_3}\sum_{i=2}^{l_2+1}i\cdot (d_2+1)^{l_2+1-i} \\
令 S' &= \sum_{i=2}^{l_2+1}i\cdot (d_2+1)^{l_2+1-i} 则：\\
(d_2+1)S' &= \sum_{i=1}^{l_2}(i+1)\cdot(d_2+1)^{l_2+1-i}\\
(d_2+1)S'-S'&=2\cdot(d_2+1)^{l_2}-(l_2+1)+\sum_{i=2}^{l_2}(d_2+1)^{l_2+1-i}\\
S'&=\frac{1}{d_2}(2\cdot(d_2+1)^{l_2}-(l_2+1)+\frac{(d_2+1)^{l_2}-(d_2+1)}{d_2})\\
S_2&=(d_3+1)^{l_3}(2\cdot(d_2+1)^{l_2}-(l_2+1)+\frac{(d_2+1)^{l_2}-(d_2+1)}{d_2})
\end{aligned}
$$

- **Case 3**：

$$
\begin{aligned}
S_3 &= d_3 \sum_{i=l_2+2}^{n-1} i(d_3+1)^{n-1-i}\\
(d_3+1)S_3 &= d_3 \sum_{i=l_2+1}^{n-2} (i+1)(d_3+1)^{n-1-i}\\
(d_3+1)S_3-S_3 &= d_3((l_2+2)(d_3+1)^{l_3}-(n-1)+\sum_{i=l_2+2}^{n-2} (d_3+1)^{n-1-i})\\
S_3 &= (l_2+2)(d_3+1)^{l_3}-(n-1)+\frac{(d_3+1)^{l_3}-(d_3+1)}{d_3}
\end{aligned}
$$

注意特判 $m<n-1$ 的情况，此时 $d$ 数组是一段长度为 $m$ 的后缀 $1$，由于答案的推导和上面类似，这里只给出原式子以及化简后的结果：

$$
\begin{aligned}
E &= (n-1)+\sum_{i=n-m}^{n-1}i\cdot 2^{n-1-i}\\ 
&= (n-m+1) \cdot 2^m - 2
\end{aligned}
$$

另：从这种特殊情况的式子就可以印证我推出的 $E$ 表达式和其他题解的 $E$ 表达式本质相同。

至此，可以在 $\mathcal{O}(T\log n)$ 时间内解决。注意勤取模，$d_{1,2,3},l_{1,2,3}$ 都有可能在 $[0,10^{18}]$ 范围中。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace fast_IO{
#define ld cin
#define jyt cout
} using namespace fast_IO;
#define ll long long
#define ull unsigned long long
#define REP(i, l, r) for (int i = l; i <= r; ++i)
#define PER(i, l, r) for (int i = l; i >= r; --i)
#define bitcount(x) __builtin_popcount(x)
#define int long long
const int N = 5e5 + 7;
const ll inf = 2e18 + 7;
namespace JoKing {
    int T, n, m, P, d[N];
    inline ll qpow(ll x, ll y) {ll R = 1; x %= P; for (; y; (x *= x) %= P, y >>= 1ll) if (y & 1ll) (R *= x) %= P; return R;}
    signed main() { srand(time(0));
    	ld >> T;
		while (T--) {
			ld >> n >> m >> P;
			if (n == 1) {jyt << "0\n"; continue;}
			if (n <= 100 && m <= 30000) {
				int tot = n - 1, flag = 1;
				REP(i, 1, n) d[i] = 0;
				while (m) {
					if (flag && tot == 1) {flag = 0, tot = n - 1;}
					++d[tot], --m, tot = (tot == 1 ? n - 1 : tot - 1);
				}
				if (d[2] - d[1] == 2) ++d[1], --d[2];
				ll Ans = n - 1, Mul = 1;
				PER(i, n - 1, 1) {
					(Ans += (ll)i * d[i] % P * Mul) %= P;
					(Mul *= (d[i] + 1)) %= P; 
				}
				jyt << Ans << '\n';
			} else if (m < n - 1) {
				// (n - m + 1) * 2 ^ m - 2ll
				jyt << ((n - m + 1) * qpow(2ll, m) % P - 2ll + P) % P << '\n';		
			} else {
				m -= (n - 2);
				ll d2 = m / (n - 1) + 1, d1 = d2 - 1, d3 = d2 + 1, len3 = m % (n - 1), len2 = n - 2 - len3;
				// 1: d2-1:
				// 2: d2+0:
				// 3: d2+1:
				ll Ans1 = (d1 % P) * qpow(d2 + 1, len2) % P * qpow(d3 + 1, len3) % P;
				ll Ans2 = qpow(d3 + 1, len3) * ((2ll * qpow(d2 + 1, len2) % P - (len2 % P + 1) + P + (qpow(d2 + 1, len2) - (d2 % P + 1) + P) * qpow(d2, P - 2) % P) % P) % P; 
				ll Ans3 = ((len2 % P + 2ll) * qpow(d3 + 1, len3) % P - (n - 1) + P + (qpow(d3 + 1, len3) - (d3 % P + 1) + P) * qpow(d3, P - 2) % P) % P;
                jyt << ((n - 1) + Ans1 + Ans2 + Ans3) % P << '\n';
			}
		}	
		return 0; 	
    }
}
signed main() {
#ifdef WYY
    freopen("files/code.in", "r", stdin);
    freopen("files/code.out", "w", stdout);
    freopen("files/code.err", "w", stderr);
#endif
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    JoKing::main(); return 0;
}
```
