## 题目概括：
[P16309 [ICPC 2023 Jinan R] 图划分 2](https://www.luogu.com.cn/problem/P16309)

多组测试数据，对于每组数据：给出一棵有 $n$ 个节点的树，求有多少种删边方案可以使得剩下的连通块大小均为 $k$ 或 $k+1$。
## 思路分析：
1. 树上问题很容易想到树上背包，因此我们可以考虑怎么做朴素背包。
2. 令 $f_{u,i}$ 表示以 $u$ 为根的子树中其它连通块已经划分完毕，$u$ 所在连通块大小为 $i$ 的方案数量，显然 $i\le k+1$ 才是合法的方案。
3. 我们考虑如何转移，首先考虑 $u$ 一个儿子 $v$ 如何合并，我们考虑两种情况：
    - 单独分离 $v$ 使其独立成为一个连通块贡献为，$f_{u,i}\times (f_{v,k}+f_{v,k+1})$，即 $v$ 的合法划分乘以 $u$ 原本的划分方案。
    - 和并 $v$ 与 $u$，分别枚举两者的所有状态对于，其对 $f_{u,i+j}$ 的贡献为 $f_{u,i}\times f_{v,j}$ 即 $v$ 的划分方案乘以 $u$ 原本的划分方案。但这里需要注意 $i+j\le k+1$ 来保证正确性。
4. 我们考虑到如果暴力存储每个状态使用数组便利复杂度是 $O(nk^2)$ 的会超时，我们发现主要的开销来源于第二种转移中便利了大量无用状态。因此我们考虑使用 `vector<pair<int,int>>` 来代替数组实现。这里不使用 `map` 或 `unordered_map` 是因为它们的常数极大，会超时。
5. 至此我们有了基本的做法，但是粗略来看时间复杂度还是 $O(nk^2)$ 的，我们尝试利用数学证明复杂度：
    - 我们可以知道单个状态忽略常数，一定满足 $|f_u|\le\min(k,\frac{size_u}k)$。
    - 于是我们可以知道当 $size_u=k^2$ 时该式子最大。
    - 进而我们分类讨论，第一类：如果两个合并子树的大小都大于等于 $k^2$。那么所需时间复杂度为 $k^2$，单次消耗 $k^2$ 个节点所以最多出现 $\frac n{k^2}$ 组，总共时间复杂度为 $O(\frac n{k^2}k^2)=O(n)$。
    - 第二类：两个合并子树至少有一个的大小小于 $k^2$ 合并后大小大于等于 $k^2$，单次合并一复杂度为 $O(\frac{size}kk)=O(size)$，而每个点最多会经历一次从小于等于 $k^2$ 变为大于等于 $k^2$ 的过程，所以 $\sum size\le n$，总时间复杂度为 $O(n)$。
    - 第三类：两个子树合并后仍小于等于 $k^2$，单次和并复杂度为 $O(\frac{size_u\times size_v}{k^2})$，我们定义极大子树为该子树大小小于 $k^2$ 合并后大于等于 $k^2$ 的子树，根据定义显然有 $size_u,size_v\le z$ 于是 $O(\sum\frac{size_u\times size_v}{k^2})\le O(\sum\frac{z^2}{k^2})\le O(\sum z)\le O(n)$，总时间复杂度为 $O(n)$。
    - 因此总复杂度仍为 $O(n)$。
    - 又考虑到每次我们的 `vector` 每次合并需要排序，基本的我们知道 $a\log a+b\log b\le(a+b)\log(a+b)$ 所以最坏的情况就是出现了所有状态，代价会让代码乘以 $O(\log n)$ 总复杂度即为 $O(n)\times O(\log n)=O(n\log n)$。
6. 我们成功的把复杂度分析为线性带 $\log$，可以使用 `unordered_map` 把复杂度进一步压缩为线性，但是 `unordered_map` 的常数约为 $20$ 似乎大于 $\log n\approx 18.19$，又考虑到几乎不可能出现只有一层的树所以实际复杂度只会小于理论预期，因此我们选用 `vector`，当然你也可以使用 `NTT` 加速卷积但复杂度还是 $O(n\log n)$ 只是常数相对更小。
## 具体实现流程：
1. 缺省源和变量以及取模优化。
```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod = 998244353;
void add(int& a, int b) {
	if (b >= mod)
		b -= mod;
	if (b < 0)
		b += mod;
	a += b;
	if (a >= mod)
		a -= mod;
	if (a < 0)
		a += mod;
}
vector<int> e[100001];
int n, k, siz[100001];
vector<pair<int, int> > f[100001];
```
2. 树上 `dp` 初始化。
```cpp
void dfs(int u, int fa) {
	siz[u] = 1;
	f[u].clear();
	f[u].push_back({ 1, 1 });
```
3. 求子树大小。
```cpp
	for (int i = 0; i < e[u].size(); i++) {
		int v = e[u][i];
		if (v == fa)
			continue;
		dfs(v, u);
		siz[u] += siz[v];
	}
```
4. $v$ 单独分离情况转移。
```cpp
	for (int i = 0; i < e[u].size(); i++) {
		int v = e[u][i];
		if (v == fa)
			continue;
		int cnt = 0;
		for (auto j : f[v]) {
			if (j.first == k)
				add(cnt, j.second);
			if (j.first == k + 1)
				add(cnt, j.second);
		}
```
5. $v$ 合并情况转移，这里转移到了新数组防止污染。
```cpp
		vector<pair<int, int> > t;
		for (auto j : f[u]) {
			if (j.second == 0)
				continue;
			if (cnt > 0)
				t.push_back({ j.first, 1LL * j.second * cnt % mod });
			for (auto js : f[v]) {
				if (js.second == 0)
					continue;
				if (j.first + js.first > k + 1)
					break;
				t.push_back({ j.first + js.first, 1LL * j.second * js.second % mod });
			}
		}
```
6. 将临时数组转回。
```cpp
		sort(t.begin(), t.end());
		f[u].clear();
		for (auto j : t)
			if (!f[u].empty() && f[u].back().first == j.first)
				add(f[u].back().second, j.second);
			else
				f[u].push_back(j);
	}
}
```
7. 清空和输入。
```cpp
void solve() {
	cin >> n >> k;
	for (int i = 1; i <= n; i++) {
		f[i].clear();
		e[i].clear();
	}
	for (int i = 1; i < n; i++) {
		int u, v;
		cin >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
```
8. 计算答案。
```cpp
	dfs(1, 0);
	int ans = 0;
	for (auto& j : f[1]) {
		if (j.first == k)
			add(ans, j.second);
		if (j.first == k + 1)
			add(ans, j.second);
	}
	cout << ans << '\n';
}
```
9. 多测驱动。
```cpp
int main() {
	int t;
	cin >> t;
	while (t--)
		solve();
	return 0;
}
```
## 完整代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod = 998244353;
void add(int& a, int b) {
	if (b >= mod)
		b -= mod;
	if (b < 0)
		b += mod;
	a += b;
	if (a >= mod)
		a -= mod;
	if (a < 0)
		a += mod;
}
vector<int> e[100001];
int n, k, siz[100001];
vector<pair<int, int> > f[100001];
void dfs(int u, int fa) {
	siz[u] = 1;
	f[u].clear();
	f[u].push_back({ 1, 1 });
	for (int i = 0; i < e[u].size(); i++) {
		int v = e[u][i];
		if (v == fa)
			continue;
		dfs(v, u);
		siz[u] += siz[v];
	}
	for (int i = 0; i < e[u].size(); i++) {
		int v = e[u][i];
		if (v == fa)
			continue;
		int cnt = 0;
		for (auto j : f[v]) {
			if (j.first == k)
				add(cnt, j.second);
			if (j.first == k + 1)
				add(cnt, j.second);
		}
		vector<pair<int, int> > t;
		for (auto j : f[u]) {
			if (j.second == 0)
				continue;
			if (cnt > 0)
				t.push_back({ j.first, 1LL * j.second * cnt % mod });
			for (auto js : f[v]) {
				if (js.second == 0)
					continue;
				if (j.first + js.first > k + 1)
					break;
				t.push_back({ j.first + js.first, 1LL * j.second * js.second % mod });
			}
		}
		sort(t.begin(), t.end());
		f[u].clear();
		for (auto j : t)
			if (!f[u].empty() && f[u].back().first == j.first)
				add(f[u].back().second, j.second);
			else
				f[u].push_back(j);
	}
}
void solve() {
	cin >> n >> k;
	for (int i = 1; i <= n; i++) {
		f[i].clear();
		e[i].clear();
	}
	for (int i = 1; i < n; i++) {
		int u, v;
		cin >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1, 0);
	int ans = 0;
	for (auto& j : f[1]) {
		if (j.first == k)
			add(ans, j.second);
		if (j.first == k + 1)
			add(ans, j.second);
	}
	cout << ans << '\n';
}
int main() {
	int t;
	cin >> t;
	while (t--)
		solve();
	return 0;
}
```
