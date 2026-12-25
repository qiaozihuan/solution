~~模拟赛考 runs，于是学 runs，于是学 Lyndon 分解。~~

## Lyndon Word

首先，我们先要知道什么是 Lyndon Word。

> 若字符串 $S$ 的所有严格后缀（即不等于 $S$ 的后缀）都大于 $S$，则称 $S$ 为 **Lyndon Word**。

为了后面好证明先规范几个符号。

- 对于字符串 $A$ 和 $B$，$AB$ 即将 $A$ 和 $B$ 拼接后形成的字符串，$A^k$ 为将 $A$ 重复拼接 $k$ 次后形成的字符串。
- 对于字符串 $A$ 和 $B$，$A < B$ 表示 $A$ 的字典序小于 $B$。
- 对于字符串 $A$，$A[i]$ 表示其第 $i$ 位的字符。

在知道 Lyndon 分解之前，我们还需要几个定理。

- **定理 1**：对于任意一个 Lyndon Word $S = AB$（$A$ 与 $B$ 均非空），都有 $A < B$。

  **证明**：我们知道 $AB < B$（Lyndon Word 的定义），$A < AB$，则 $A < AB < B$，证毕。
  
- **定理 2**：对于四个字符串 $A,B,C,D$，若 $A < B$ 且 $A$ 不为 $B$ 的前缀，则 $AC < BD$。

  **证明**：比较显然，因为 $A < B$ 且 $A$ 不为 $B$ 的前缀，则存在一个 $i$ 使得 $A[i] < B[i]$，则无论后面的字符串长啥样，都有前一个字符串小于后一个字符串，则自然可以在后面加字符。

- **定理 3**：对于两个 Lyndon Word $A,B$，若有 $A < B$，则 $AB$ 是 Lyndon Word。

  **证明**：假设 $A, B$ 的严格后缀分别为 $A', B'$，因为 $A < A'$，由定理 2 得，$AB < A'B$，因为 $A < B < B'$，则 $AB < B'$，又因为 $A < B$，则 $AB$ 是 Lyndon Word。（其所有严格后缀都小于其本身）

## Lyndon 分解的性质

首先我们要知道什么是 Lyndon 分解
> 字符串 $S$ 的 Lyndon 分解就是将其分解成 $s_1, s_2, \cdots, s_n$，其中 $s_i$ 为 Lyndon Word 且有 $s_1 \geq s_2 \geq \cdots \geq s_n$。

一个字符串的 Lyndon 分解是唯一的，且任意一个字符串皆有 Lyndon 分解，下面证一下。

- 对于 Lyndon 分解一定存在，我们可以把一个长为 $n$ 的字符串 $S$ 先分解成 $n$ 个字符，设为 $s_1,s_2,\cdots, s_n$，对于任意两个相邻的字符串，若存在 $s_{i - 1} <s_i$，则将两个字符串合并，由于定理 3 得知，合并后的字符串一定是 Lyndon Word，则最后一定剩下的字符串一定满足 $s_1 \geq s_2 \geq \cdots \geq s_m$ 且都为 $Lyndon Word$，此时的 $m$ 个字符串就是 Lyndon Word。

- 对于 Lyndon 分解唯一，可以考虑反证，留给读者自己思考。~~（其实是太懒了懒得写，啥时候兴致大发来补了它）~~

## 求 Lyndon 分解

根据 Lyndon Word 分解是唯一的证明，我们可以得到一个做法，即每次从头到尾开始合并，如果一次扫描没有合并任何两个字符串，则退出。

但是此时的时间复杂度并不是很优，考虑其他做法。

有一种 $O(n)$ 的做法，名叫 **Duval**。

对于一个字符串 $S$，我们从前往后一个一个考虑。

假设我们考虑完前 $i-1$ 个字符，$[1,p-1]$ 的字符串已经分解完成，我们将 $[p,i-1]$ 中的字符串形式为 $u^ku'$。（其中，$u$ 是Lyndon Word，$u'$ 是 $u$ 的前缀）在往后考虑的过程中，我们要一直维护这个形式。

接下来考虑第 $i$ 个字符，我们设 $j=(i-p) \% |U| + 1$，即是将他拼接到 $u'$ 后对应 $u$ 的哪个字符。

有三种情况。

- 若是第 $i$ 个字符与 $u'$ 拼接后还是 $u$ 的前缀，即 $S[i] = u[j]$，此时直接继续维护 $u^ku'$ 的形式就好了。
- 若 $S[i] < u[j]$，此时则有 $u's[i] < u$，对于后面拼接任意一个字符串 $t$，由于定理 2，得到 $u's[i]t < u^ku's[i]t$，所以不可能为 Lyndon Word。此时前面 $k$ 个 $u$ 即是已经分好的 Lyndon Word，我们直接将其记录下来，然后将 $p$ 加上 $k|u|$，并且 $i$ 重新从 $p$ 开始考虑。
- 若 $S[i] > u[j]$，由定理 得 $u's[i]$ 是一个 Lyndon Word，又因为 $u < u's[i]$，所以我们可以将这些字符串全部合并，变成一个新的 Lyndon Word。

于是，你就会了 **Duval** 了。

接下来，回到这一题，会发现这道题就是板子。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
char s[5000005];
int n, ans;
int main() {
	scanf("%s", s + 1), n = strlen(s + 1);
	s[n + 1] = -1e9;
	for (int i = 2, p = 1, len = 1, k = 1; i <= n + 1; ) {
		int j = (i - p) % len + p;
		if (s[i] == s[j])
			i++;
		else if (s[i] > s[j])
			len = i - p + 1, i++;
		else {
			for (; p + len <= i; p += len)
				ans = ans ^ (p + len - 1);
			i = p + 1, len = 1;
		}
	}
	printf("%d\n", ans);
	return 0;
}
```

参考资料：

- [《Lyndon & Runs》- command_block](https://www.luogu.com/article/d4y3zqqv)
