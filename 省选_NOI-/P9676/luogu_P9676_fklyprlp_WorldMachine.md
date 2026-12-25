怎么这种水题都不会做啊。

首先发现如果之前训练过一个技能 $x$，那么我们之后一定不会让它的熟练度变为 $0$，否则一定不优于从来没训练过 $x$，将训练 $x$ 的时间腾出来训练别的技能（错解不优）。

这样可以写出 $\mathcal O(n^3)$ 的 DP：设 $f_{i,0/1/2,j,k}$ 表示当前到了第 $i$ 天，今天选的是技能 $0/1/2$，剩下两个（按照 $\bmod 3$ 意义下递增顺序）已经有 $j$ 天和 $k$ 天没有训练了。特别地，若 $j=0$ 或 $k=0$，表示对应的技能从未训练过。转移是容易的。

考虑进一步压缩状态，发现一个技能训练后如果鸽得太久也不优。假设一个技能超过 $2t$ 天没有训练，该技能的熟练度会减少 $\dfrac{2t(2t+1)}{2}=2t^2+t$；而选择中间的那一天由原先的技能改为该技能，假设原本这天总熟练度的增加量为 $d$，那么减少量为 $d+2\cdot\dfrac{t(t+1)}{2}=d+t^2+t$，为使得更改后不劣，联立解得 $t\ge\sqrt d$。因此 $j,k$ 两维只需要到 $2\sqrt V$ 即可涵盖最优解。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1005, M = 205;
int T, n, a[N][3], f[2][3][M][M];
void solve() {
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) for (int j = 0; j < 3; j++) scanf("%d", &a[i][j]);
	memset(f[0], 0, sizeof(f[0]));
	for (int i = 1, o = 1, p = 0; i <= n; i++, swap(o, p)) {
		memset(f[o], 0, sizeof(f[o])); int u = min(i - 1, 200);
		for (int j = 0; j < 3; j++) for (int k = 0; k <= u; k++) for (int l = 0; l <= u; l++) {
			int _k = k + !!k, _l = l + !!l;
			f[o][j][_k][_l] = max(f[o][j][_k][_l], f[p][j][k][l] + a[i][j] - _k - _l);
			f[o][(j + 1) % 3][_l][1] = max(f[o][(j + 1) % 3][_l][1], f[p][j][k][l] + a[i][(j + 1) % 3] - _l - 1);
			f[o][(j + 2) % 3][1][_k] = max(f[o][(j + 2) % 3][1][_k], f[p][j][k][l] + a[i][(j + 2) % 3] - 1 - _k);
		}
	}
	int ans = 0;
	for (int i = 0; i < 3; i++) for (int j = 0; j <= 200; j++) for (int k = 0; k <= 200; k++) ans = max(ans, f[n & 1][i][j][k]);
	printf("%d\n", ans);
}
int main() { scanf("%d", &T); while (T--) solve(); }
```
