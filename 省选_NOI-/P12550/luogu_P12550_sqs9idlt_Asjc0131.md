# P12550 [UOI 2025] Reversal ABC 题解

  题目大意：给定一个长度为 $n$ 的由 $ABC$ 构成的字符串，每次交换可以交换相邻的 $AB$ 或 $BC$ 或 $CA$, 求最大的可交换次数。

  模拟赛出了这题，本人水平较差，耗时 $3h$ 完成。
  
  首先有结论 $1$， 存在一种字符串的划分，使得最优解有：

  + 每一段都是两种字符。
  + 不存在跨段的交换。

相当于是你观察正确答案的划分，每一段只有两种字符。

证明可以感性理解，假设交换完之后所有段都是**至多两种字符**，考虑归纳，不妨前面段结尾为 $A$：
  + 如果 $A$ 后面段交换完之后是 $B$，则后面段是 $AB$, 你交换了这个依然满足条件。
  + 如果后面也是 $A$, 同上。
  + 如果后面是 $C$, 根本换不了。

然后注意到**段的分割两侧不会是相同字符**。也很好理解，因为相同字符放在左侧和右侧的贡献都是和左右侧段的另一种字符相关，哪一侧贡献大会把这一段字符全都扔过去。

同时，也容易看出，两段如果能合并，那肯定合并更好（可以制造更多交换）。

那有这两个性质这个题就容易很多了，首先设 $dp[i]$ 代表前 $i$ 个字符的答案。

那么看 $dp[i]$ 能被哪些点贡献：

+ 分到只有自己颜色的段，考虑段 $AAA$ 和段 $AA$ 和 $A$ 没有本质区别，这个就是 $dp[i - 1]$。
+ 分到双色段，考虑剩下两个元素，只能和前面离自己近的那个颜色组段，这时候有两种情况，如下（最后一个 $ A$ 为当前 $i$）：

$$.....CAA...ABB.....A$$

+ 选到 $C$ 的下一位 $A$，即**选到底**。
+ 选到 $C$ 后的第一个 $B$，这样**保留**前面一些 $A$ 和 $C$ 组的**可能性**。
+ 如果选到中间，那么上一段划分还是只能到 $C$ 后面，此时，并段更优。

所以，一个 $dp[i]$ **只能有三个点有贡献**。

再来看一段内两种颜色能有多少贡献，显然是要让它排序分成两侧，以 $AB$ 为例，就可以看 $B$ 的起始位置之和减末位置之和，维护三种字母的**前缀位置和**和**前缀个数和**即可计算。

这个东西可以有容易的写法，但我只会分讨。

复杂度 $O(N)$.

