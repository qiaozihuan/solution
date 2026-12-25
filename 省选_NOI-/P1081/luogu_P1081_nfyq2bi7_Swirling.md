如此经典的题目现在才做，惭愧，惭愧。

---

倍增。

后文用 $a$ 数组代替 $h$ 数组，~~这样方便点~~。


### 壹

不难发现这题不带修而且每次轮流驾车的终点都是可以确定的。

可以对每一个城市都预处理出 A 驾车的目的地和 B 驾车的目的地，记为 $na$、$nb$。

也就是对于每一个 $i$ 都确定 $a_{i + 1}$ 到 $a_n$ 中 $a_i$ 的前驱、后继、前驱的前驱、后继的后继。

~~一个 splay 解决了好吧。~~

不要用暴力的平衡树，尝试用线性做法。

将 $a$ 排序后放到**双向链表**中，此时链表中任意一个数的前驱便是原数组中该数的前驱，后继同理，非常简单。

而因为前驱后继的范围在 $i + 1$ 到 $n$，所以第 $i$ 个数算完就删掉。

### 贰

因为每个城市的下一个城市都已确定好，所以可以通过倍增的方式加速。

记 $dp_{i, j, k}$ 为从 $j$ 开始，走 $2^i$ 次，由 $k$ 先走（$k \in \{ 0, 1 \}$，$0$ 代表 A，$1$ 代表 B）到达的城市。

同理，记 $A_{i, j, k}$ 和 $B_{i, j, k}$ 代表 A 走的距离和 B 走的距离。

---

先赋初值：

$$
dp_{0, i, 0} = na_i\\
dp_{0, i, 1} = nb_i
$$

很显然不赘述。

同理：

$$
\begin{align*}
A_{0, i, 0} &= d_{i, na_i}\\
A_{0, i, 1} &= 0\\
B_{0, i, 0} &= d_{i, nb_i}\\
B_{0, i, 1} &= 0
\end{align*}
$$

### 叁

考虑如何转移。

像普通的倍增一样，有：

