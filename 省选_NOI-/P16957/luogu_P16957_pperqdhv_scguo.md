我们先考虑没有后面的交换操作，也就是第一个询问怎么做。因为这里有一个显然的根的答案，所以我们考虑换根 DP。这里先定一个 $pos_i$ 为 $a_i$ 中的位置，即 $pos_{a_i} = i$。

我们定义 $f_i$ 为以 $i$ 为根时的危险值，那么，我们考虑的转移也就是 $x$ 转移向儿子 $c$。我们考虑用总添加减去多余添加来做。

再定义（$S_x$ 为 $x$ 的子树中的点构成的集合，均为以 $1$ 为根）：

$$
down_x = \{ y \in S_x\ |\ pos_y < pos_x\}\\
up_x = \{ y \in S_x\ |\ pos_y < pos_p \}
$$

其中 $p$ 是 $x$ 的父节点。直观理解一下，$down$ 就是以 $1$ 为根的时候，题目说的逆序对的数量，而 $up$ 则是与父节点的。

那么，我们在换根转移的时候，用换根后的总点数 $pos_c - 1$ 减去换根前 $c$ 的总贡献 $down_c$ 与 $x$ 缩小的贡献 $up_c$，也就是：

$$
f_c = f_x + pos_c - 1 - down_c - up_c
$$

换根就是 $\Theta(n)$ 的，我们现在考虑预处理出 $down$ 和 $up$。

我们可以先求出 dfn 序，然后按照 $a$ 的顺序遍历所有点，此时的 $down_x$ 就是在它的子树中已经遍历过的点的数量，然后枚举所有子节点，更新它们的 $up$ 即可。

初始时就是 $f_1 = \sum_{i = 1}^n down_i$。

对于这个预处理，我们可以使用一个 BIT 来统计，时间是 $\Theta(n \log n)$。

现在考虑交换两个点。我们定义交换的两个点为 $u = a_x$ 和 $v = a_{x + 1}$。

此时我们有三种情况：