# 代码
```cpp
#include <bits/stdc++.h>
#define N 1000010
#define il inline
using namespace std;
typedef long long ll;

il ll read() {
    ll x = 0, f = 1;
    char ch = getchar();
    while (!isdigit(ch) && ch != '-') ch = getchar();
    if (ch == '-') f = -1;
    else x = ch - '0';
    ch = getchar();
    while (isdigit(ch)) {
        x = (x << 1) + (x << 3) + ch - '0';
        ch = getchar();
    }
    return x * f;
}

ll _, n, dp[N];
ll preA[N], preB[N], preC[N];
ll nxtA[N], nxtB[N], nxtC[N];
ll cLA[N], cLB[N], cLC[N]; // 前缀位置和
ll cNA[N], cNB[N], cNC[N]; // 前缀个数和
ll p[N], nP;
string s;

int main() {
	_ = read();
	while (_--) {
		n = read(); cin >> s; s = " " + s;
		for (int i = 1; i <= n; ++i) {
			preA[i] = preA[i - 1];
			preB[i] = preB[i - 1];
			preC[i] = preC[i - 1];
			if (s[i] == 'A') preA[i] = i;
			if (s[i] == 'B') preB[i] = i;
			if (s[i] == 'C') preC[i] = i;
		}
		nxtA[n + 1] = nxtB[n + 1] = nxtC[n + 1] = n + 1;
		for (int i = n; i >= 0; --i) {
			nxtA[i] = nxtA[i + 1];
			nxtB[i] = nxtB[i + 1];
			nxtC[i] = nxtC[i + 1];
			if (s[i] == 'A') nxtA[i] = i;
			if (s[i] == 'B') nxtB[i] = i;
			if (s[i] == 'C') nxtC[i] = i;
		}
		for (int i = 1; i <= n; ++i) {
			cLA[i] = cLA[i - 1]; cNA[i] = cNA[i - 1];
			cLB[i] = cLB[i - 1]; cNB[i] = cNB[i - 1];
			cLC[i] = cLC[i - 1]; cNC[i] = cNC[i - 1];
			if (s[i] == 'A') cLA[i] += i, cNA[i]++;
			if (s[i] == 'B') cLB[i] += i, cNB[i]++;
			if (s[i] == 'C') cLC[i] += i, cNC[i]++;
		}
		dp[0] = 0;
		for (int i = 1; i <= n; ++i) {
			dp[i] = dp[i - 1];
			if (s[i] == 'A') {
				ll pC = preC[i], pB = preB[i];
				if (pC < pB) {
					ll rC = pC;
                    // 此处推柿子
					ll tmpA = cLB[i] - cLB[pC];
					ll tmpB = (pC) * (cNB[i] - cNB[pC]);
					ll tmpC = (cNB[i] - cNB[pC]) * (cNB[i] - cNB[pC] + 1) / 2;
					dp[i] = max(dp[i], dp[pC] + tmpA - tmpB - tmpC);
					if (s[rC + 1] == 'A') {
						pC = nxtB[rC] - 1;
						if (pC >= i) continue;
						tmpA = cLB[i] - cLB[pC];
						tmpB = (pC) * (cNB[i] - cNB[pC]);
						tmpC = (cNB[i] - cNB[pC]) * (cNB[i] - cNB[pC] + 1) / 2;
						dp[i] = max(dp[i], dp[pC] + tmpA - tmpB - tmpC);
					} else {
						pC = nxtA[rC] - 1;
						if (pC >= i) continue;
						tmpA = cLB[i] - cLB[pC];
						tmpB = (pC) * (cNB[i] - cNB[pC]);
						tmpC = (cNB[i] - cNB[pC]) * (cNB[i] - cNB[pC] + 1) / 2;
						dp[i] = max(dp[i], dp[pC] + tmpA - tmpB - tmpC);
					}
				} else {
					ll rB = pB;
					ll tmpA = cLA[i] - cLA[pB];
					ll tmpB = (pB) * (cNA[i] - cNA[pB]);
					ll tmpC = (cNA[i] - cNA[pB]) * (cNA[i] - cNA[pB] + 1) / 2;
					dp[i] = max(dp[i], dp[pB] + tmpA - tmpB - tmpC);
					if (s[rB + 1] == 'A') {
						pB = nxtC[rB] - 1;
						if (pB >= i) continue;
						tmpA = cLA[i] - cLA[pC];
						tmpB = (pB) * (cNA[i] - cNA[pB]);
						tmpC = (cNA[i] - cNA[pB]) * (cNA[i] - cNA[pB] + 1) / 2;
						dp[i] = max(dp[i], dp[pC] + tmpA - tmpB - tmpC);
					} else {
						pB = nxtA[rB] - 1;
						if (pB >= i) continue;
						tmpA = cLA[i] - cLA[pB];
						tmpB = (pB) * (cNA[i] - cNA[pB]);
						
						tmpC = (cNA[i] - cNA[pB]) * (cNA[i] - cNA[pB] + 1) / 2;
						dp[i] = max(dp[i], dp[pB] + tmpA - tmpB - tmpC);
					}
				}
			}
			if (s[i] == 'B') {
				ll pC = preC[i], pA = preA[i];
				if (pC < pA) {
					ll rC = pC;
					ll tmpA = cLB[i] - cLB[pC];
					ll tmpB = (pC) * (cNB[i] - cNB[pC]);
					ll tmpC = (cNB[i] - cNB[pC]) * (cNB[i] - cNB[pC] + 1) / 2;
					dp[i] = max(dp[i], dp[pC] + tmpA - tmpB - tmpC);
					if (s[rC + 1] == 'A') {
						pC = nxtB[rC + 1] - 1;
						if (pC >= i) continue;
						tmpA = cLB[i] - cLB[pC];
						tmpB = (pC) * (cNB[i] - cNB[pC]);
						tmpC = (cNB[i] - cNB[pC]) * (cNB[i] - cNB[pC] + 1) / 2;
						dp[i] = max(dp[i], dp[pC] + tmpA - tmpB - tmpC);
					} else {
						pC = nxtA[rC] - 1;
						if (pC >= i) continue;
						tmpA = cLB[i] - cLB[pC];
						tmpB = (pC) * (cNB[i] - cNB[pC]);
						tmpC = (cNB[i] - cNB[pC]) * (cNB[i] - cNB[pC] + 1) / 2;
						dp[i] = max(dp[i], dp[pC] + tmpA - tmpB - tmpC);
					}
				} else {
					ll rA = pA;
					ll tmpA = cLC[i] - cLC[pA];
					ll tmpB = (pA) * (cNC[i] - cNC[pA]);
					ll tmpC = (cNC[i] - cNC[pA]) * (cNC[i] - cNC[pA] + 1) / 2;
					dp[i] = max(dp[i], dp[pA] + tmpA - tmpB - tmpC);
					if (s[rA + 1] == 'B') {
						pA = nxtC[rA] - 1;
						if (pA >= i) continue;
						tmpA = cLC[i] - cLC[pC];
						tmpB = (pA) * (cNC[i] - cNC[pA]);
						tmpC = (cNC[i] - cNC[pA]) * (cNC[i] - cNC[pA] + 1) / 2;
						dp[i] = max(dp[i], dp[pC] + tmpA - tmpB - tmpC);
					} else {
						pA = nxtB[rA] - 1;
						if (pA >= i) continue;
						tmpA = cLC[i] - cLC[pA];
						tmpB = (pA) * (cNC[i] - cNC[pA]);
						tmpC = (cNC[i] - cNC[pA]) * (cNC[i] - cNC[pA] + 1) / 2;
						dp[i] = max(dp[i], dp[pA] + tmpA - tmpB - tmpC);
					}
				}
			}
			if (s[i] == 'C') {
				ll pA = preA[i], pB = preB[i];
				if (pA < pB) {
					ll rA = pA;
					ll tmpA = cLC[i] - cLC[pA];
					ll tmpB = (pA) * (cNC[i] - cNC[pA]);
					ll tmpC = (cNC[i] - cNC[pA]) * (cNC[i] - cNC[pA] + 1) / 2;
					dp[i] = max(dp[i], dp[pA] + tmpA - tmpB - tmpC);
					if (s[rA + 1] == 'B') {
						pA = nxtC[rA] - 1;
						if (pA >= i) continue;
						tmpA = cLC[i] - cLC[pA];
						tmpB = (pA) * (cNC[i] - cNC[pA]);
						tmpC = (cNC[i] - cNC[pA]) * (cNC[i] - cNC[pA] + 1) / 2;
						dp[i] = max(dp[i], dp[pA] + tmpA - tmpB - tmpC);
					} else {
						pA = nxtB[rA] - 1;
						if (pA >= i) continue;
						tmpA = cLC[i] - cLC[pA];
						tmpB = (pA) * (cNC[i] - cNC[pA]);
						tmpC = (cNC[i] - cNC[pA]) * (cNC[i] - cNC[pA] + 1) / 2;
						dp[i] = max(dp[i], dp[pA] + tmpA - tmpB - tmpC);
					}
				} else {
					ll rB = pB;
					ll tmpA = cLA[i] - cLA[pB];
					ll tmpB = (pB) * (cNA[i] - cNA[pB]);
					ll tmpC = (cNA[i] - cNA[pB]) * (cNA[i] - cNA[pB] + 1) / 2;
					dp[i] = max(dp[i], dp[pB] + tmpA - tmpB - tmpC);
					if (s[rB + 1] == 'A') {
						pB = nxtC[rB] - 1;
						if (pB >= i) continue;
						tmpA = cLA[i] - cLA[pB];
						tmpB = (pB) * (cNA[i] - cNA[pB]);
						tmpC = (cNA[i] - cNA[pB]) * (cNA[i] - cNA[pB] + 1) / 2;
						dp[i] = max(dp[i], dp[pB] + tmpA - tmpB - tmpC);
					} else {
						pB = nxtA[rB] - 1;
						if (pB >= i) continue;
						tmpB = (pB) * (cNA[i] - cNA[pB]);
						tmpC = (cNA[i] - cNA[pB]) * (cNA[i] - cNA[pB] + 1) / 2;
						dp[i] = max(dp[i], dp[pB] + tmpA - tmpB - tmpC);
					}
				}
			}
		}
		p[++nP] = dp[n];
		cout << dp[n] << "\n"; 
	}
	return 0;
}

```


赛时吃了 $3h$，差点趋势。
