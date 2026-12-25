**这是官方题解的 AI 中文翻译**

问题陈述（重述）：找到一个包含 $N$ 个元素的数组 $a$，使其满足给定的 $Q$ 个约束条件。

每个约束 $h$（其中 $1 \leq h \leq Q$）由一个四元组 $(t_h, l_h, r_h, k_h)$ 表示：

- 若 $t_h = 1$，则必须满足 $\min\{a_i \mid l_h \leq i \leq r_h\} = k_h$。
- 若 $t_h = 2$，则必须满足 $\max\{a_i \mid l_h \leq i \leq r_h\} = k_h$。

所有 $k_h$ 互不相同。

当 $t_h = 1$（相应地，$t_h = 2$）时，若 $\min\{a_i \mid l_h \leq i \leq r_h\} = k_h$（相应地，$\max\{a_i \mid l_h \leq i \leq r_h\} = k_h$），则称该约束被满足；若 $\min\{a_i \mid l_h \leq i \leq r_h\} \geq k_h$（相应地，$\max\{a_i \mid l_h \leq i \leq r_h\} \leq k_h$），则称该约束被部分满足。

### 子任务 1：$N, Q \leq 100$，且所有 $t_h$ 相等。

假设对所有 $h$ 有 $t_h = 1$。$t_h = 2$ 的情形是对称的。

对于每个数组索引 $i$，若不存在约束 $h$ 使得 $l_h \leq i \leq r_h$，则 $a_i$ 可设为任意值。否则，考虑满足 $l_h \leq i \leq r_h$ 且 $k_h$ 最大的唯一约束 $h$。为部分满足该约束，我们必须有 $\min\{a_j \mid l_h \leq j \leq r_h\} \geq k_h$。特别地，由于 $l_h \leq i \leq r_h$，我们必有 $a_i \geq k_h$。将 $a_i = k_h$ 可满足该约束。此外，此选择对 $a_i$ 是最优的，因为将其设为更大的值将无法满足任何约束。

在按上述方式设置所有 $a_i$ 后，若仍存在未被完全满足的约束，则输出 $-1$；否则，$a$ 是一个有效解。

对每个数组索引 $i$ 找到对应的唯一约束 $h$ 可在 $O(Q)$ 时间内完成。总时间复杂度为 $O(NQ)$。

### 子任务 3：$N, Q \leq 100$。

考虑一个无向图，其包含 $Q$ 个顶点，分别对应 $Q$ 个约束，初始时无边。接下来，对于每个数组索引 $i$，我们可以在两个顶点 $u$ 和 $v$ 之间添加一条边，这两个顶点分别对应满足约束 $u$ 或约束 $v$ 的 $a_i$ 的取值选择。

对于每个数组索引 $i$，令 $p$ 为满足 $t_p = 1$ 且 $l_p \leq i \leq r_p$ 的约束中 $k_p$ 最大的那个；令 $q$ 为满足 $t_q = 2$ 且 $l_q \leq i \leq r_q$ 的约束中 $k_q$ 最小的那个。我们考虑以下四种情况：

情况 1：$p$ 和 $q$ 均不存在。此时 $a_i$ 可设为任意值。此种情况下不添加任何边。

情况 2：$p$ 存在，但 $q$ 不存在。为部分满足约束 $p$，我们需要 $\min\{a_j \mid l_p \leq j \leq r_p\} \geq k_p$。特别地，由于 $l_p \leq i \leq r_p$，我们需要 $a_i \geq k_p$。此时可将 $a_i$ 设为 $k_p$，理由与子任务 1 相同。添加一条从 $p$ 到其自身的自环。

情况 3：$q$ 存在，但 $p$ 不存在。为部分满足约束 $q$，我们需要 $\max\{a_j \mid l_q \leq j \leq r_q\} \leq k_q$。特别地，由于 $l_q \leq i \leq r_q$，我们需要 $a_i \leq k_q$。此时可将 $a_i$ 设为 $k_q$，理由与子任务 1 类似。添加一条从 $q$ 到其自身的自环。

情况 4：$p$ 和 $q$ 均存在。结合情况 2 和情况 3 中关于 $a_i$ 的两个不等式，我们有 $k_p \leq a_i \leq k_q$。若 $k_p > k_q$，则不存在满足条件的 $a_i$，我们输出 $-1$。否则，将 $a_i$ 设为 $k_p$ 可满足约束 $p$，设为 $k_q$ 可满足约束 $q$，而设为两者之间的任意值则无法满足任何约束。因此，最优选择是将 $a_i$ 设为 $k_p$ 或 $k_q$。在 $p$ 和 $q$ 之间添加一条边。

问题现在简化为：通过设置边来满足所有约束。

若该图的任意一个连通分量的边数少于顶点数，则输出 $-1$。否则，我们将为该图的每个连通分量 $C$ 构造一个有效解，方法如下：由于 $C$ 的边数至少等于顶点数，它必然包含一个环。令 $(u, v)$ 为 $C$ 中环上的一条边，将其设置为满足约束 $u$，然后移除该边。所得分量 $C'$ 仍保持连通。在 $C'$ 上构造一棵以 $u$ 为根的生成树 $T$，并将 $T$ 中每条边设置为满足其子节点对应的约束，其余边可任意设置。