- $u$ 是 $v$ 的祖先（以 $1$ 为根的视角）

  ![](https://cdn.luogu.com.cn/upload/image_hosting/95f1l9qt.webp)

  那么，我们就可以发现，之前在 $v$ 的子树中的所有点为根的话，在交换以前都是 $v$ 为 $u$ 的祖先，此时又因为 $v$ 的出现在 $u$ 后，所以交换前都是有一次 $(u , v)$ 的贡献。现在，交换了以后，这个顺序就反过来了，不满足题意了，所以 $v$ 的子树里所有点的以它们为根的答案都要减一。

  对于 $u$ 和 $v$ 中间的点，以它们为根 $u$ 和 $v$ 本来就没有祖孙，交换后自然也就不变。

  对于除开上述的两类点，以它们为根时，$u$ 是 $v$ 的祖先，因为顺序关系，本来没有贡献，但是一旦交换，$u$ 的位置就到了 $v$ 后面，就多了一次贡献，所以答案都要加一。

  对于刚才的第三种类型，具体地，我们可以找到 $u$ 往 $v$ 走的那个子节点 $w$，这里的增加也就是除去 $w$ 的子树的其他点增加。

- $v$ 是 $u$ 的祖先（以 $1$ 为根的视角）

  和情况一是类似的，但是加减全部颠倒，因为顺序也颠倒了，这里不再赘述。

- $u$ 和 $v$ 之间没有祖孙关系（以 $1$ 为根的视角）

  ![](https://cdn.luogu.com.cn/upload/image_hosting/wovha3w3.webp)

  如果是 $u$ 的子树中的点来当根，那么原来是 $u$ 是 $v$ 的祖先，但是顺序不满足（$u$ 的位置在 $v$ 前），交换后就可以满足，所以 $u$ 的子树中的所有答案都要加一。

  如果是 $v$ 的子树中的点，相应地，需要所有答案都减一。

  对于其他点，都是无关紧要的，交换不交换都没有影响，所以答案不变。

分完这三种情况，我们就可以修改交换的情况了。因为涉及的都是子树修改或者除了某个子树进行修改，所以我们就可以利用 dfn 序，维护一棵线段树进行区间修改与区间最小值的查询。


```cpp line-numbers
#include <bits/stdc++.h> 
#define LL long long
#define N 200005

using namespace std;

struct BIT {
	LL t[N];
	void A(int x, int v) {
		for (; x < N; x += x & -x) {
			t[x] += v;
		}
	}
	LL Q(int x) {
		LL ans = 0;
		for (; x; x -= x & -x) {
			ans += t[x];
		}
		return ans;
	}
} t;

struct SegT {
	LL mn[N << 2], tag[N << 2];
	void PushUp(int i) {
		mn[i] = min(mn[i << 1], mn[i << 1 | 1]);
	}
	void PushDown(int i) {
		if (tag[i]) {
			tag[i << 1] += tag[i], mn[i << 1] += tag[i];
			tag[i << 1 | 1] += tag[i], mn[i << 1 | 1] += tag[i];
			tag[i] = 0;
		} 
	}
	void Build(int i, int l, int r, LL f[], int seg[]) {
		if (l == r) {
			mn[i] = f[seg[l]];
			return;
		}
		int m = l + r >> 1;
		Build(i << 1, l, m, f, seg), Build(i << 1 | 1, m + 1, r, f, seg);
		PushUp(i);
	}
	void Add(int i, int l, int r, int v, int L, int R) {
		if (L > R || l > r) {
			return;
		}
		if (l <= L && R <= r) {
			mn[i] += v, tag[i] += v;
			return;
		}
		PushDown(i);
		int m = L + R >> 1;
		if (l <= m) {
			Add(i << 1, l, r, v, L, m);
		}
		if (m < r) {
			Add(i << 1 | 1, l, r, v, m + 1, R);
		}
		PushUp(i);
	}
	LL Min(int i, int l, int r, int L, int R) {
		if (L > R || l > r) {
			return 1e18;
		}
		if (l <= L && R <= r) {
			return mn[i];
		}
		PushDown(i);
		int m = L + R >> 1;
		LL res = 1e18;
		if (l <= m) {
			res = min(res, Min(i << 1, l, r, L, m));
		}
		if (m < r) {
			res = min(res, Min(i << 1 | 1, l, r, m + 1, R));
		}
		return res;
	} 
} tr;

int n, m, a[N], pos[N], dfn[N], siz[N], idx, fa[N][20], dep[N], seg[N];
LL f[N], down[N], up[N];
vector<int> e[N];

void S0(int x, int p) {
	dfn[x] = ++idx, siz[x] = 1, fa[x][0] = p, dep[x] = dep[p] + 1, seg[idx] = x;
	for (int i = 1; i < 20; i++) {
		fa[x][i] = fa[fa[x][i - 1]][i - 1];
	}
	for (int i : e[x]) {
		if (i != p) {
			S0(i, x);
			siz[x] += siz[i];
		}
	}
}

void S(int x, int p) {
	for (int i : e[x]) {
		if (i != p) {
			f[i] = f[x] + pos[i] - 1 - down[i] - up[i];  // 换根
			S(i, x);
		}
	}
}

int main() {
	cin.tie(0)->sync_with_stdio(false);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		cin >> a[i], pos[a[i]] = i;
	}
	for (int i = 1, x, y; i < n; i++) {
		cin >> x >> y, e[x].emplace_back(y), e[y].emplace_back(x);
	}
	S0(1, 0);
	for (int i = 1; i <= n; i++) {
		int x = a[i];
		down[x] = t.Q(dfn[x] + siz[x] - 1) - t.Q(dfn[x] - 1);  // 这里是统计 x 的子树
		for (int j : e[x]) {
			if (j != fa[x][0]) {
				up[j] = t.Q(dfn[j] + siz[j] - 1) - t.Q(dfn[j] - 1); 
			}
		}
		t.A(dfn[x], 1);  // 当前点也要加入
	}
	f[1] = accumulate(down + 1, down + 1 + n, 0LL);  // 求和
	S(1, 0);
	cout << *min_element(f + 1, f + 1 + n) << '\n';
	tr.Build(1, 1, n, f, seg);  // 维护 f 的最小值
	for (int x, u, v; m--;) {
		cin >> x, v = a[x + 1], u = a[x];
		swap(a[x], a[x + 1]);
		if (dfn[u] <= dfn[v] && dfn[v] <= dfn[u] + siz[u] - 1) {
			int w = v;
			for (int i = 19; i >= 0; i--) {
				if (dep[fa[w][i]] > dep[u]) {
					w = fa[w][i];  // 倍增找到 w
				}
			}
			tr.Add(1, dfn[v], dfn[v] + siz[v] - 1, -1, 1, n);  // 在 v 的子树中的情况
			tr.Add(1, 1, dfn[w] - 1, 1, 1, n), tr.Add(1, dfn[w] + siz[w], n, 1, 1, n);  // 除去 w 的子树的其他点，取 dfn 的两端即可
		} else if (dfn[v] <= dfn[u] && dfn[u] <= dfn[v] + siz[v] - 1) {
			int w = u;
			for (int i = 19; i >= 0; i--) {
				if (dep[fa[w][i]] > dep[v]) {
					w = fa[w][i];
				}
			}
			tr.Add(1, dfn[u], dfn[u] + siz[u] - 1, 1, 1, n);
			tr.Add(1, 1, dfn[w] - 1, -1, 1, n), tr.Add(1, dfn[w] + siz[w], n, -1, 1, n);  // 同上一个 if 的情况
		} else {
			tr.Add(1, dfn[u], dfn[u] + siz[u] - 1, 1, 1, n);  // 对 u 的子树修改
			tr.Add(1, dfn[v], dfn[v] + siz[v] - 1, -1, 1, n);  // 对 v 的子树修改
		}
		cout << tr.Min(1, 1, n, 1, n) << '\n';
	}
	return 0;
}
```
