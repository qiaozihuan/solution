一个自然的想法是：

- 枚举 $S$ 表示 character card 里有啥，$T$ 表示 music card 里有啥。
- 要求 $\forall i \in [1, k], (a_i \in S, b_i \in T) \lor (a_i \in T, b_i \in S)$。
- 满足条件时，对答案产生 $\dbinom{n_1 - 1}{|S| - 1} \cdot \dbinom{n_2 - 1}{|T| - 1}$ 的贡献。

但直接做的时间复杂度为 $O(\sum 4^m k)$，显然不能通过。

------

考虑更为精细地**拆分** $S, T$ 以便讨论：

- $A = S \cap T$。
- $B = S - A, C = S - B$。
- $D = \{1, \cdots, m\} - (S \cup T)$。

注意到若 $a_i \in D \lor b_i \in D$，则一定不合法。

这启发我们将那些没有作为 $a_i, b_i$ 出现的 card 抓出来，设其集合为 $D_0$，令 $U = \{1, \cdots, m\} - D_0$，则我们要求 $U \subseteq (S \cup T)$。

注意到 $D_0$ 中的项对方案合法性**无影响**，考虑将它们拿掉、最后再来任选，即：

- $A_0 = S_0 \cap T_0$。
- $B_0 = S_0 - A_0, C_0 = S_0 - B_0$。
- $S_0 \cup T_0 = U$。
- 满足条件时，对答案产生 $\dbinom{n_1 + |D_0| - 1}{|S_0| + |D_0| - 1} \cdot \dbinom{n_2 + |D_0| - 1}{|T_0| + |D_0| - 1}$ 的贡献。

现在我们尝试化简条件：

- 若 $a_i, b_i \in B_0$ 或 $a_i, b_i \in C_0$，则两者不可能各在两边出现，不合法。
- 否则……好像就可以了？

我们记 $P(V)$ 表示 $\not\exists i \in [1, k], \text{s.t. } a_i \in V \land b_i \in V$。

又由于 $|S_0| + |D_0| = m - |C_0|, |T_0| + |D_0| = m - |B_0|$，我们可以将答案化简为：

$$
\sum_{B_0 \cup C_0 \subseteq U, B_0 \cap C_0 = \emptyset} [P(B_0) \land P(C_0)] \dbinom{n_1 + |D_0| - 1}{m - |C_0| - 1} \cdot \dbinom{n_2 + |D_0| - 1}{m - |B_0| - 1}
$$

对 $[P(C_0)] \dbinom{n_1 + |D_0| - 1}{m - |C_0| - 1}$ 做高维前缀和，枚举 $B_0$ 统计答案即可。

时间复杂度为 $O(\sum 2^m k)$，可以通过。

~~优化到 $O(\sum 2^m m)$ 的方法是显然的，但我懒得改了。~~

代码：
```cpp
#include <stdio.h>

const int N = 20, M = 400 + 1, K = 1 << N, mod = 1e9 + 7;
int inv[N + 1], lsh[N + 1], a[M], b[M], comb1[N + 1], comb2[N + 1], f[K], g[K];
bool mark[K];

void init1(){
	inv[1] = 1;
	for (int i = 2; i <= N; i++){
		inv[i] = mod - 1ll * (mod / i) * inv[mod % i] % mod;
	}
}

void init2(int n, int m, int comb[]){
	comb[0] = 1;
	for (int i = 1; i <= m; i++){
		comb[i] = 1ll * comb[i - 1] * (n - i + 1) % mod * inv[i] % mod;
	}
}

void add(int &x, int y){
	if ((x += y) >= mod) x -= mod;
}

int main(){
	int t;
	scanf("%d", &t);
	init1();
	for (int i = 1; i <= t; i++){
		int n1, n2, m, k, cnt = 0, full, ans = 0;
		scanf("%d %d %d %d", &n1, &n2, &m, &k);
		for (int j = 1; j <= m; j++){
			lsh[j] = 0;
		}
		for (int j = 1; j <= k; j++){
			scanf("%d %d", &a[j], &b[j]);
			if (lsh[a[j]] == 0) lsh[a[j]] = ++cnt;
			a[j] = lsh[a[j]];
			if (lsh[b[j]] == 0) lsh[b[j]] = ++cnt;
			b[j] = lsh[b[j]];
		}
		init2(n2 + (m - cnt) - 1, m, comb1);
		init2(n1 + (m - cnt) - 1, m, comb2);
		full = (1 << cnt) - 1;
		for (int j = 0; j <= full; j++){
			mark[j] = true;
			for (int x = 1; x <= k; x++){
				if ((j >> (a[x] - 1) & 1) && (j >> (b[x] - 1) & 1)){
					mark[j] = false;
					break;
				}
			}
		}
		for (int j = 0; j <= full; j++){
			if (!mark[j]){
				f[j] = g[j] = 0;
			} else {
				int x = m - __builtin_popcount(j) - 1;
				f[j] = comb1[x];
				g[j] = comb2[x];
			}
		}
		for (int j = 1; j <= cnt; j++){
			for (int k = 0; k <= full; k++){
				if (k >> (j - 1) & 1) add(g[k], g[k ^ (1 << (j - 1))]);
			}
		}
		for (int j = 0; j <= full; j++){
			ans = (ans + 1ll * f[j] * g[full ^ j]) % mod;
		}
		printf("%d\n", ans);
	}
	return 0;
}
```
