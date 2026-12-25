# 题解：P9019

先考虑如何找到一条最短路。可以从 $a$ 拖拉机开始，每次贪心跳到其右侧最远的能够到的拖拉机，直到可以直接跳到 $b$。则在询问前对每个拖拉机 $i$ 预处理它最远要跳到的位置，并施展倍增，询问时可在 $\operatorname{O}(n\log n)$ 求出第一问。

第二问难度陡增。先想象最“极端”的两条最短路是谁？显然是按照上述贪心方法从 $a$ 跳到 $b$ 的以及相反地从 $b$ 跳到 $a$ 的。容易用反证法证明，除起点和终点外，两条路径上的点是交错的。换句话说，将这两条路径上的点按照空间位置从小到大排序，一定是 `SBABABA...BAT` 形式的，`S` 为起点，`T` 为终点，`B` 为第二条路径上的点，`A` 为第一条路径上的点，其中相邻的 `BA` 有可能是同一个点。后文中，可能会将 `T` 当做 `B`，`S` 当做 `A`，事实证明这样并不影响正确性，即现在形如 `ABABAB...AB`。根据定义，相邻的两个 `B`，前一个最远能够到后一个，`A` 反之。

考虑什么样的点可以在最短路上，即从 $a$ 经过 $x$ 到 $b$ 的最短路何时等于从 $a$ 到 $b$ 的最短路。按照最先介绍的最短路生成方式可知，现沿着第一条路径从 $a$ 走到 $x$ 之前的那个点，再到 $x$，再到第二条路径上最近的一个点，再走到 $b$ 一定是一条最短路，问题等价于考虑在中间交接出是否会浪费步数。考虑 $x$ 在哪两个 `B` 中间，则它一定从前一个 `B` 过来，变数其实出在它与中间 `A` 的位置关系。如果形如 `BxAB`，根据 `A` 的定义，$x$ 不可能够到再下一个 `A`，那它就不得不走到中间那个 `A`，那就相当于这一步白白浪费了，一定不行；否则形如 `BAxB`，前一个 `B` 显然一定能够到 $x$，而 $x$ 也一定能够到再下一个 `A`，因此没有步数浪费。记路径上所有的 `B` 依次是 $B_1,B_2,\dots,B_m$，`A` 同理，则合法的 $x$ 一定在如下区间中：$[B_1,A_2],[B_2,A_3],\dots,[B_{m-1},A_m]$。于是记前 $i$ 个数中有 $qsum_i$ 个关键点（施展前缀和），则合法的 $x$ 数量为 $qsum_{A_2}-qsum_{B_1-1}+qsum_{A_3}-qsum_{B_2-1}+\dots+qsum_{A_m}-qsum_{B_{m-1}-1}$，发现与 `A` 有关的和与 `B` 有关的部分无关联，于是将其拆开，分别用倍增处理，即在第一问的基础上维护一个所有跳到的点的 $qsum$ 值的总和，复杂度依旧单 $\log$。

:::success[AC code]
```cpp
#include <bits/stdc++.h>

using namespace std;

constexpr int N = 2e5;
constexpr int D = __lg(N);

int n, q, a, b;
string str, spe;
int d, cnt[2], l[N + 1], r[N + 1], qsum[N + 1];
int jmpr[D + 1][N + 1], sumr[D + 1][N + 1];
int jmpl[D + 1][N + 1], suml[D + 1][N + 1];

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin >> n >> q >> str >> spe;
	str = string(" ") + str;
	spe = string(" ") + spe;
	d = __lg(n);
	for (int i = 1; i <= n * 2; i++) {
		if (str[i] == 'L')
			l[++cnt[0]] = i;
		else
			r[++cnt[1]] = i;
	}
	for (int i = 1; i <= n; i++)
		qsum[i] = (qsum[i - 1] + (spe[i] == '1'));
	for (int i = 1; i <= n; i++) {
		if (i < n) {
			int L = i, R = n + 1;
			while (L + 1 < R) {
				int mid = L + R >> 1;
				if (l[mid] <= r[i])
					L = mid;
				else
					R = mid;
			}
			jmpr[0][i] = L;
			sumr[0][i] = qsum[L];
		} else {
			jmpr[0][i] = 0;
			sumr[0][i] = 0;
		}
		if (i > 1) {
			int L = 0, R = i;
			while (L + 1 < R) {
				int mid = L + R >> 1;
				if (r[mid] >= l[i])
					R = mid;
				else
					L = mid;
			}
			jmpl[0][i] = R;
			suml[0][i] = qsum[L];
		} else {
			jmpl[0][i] = 0;
			suml[0][i] = 0;
		}
	}
	for (int i = 1; i <= d; i++)
		for (int j = 1; j <= n; j++) {
			jmpr[i][j] = jmpr[i - 1][jmpr[i - 1][j]];
			sumr[i][j] = sumr[i - 1][j] + sumr[i - 1][jmpr[i - 1][j]];
			jmpl[i][j] = jmpl[i - 1][jmpl[i - 1][j]];
			suml[i][j] = suml[i - 1][j] + suml[i - 1][jmpl[i - 1][j]];
		}
	for (int i = 1; i <= q; i++) {
		cin >> a >> b;
		int now = a, dist = 1, ans = int(spe[a] == '1') + int(spe[b] == '1');
		for (int j = d; j >= 0; j--)
			if (jmpr[j][now] && jmpr[j][now] < b) {
				dist += 1 << j;
				ans += sumr[j][now];
				now = jmpr[j][now];
			}
		now = b;
		for (int j = d; j >= 0; j--)
			if (jmpl[j][now] && jmpl[j][now] > a) {
				ans -= suml[j][now];
				now = jmpl[j][now];
			}
		cout << dist << ' ' << ans << '\n';
	}
	return 0;
}
```
:::