对每个数组索引 $i$ 找到对应的约束 $p$ 和 $q$ 可在 $O(Q)$ 时间内完成。构建图需要线性时间。构造图的解同样需要线性时间。总时间复杂度为 $O(NQ)$。

### 子任务 2、4：对 $N$ 或 $Q$ 无约束。

我们针对子任务 1 的解法运行时间可以从 $O(NQ)$ 优化至 $O((N + Q) \log Q)$，方法是使用扫描线（sweepline）或线段树（segment tree）。假设对所有 $h$ 有 $t_h = 1$。$t_h = 2$ 的情形是对称的。

扫描线解法如下：按数组索引 $i$ 递增顺序扫描，维护一个以 $k_h$ 为键值的约束优先队列。当遇到某个约束 $h$ 的左端点 $l_h$ 时，将其加入优先队列；当遇到其右端点 $r_h$ 时，将其从优先队列中移除。此时，优先队列的队首元素即为唯一对应的约束。

对于线段树解法，维护一棵支持区间更新、单点查询的线段树，其中每个节点对应数组 $a$ 的一个子区间 $[l, r]$，并存储满足 $l_h \leq l \leq r \leq r_h$ 且 $k_h$ 最大的唯一约束 $h$。对每个约束 $h$，在区间 $[l_h, r_h]$ 上执行一次区间更新。然后，对每个数组索引 $i$，可通过一次单点查询找到对应的唯一约束。

为获得满分，需分别对 $t_h = 1$ 和 $t_h = 2$ 独立应用上述优化两次。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <set>

using namespace std;

const int N = 200000;
const int M = 200000;

int tt[M], rr[M], aa[M];
vector<int> hh[N];
set<pair<int, int>> qul, qur;
vector<int> ei[M];
int hhl[N], hhr[N], bb[N];
int visited[M], i_;

void dfs(int p, int h) {
	if (visited[h]) {
		i_ = p;
		return;
	}
	visited[h] = 1;
	for (int i : ei[h])
		if (i != p)
			dfs(i, h ^ hhl[i] ^ hhr[i]);
}

void dfs_(int h) {
	if (visited[h] == 2)
		return;
	visited[h] = 2;
	for (int i : ei[h])
		if (bb[i] == -1) {
			int g = h ^ hhl[i] ^ hhr[i];
			bb[i] = aa[g];
			dfs_(g);
		}
}

int main() {
	ios_base::sync_with_stdio(false), cin.tie(NULL);
	int tc; cin >> tc;
	while (tc--) {
		int n, m; cin >> n >> m;
		for (int i = 0; i < n; i++)
			hh[i].clear();
		for (int h = 0; h < m; h++) {
			int t, l, r, a; cin >> t >> l >> r >> a, l--;
			tt[h] = t, rr[h] = r, aa[h] = a;
			hh[l].push_back(h << 1 ^ 0);
			if (r < n)
				hh[r].push_back(h << 1 ^ 1);
		}
		bool yes = true;
		qul.clear(), qur.clear();
		for (int h = 0; h < m; h++)
			ei[h].clear();
		for (int i = 0; i < n; i++) {
			for (int h_ : hh[i]) {
				int h = h_ >> 1;
				if (!(h_ & 1)) {
					if (tt[h] == 1)
						qul.insert({ aa[h], h });
					else
						qur.insert({ aa[h], h });
				} else {
					if (tt[h] == 1)
						qul.erase({ aa[h], h });
					else
						qur.erase({ aa[h], h });
				}
			}
			int hl = qul.empty() ? -1 : (*prev(qul.end())).second;
			int hr = qur.empty() ? -1 : (*qur.begin()).second;
			bb[i] = -1;
			if (hl != -1 && hr != -1) {
				if (aa[hl] > aa[hr]) {
					yes = false;
					break;
				}
				ei[hhl[i] = hl].push_back(i);
				ei[hhr[i] = hr].push_back(i);
			} else if (hl != -1) {
				ei[hhl[i] = hl].push_back(i);
				ei[hhr[i] = hl].push_back(i);
			} else if (hr != -1) {
				ei[hhl[i] = hr].push_back(i);
				ei[hhr[i] = hr].push_back(i);
			}
		}
		if (!yes) {
			cout << "-1\n";
			continue;
		}
		for (int h = 0; h < m; h++)
			visited[h] = 0;
		for (int h_ = 0; h_ < m; h_++)
			if (!visited[h_]) {
				i_ = -1, dfs(-1, h_);
				if (i_ == -1) {
					yes = false;
					break;
				}
				int hl = hhl[i_];
				bb[i_] = aa[hl];
				dfs_(hl);
			}
		if (!yes) {
			cout << "-1\n";
			continue;
		}
		for (int i = 0; i < n; i++)
			cout << (bb[i] != -1 ? bb[i] : 0) << " \n"[i + 1 == n];
	}
	return 0;
}
```
