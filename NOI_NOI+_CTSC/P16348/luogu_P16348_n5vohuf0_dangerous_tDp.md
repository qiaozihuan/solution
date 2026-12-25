好牛的题，膜拜出题人！

显然是一道 dp，非常自然地记 $f_i$ 表示处理了 $[1, i]$ 内的区间的最大答案；而每个被选区间实际上都可以看做挂在除边界重合外无交的若干大区间上（完全重合不提），那么转移即可枚举 $j$ 并计算 $[j, i]$ 作为一个大区间的合法方案最大值。这个大区间能够被选的前提是存在，所以记录以 $l$ 为左端点的区间右端点集合 $S(l)$ 以及左端点集合 $T(r)$，只需要选取 $j \in T(i)$ 即可。注意 dp 转移时区间端点处需避免重复计算。

那么如何计算 $[j, i]$ 内的答案呢？将挂在 $[j, i]$ 上的区间分为挂在左右端点两部分，那么这两部分的区间必然存在一个分界点 $k \in [j, i]$，因为否则这些区间将存在交集，而题目又要求区间存在公共端点，故此公共端点若存在则只能为 $k$，即构成分界。

于是我们只需要确定 $k$，将 $S$ 与 $T$，排序后进行二分即可得到以 $j$ 为左端点且右端点不大于 $k$、以 $i$ 为右端点且左端点不小于 $k$ 的区间个数。同时可以发现 $k$ 为区间端点造成的答案必然不劣，因为若 $k$ 不为区间端点，完全可以将它向左右偏移至某个区间端点处而不会使答案变劣，则直接枚举 $S(j) \cup \{j\}$ 或 $T(i) \cup \{i\}$ 即可。这是简单的，但是问题在于枚举 $k$ 的复杂度如何保证？

再次观察 $j、k、i$ 的形态，它们首先满足 $j < k < i$（$k = j$ 或 $k = i$ 的情况可以单独处理），且区间 $[j, i]$ 必然存在，区间 $[j, k]$ 与 $[k, i]$ 至少一者存在；于是将区间 $[l, r]$ 视为边 $l \rightarrow r$，它们的大小关系已经天然构成边的方向顺序，所以这极其形似三元环！依据三元环计数的经典结论，若我们枚举 $S(j)$ 与 $T(i)$ 中的数量较小者，则时间复杂度是 $\mathcal O(n \sqrt n)$ 的！

:::info[proof]

这里只证了左端点，右端点同理不提。

将每条边 $j \rightarrow i$ 的代价 $\min\{\#S(j), \#T(i)\}$ 记在度数较小的端点上，记 $H_j = \{i : \#T(i) \ge \#S(j)\}$，则对于一个固定的 $j$，它作为左端点被计算的边数不超过

$$\min\{\#S(j), \#H_j\} \le \min\{\#S(j), \frac n {\#S(j)}\} \le \sqrt n.$$

其中的第二步放缩基于

$$n = \sum \# T(i) \ge \sum _ {i \in H_j} \#T(i) \ge \#H_j \cdot \#S(j) \Longrightarrow \#H_j \le \frac n {\#S(j)}.$$

故而枚举 $k$ 的时间复杂度为 $\mathcal O(n \sqrt n)$。

:::

综上，加上二分的总时间复杂度为 $\mathcal O(n \sqrt n \log n)$。

:::success[code]

```cpp
#include <bits/stdc++.h>
#define up(a, x) upper_bound(a.begin(), a.end(), x)
#define lo(a, x) lower_bound(a.begin(), a.end(), x)
using namespace std;
const int N = 100010;
int tt, n, f[N];
vector<int> S[N], T[N];
int cs(int l, int r){return up(S[l], r) - lo(S[l], r);}
int cnt(int l, int k, int r){
	return up(S[l], k) - up(S[l], l) + lo(T[r], r) - lo(T[r], k);
}int main(){
	ios::sync_with_stdio(0), cin.tie(0), cin >> tt;
	while (tt -- && cin >> n){
		for (int i = 1; i <= n * 2; i ++)
			S[i].clear(), T[i].clear();
		for (int i = 1, x, y; i <= n; i ++)
			cin >> x >> y, S[x].push_back(y), T[y].push_back(x);
		for (int i = 1; i <= n * 2; i ++)
			sort(S[i].begin(), S[i].end()),
			sort(T[i].begin(), T[i].end());
		for (int i = 1; i <= n * 2; i ++){
			f[i] = f[i - 1] + cs(i, i);
			for (int j : T[i])if (i != j){
				int mx = max(cnt(j, i, i), cnt(j, j, i)) - cs(j, i);
                //这里减去 cs(j, i) 是因为后面统计时要将 j < k < i 的情况加上 cs(j, i)
				if (S[j].size() <= T[i].size()){
					for (int k : S[j])
						if (k > j && k < i)mx = max(mx, cnt(j, k, i));
				}else for (int k : T[i])
					if (k > j && k < i)mx = max(mx, cnt(j, k, i));
				f[i] = max(f[i], f[j] + mx + cs(j, i) + cs(i, i));
			}
		}cout << f[n * 2] << '\n';
	}return 0;
}
```

部分参考了 UnionRE 巨佬的实现，拜谢。

:::