$$
dp_{i, j, k} = 
\left\{
\begin{align*}
%\nonumber
dp_{i - 1, dp_{i - 1, j, k}, \~k} &, i = 1\\
dp_{i - 1, dp_{i - 1, j, k}, k} &, \text{others}
\end{align*}
\right.
$$

因为 $2^1 - 2^0 = 1$，是奇数，会反转驾车的人，所以要特判 $i = 1$ 的情况。

同理：

$$
A_{i, j, k} = 
\left\{
\begin{align*}
%\nonumber
A_{i - 1, j, k} + A_{i - 1, dp_{i - 1, j, k}, \~k} &, i = 1\\
A_{i - 1, j, k} + A_{i - 1, dp_{i - 1, j, k}, k} &, \text{others}
\end{align*}
\right.
$$

类似带权 LCA，将其拆成两段处理。

$$
B_{i, j, k} = 
\left\{
\begin{align*}
%\nonumber
B_{i - 1, j, k} + B_{i - 1, dp_{i - 1, j, k}, \~k} &, i = 1\\
B_{i - 1, j, k} + B_{i - 1, dp_{i - 1, j, k}, k} &, \text{others}
\end{align*}
\right.
$$

（因为懒得写异或，所以干脆把 $\~k$ 拿来表示取反）

### 肆

定义一个计算从 $s$ 出发且总距离不超过 $x$ 的函数 calc，返回 A 和 B 分别的驾车距离。

没啥好说的，枚举拆位然后跳即可。

---

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int, int>
#define FRE(x) freopen(x ".in", "r", stdin), freopen(x ".out", "w", stdout)
#define ALL(x) x.begin(), x.end()
using namespace std;

inline void cmax(int &x, int c) {
	x = max(x, c);
}
inline void cmin(int &x, int c) {
	x = min(x, c);
}

int _test_ = 1;

const int N = 1e5 + 5;

int n, nA[N], nB[N], id[N], dp[18][N][2], A[18][N][2], B[18][N][2];
// id 为原数组对应到链表上的编号
struct node {
	int prev, next, id; // 前驱后继和编号
	int v; // 值
	node() {}
	node(int V) {
		v = V;
	}
	node(int a, int b, int c) {
		prev = a, next = b, v = c;
	}
} l[N];

int c(int x, int y, int i) { // 从 x 和 y 中选一个更小的
	if (!x)
		return l[y].id;
	if (!y)
		return l[x].id;
	if (l[x].v > l[y].v)
		swap(x, y);
	if (abs(l[x].v - l[i].v) <= abs(l[y].v - l[i].v))
		return l[x].id;
	return l[y].id;
}
void del(int x) { // 删点
	int pre = l[x].prev, nxt = l[x].next;
	l[pre].next = nxt, l[nxt].prev = pre;
}
pii calc(int s, int x) { // 计算
	int a = 0, b = 0, k = 0;
	for (int i = 17; i >= 0; i--) {
		if (dp[i][s][k] && A[i][s][k] + B[i][s][k] <= x) {
			x -= A[i][s][k] + B[i][s][k];
			a += A[i][s][k], b += B[i][s][k];
			if (i == 0)
				k ^= 1;
			s = dp[i][s][k];
		}
	}
	return {a, b};
}

void init() {}

void clear() {}

void solve() {
	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> l[i].v;
		l[i].id = i;
	}
	sort(l + 1, l + n + 1, [&](node x, node y) {
		return x.v < y.v;
	});
	for (int i = 1; i <= n; i++) {
		l[i].prev = i - 1, l[i].next = i + 1;
		id[l[i].id] = i;
	}
	l[n].next = 0;
	for (int i = 1; i <= n; i++) {
		int x = id[i], pre = l[x].prev, nxt = l[x].next;
		if (pre && (!nxt || abs(l[pre].v - l[x].v) <= abs(l[nxt].v - l[x].v))) {
			nB[i] = l[pre].id;
			nA[i] = c(l[pre].prev, nxt, x);
		} else {
			nB[i] = l[nxt].id;
			nA[i] = c(l[nxt].next, pre, x);
		}
		del(x);
		dp[0][i][0] = nA[i];
		dp[0][i][1] = nB[i];
		A[0][i][0] = abs(l[id[i]].v - l[id[nA[i]]].v);
		B[0][i][1] = abs(l[id[i]].v - l[id[nB[i]]].v);
		A[0][i][1] = 0;
		B[0][i][0] = 0;
	}
	for (int i = 1; i <= 17; i++) {
		for (int j = 1; j <= n; j++) {
			for (int k = 0; k <= 1; k++) {
				int sta = (i == 1) ? (k ^ 1) : k;
				dp[i][j][k] = dp[i - 1][dp[i - 1][j][k]][sta];
				A[i][j][k] = A[i - 1][j][k] + A[i - 1][dp[i - 1][j][k]][sta];
				B[i][j][k] = B[i - 1][j][k] + B[i - 1][dp[i - 1][j][k]][sta];
			}
		}
	}
	int x;
	cin >> x;
	pii ans = {1, 0};
	int ans_id = 0;
	for (int i = 1; i <= n; i++) { // 枚举起点
		auto p = calc(i, x);
		if (!p.second)
			p.first = 1;
		if (l[id[i]].v > l[id[ans_id]].v && p.first * ans.second == p.second * ans.first) {
			ans_id = i;
		}
		if (p.first * ans.second < p.second * ans.first) { // 避免分数计算
			ans = p;
			ans_id = i;
		}
	}
	cout << ans_id << "\n";
	int m;
	cin >> m;
	while (m--) {
		int s, x;
		cin >> s >> x;
		auto p = calc(s, x);
		cout << p.first << " " << p.second << "\n";
	}
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	//	cin >> _test_;
	init();
	while (_test_--) {
		clear();
		solve();
	}
	return 0;
}
```
