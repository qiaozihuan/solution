不理解为什么都要转化成 $f(T)\geq k$。

对于固定的 $T$，设其中有 $c$ 个 $\texttt{A}$，不难发现一定存在一种最优方案，使得所有选出来的 $\texttt{ABA}$ 子序列的左端点来自前 $\left\lfloor\dfrac c2\right\rfloor$ 个 $\texttt{A}$，右端点来自后 $\left\lfloor\dfrac c2\right\rfloor$ 个 $\texttt{A}$。

考虑据此贪心，分成左右两部分扫。

扫左侧时，维护 $(a,b)$ 表示当前出现了 $a$ 个 $\texttt{A}$，匹配了 $b$ 个 $\texttt{AB}$。扫到一个 $\texttt{A}$ 时，令 $(a,b)\to(a+1,b)$；扫到一个 $\texttt{B}$ 时，令 $(a,b)\to(a,\min(b+1,a))$。

扫右侧时，改为维护 $(a,b)$ 表示右侧还需要出现 $a$ 个 $\texttt{A}$，有 $b$ 个可供使用的 $\texttt{AB}$。扫到一个 $\texttt{B}$ 时，还是令 $(a,b)\to(a,\min(b+1,a))$；扫到一个 $\texttt{A}$ 时，要求 $a>0$，若 $b>0$ 则可以配成一个 $\texttt{ABA}$ 子序列，因此我们令 $ans\gets ans+[b>0]$，$(a,b)\to(a-1,\max(b-1,0))$ 即可。

这个就很方便 DP 了。令 $f_{a,b}$ 表示当前在扫左侧，状态为 $(a,b)$ 的方案数，$g_{a,b}$ 表示当前在扫右侧，状态为 $(a,b)$ 的方案数，$h_{a,b}$ 表示当前在扫右侧，状态为 $(a,b)$ 的答案总和。转移加入一个字符时，按照上述贪心做同类型间的转移，还要考虑加入一个 $\texttt{A}$ 时从左侧切换到右侧，注意这个切换的 $\texttt{A}$ 可以因为 $c$ 是奇数而被忽略。

时间复杂度为 $\mathcal{O}(n^3)$。考虑到第 $i$ 个字符时，有 $a\leq\min(i,n-i)$，$b\leq \min(a,i-a)$，所以实际上常数很小，可以通过。

:::success[主要代码]

```cpp
int n;
string s;
mint f[2][MAXN >> 1][MAXN >> 1], g[2][MAXN >> 1][MAXN >> 1], h[2][MAXN >> 1][MAXN >> 1];

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	
	cin >> s;
	n = s.size();

	f[0][0][0] = 1;
	for (int i = 1; i <= n; ++i) {
		int cur = i & 1, prv = cur ^ 1;
		int limA = min(i - 1, n - i + 1), nlimA = min(i, n - i);
		for (int a = 0; a <= nlimA; ++a) {
			int nlimB = min(a, i - a);
			fill(f[cur][a], f[cur][a] + nlimB + 1, 0);
			fill(g[cur][a], g[cur][a] + nlimB + 1, 0);
			fill(h[cur][a], h[cur][a] + nlimB + 1, 0);
		}

		bool A = s[i - 1] != 'B', B = s[i - 1] != 'A';
		for (int a = 0; a <= limA; ++a) {
			int limB = min(a, i - 1 - a);
			for (int b = 0; b <= limB; ++b) {
				if (A) {
					f[cur][a + 1][b] += f[prv][a][b];
					if (a) {
						g[cur][a - 1][max(b - 1, 0)] += g[prv][a][b];
						h[cur][a - 1][max(b - 1, 0)] += h[prv][a][b] + (b ? g[prv][a][b] : 0);
						g[cur][a - 1][max(b - 1, 0)] += f[prv][a][b];
						h[cur][a - 1][max(b - 1, 0)] += b ? f[prv][a][b] : 0;
					}
					g[cur][a][b] += f[prv][a][b];
				}
				if (B) {
					f[cur][a][min(b + 1, a)] += f[prv][a][b];
					g[cur][a][min(b + 1, a)] += g[prv][a][b];
					h[cur][a][min(b + 1, a)] += h[prv][a][b];
				}
			}
		}
	}

	cout << h[n & 1][0][0];
	
	return 0;
}
```

:::
