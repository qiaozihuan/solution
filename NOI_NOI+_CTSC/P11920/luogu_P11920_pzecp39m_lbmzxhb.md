怎么现有的五篇题解都在讲同一个做法。

令 $K=36101$、$C=10$，介绍一种 $\mathcal O(KC^2\log V+TC^2\log V)$ 而且跑得飞快的做法。

### 思路：

首先题目显然是让我们对每个 $i(0\le i\le 9)$，求所有满足 $x\le n,f^{+\infty}(x)=i$ 的个数。

考虑直接数位 $dp$。定义 $dp_{p,mul,i}$ 表示当最后 $p$ 位随便填，且已确定的数位乘积为 $mul$，在满足以上条件的 $x$ 中，$f^{+\infty}(x)=i$ 的个数。采用记忆化搜索的方式写 $dp$，转移是显然的，直接枚举下一个要填什么即可。至于这个 $dp$ 的正确性，因为 $f^{+\infty}(x)=f^{+\infty}(f(x))$，而 $f(x)$ 又只和 $mul$ 和没填的数位相关，所以状态是完整的，也就是对的。

而对于合法的 $f(x)$ 的数量，可以用下面这段代码求出来：

```cpp
#define int long long
unordered_set<int> st;
void dfs(int p, int v, int lst) {
	st.insert(v);
	if (!p) return;
	for (int i = lst; i <= 9; i++) dfs(p - 1, v * i, i);//从lst开始是因为顺序不影响乘积，减少递归次数
}
void work(int testid) {
	dfs(18, 1, 0);
	wtln(st.size());
}
```

跑一遍可以知道 $f(x)$ 值有 $36101$ 个。

然后直接对着上述 $dp$ 写一遍就做完了，注意要减去 $0$ 的贡献。由于每个状态的转移是 $\mathcal O(C^2)$ 的（枚举状态 $\mathcal O(C)$、合并状态 $\mathcal O(C)$），所以计算所有状态的时间复杂度为 $\mathcal O(KC^2\log V)$；再加上每组数据的 $\mathcal O(C^2\log V)$，总的是 $\mathcal O(KC^2\log V+TC^2\log V)$。跑得很快，在没有刻意优化的情况下比目前次优解快了 $\frac{2}{3}$。

四个金钩凑不出这个简单做法，不是很神秘吗（）

:::success[代码]
```cpp
#define int long long
const int N(20);
int a[N], tp;
struct Node {
	int r[10];
	Node operator+(const Node& o) {
		Node res;
		for (int i = 0; i < 10; i++) res.r[i] = r[i] + o.r[i];
		return res;
	}
};
inline int f(int x) {
	while (x > 9) {
		int v = 1;
		while (x) {
			v *= x % 10;
			x /= 10;
		}
		x = v;
	}
	return x;
}
unordered_map<int, int> id; int tot;
Node dp[N][40005];
bitset<40005> vis[N];
inline int Id(int x) {
	if (!id.count(x)) id[x] = ++tot;
	return id[x];
}
Node get(int p, int mul, bool up=1, bool qdl=1) {
	if (!p) {
		Node res{0};
		res.r[f(mul)] = 1;
		return res;
	}
	if (!up && !qdl && vis[p][Id(mul)]) return dp[p][Id(mul)];
	int u = up ? a[p] : 9;
	Node res{0};
	for (int i = 0; i <= u; i++) {
		res = res + get(p - 1, qdl ? i : mul * i, up && i == u, qdl && i == 0);
	}
	if (!up && !qdl) vis[p][Id(mul)] = 1, dp[p][Id(mul)] = res;
	return res;
}
Node getv(int n) {
	tp = 0;
	while (n) {
		a[++tp] = n % 10;
		n /= 10;
	}
	return get(tp, 0);
}
void work(int testid) {
	int n;
	rd(n);
	Node res = getv(n);
	res.r[0]--;
	for (int i = 0; i < 10; i++) wt(res.r[i], ' ');
	wtln();
}
```
:::
