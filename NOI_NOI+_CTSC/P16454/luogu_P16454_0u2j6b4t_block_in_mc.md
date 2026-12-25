一个基本的想法是，对于第 $i$ 个人，找到第一种没有被吃过的口味 $Q_i$，序列 $Q$ 即为每种口味在 $F$ 中的首次出现的顺序。令第 $i$ 个人吃掉口味 $Q_i$ 的第 $P_i$ 次出现用于传递信息，并额外吃掉口味 $Q_i$ 的第 $0$ 次出现来提醒后面的人口味 $Q_i$ 已经被吃过。特别地，若 $Q_i=0$，只吃掉其第 $0$ 次出现。

唯一的问题是，若 $Q_i=P_i$，第 $i$ 个人无法吃掉口味为 $Q_i$ 的葱油饼。对这种情况进行特殊考虑，此时令第 $i$ 个人继续寻找下一种没有被吃过的口味 $Q_{i+1}$，吃掉其第 $0$ 次和第 $Q_{i+1}$ 次出现。

在正常情况下，这个口味的第 $Q_{i+1}$ 次出现不可能被吃掉，否则就吃掉了这个人不能吃的口味，因此还原时我们总能意识到出现了特殊情况。而由于 $P$ 是一个排列，下一个人 $i+1$ 总能吃掉口味 $P_i$，他会正常吃掉第一种没有被吃过的口味 $Q_i$ 的第 $0$ 次和第 $P_{i+1}$ 次出现。

还原时，设口味 $Q_i$ 的第 $R_i$ 次出现被吃掉，若 $Q_i=R_i$，则意味着我们遇到了特殊情况，此时 $P_{i-1}=Q_{i-1}$，$P_i=R_{i-1}$；否则有 $P_i=R_i$，我们便还原出了排列 $P$。

特别地，若最后一个人 $n-1$ 遇到了特殊情况 $Q_{n-1}=P_{n-1}$，他无法找到下一种没有被吃过的口味。还原时如果口味 $Q_{n-1}$ 没有被吃过则意味着发生了这种情况，令 $P_{n-1}=Q_{n-1}$ 即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, k, p, tot, x, flag;
vector<int> cnt, pos, mk;
void init(int N, int K, int P, int r) {
	n = N, k = K, p = P, tot = 0, x = -1, flag = 0;
	cnt.assign(n, 0), pos.assign(n, -1), mk.assign(n, 0);
}
int strategy(int b, int f, int s) {
	if (s == 0) mk[f] = 1;
	cnt[f]++;
	if (x != -1 && f != x) return 0;
	if (pos[f] == -1) {
		pos[f] = tot++;
		if (!mk[f]) {
			if (f == p) flag = 1;
			else { x = f; return s; }
		}
	}
	if (!flag && f == x && cnt[f] - 1 == p) return s;
	if (flag && f == x && cnt[f] - 1 == x) return s;
	return 0;
}
vector<int> guess(int N, int K, vector<int> F, vector<int> S) {
	int tot = 0;
	vector<int> cnt(N), pos(N, -1), q(N, -1), ans(N, -1), vis(N);
	for (int i = 0; i < N * N; i++) {
		int f = F[i];
		if (!vis[f]) vis[f] = 1, pos[f] = tot, q[tot] = f, tot++;
		if (S[i] == 0) ans[pos[f]] = cnt[f];
		cnt[f]++;
	}
	for (int i = 1; i < N; i++)
		if (ans[i] == q[i])
			ans[i] = ans[i - 1], ans[i - 1] = q[i - 1];
	if (ans.back() == -1) ans.back() = q.back();
	return ans;
}
```
