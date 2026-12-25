~~走之兄：简单构造为什么不降（~~

鸣谢：windows 自带画板与和我打一辈子 oi 的双飞燕鼠标（hyw

---

考场上打表的我得出了一个惊天事实：即使允许重复交换，你得出来的答案也不可能更大。

也就是说，我在树上钦定一些边要匹配，一定存在一种交换的方法，使得 满足这些匹配边两端点颜色相同 并且 不会交换同一个元素两次。

证明？构造即证明，莫急见下：

我们先用普通的贪心找出一个数量最多的匹配方式。

接下来，我们把颜色抽象成一个节点，把匹配抽象成一条连接两端点颜色的边。

可能会像这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/yojjirc1.png)

（只有金色的匹配边 $(1,2),(3,4)$ 会加入抽象后的图中，没有匹配的原树边 $(2,3)$ 就没有加入抽象图中）。

你可以说一条边有『两极』，就像磁铁那样。

我们在原图中交换两个节点，也可以对应地体现到抽象图中，就是交换某两个『极』:

![](https://cdn.luogu.com.cn/upload/image_hosting/u7ehjg69.png)

然后一个匹配同色，就意味着抽象图中一条边的『两极』同色。

ok，我们思考在抽象后的新图中，要怎么做到不重复地交换使得每条边的『两极』同色。

首先分析一下：

- 假如一个匹配一开始两个端点就是同色的，那么体现在新图上，就是出现了一个孤点与自环，我们显然不用管它。

- 假如一种颜色对应的两个点在最一开始的匹配中没有出现在任何匹配边中，那么这两个点几乎没用，我们决定不管它。

- 接下来的情况就是，一个颜色对应的两个点不同时在一条匹配边上，并且要么两个点都出现在匹配边中，要么一个在匹配边中，一个不在。

举个例子：

![](https://cdn.luogu.com.cn/upload/image_hosting/ub0rhek8.png)

红色的两个节点都出现在匹配边中，体现到新图中，红色的度数就是 $2$；

而蓝色和绿色只有一个节点出现在匹配边中，所以新图中它们的度为 $1$。

（由于没有出现在匹配边中的另外一个节点我们还要留着有用，所以我也把它们在新图中把它们画出来了）

如果一个颜色不出现在任何匹配中那它在新图中就是一个孤点，我们肯定不管它。

所以啊所以，我们分析一波，发现新图中每个点度数显然 $\le 2$，因为一种颜色最多出现在两个匹配边中。

符合这个条件的连通分量只有两种情况：

- 环。我们直接这样操作：

  ![](https://cdn.luogu.com.cn/upload/image_hosting/qb7zts6e.png)

  就是从一个颜色出发，两边同时行进，从交换一个同色和一个异色开始，后面走一步换一下，直到走到相同边。

  可能代码里面会更好理解一点。

- 链。其实是类似的：

  ![](https://cdn.luogu.com.cn/upload/image_hosting/odl8s3er.png)

  就是我们需要引入链的某个端点中的另一个没有出现在匹配边中的节点，然后钦定从端点开始，做和环一样的步进交换。

代码可能更好看一点：

```c++
#include <iostream>
#include <cassert>
#include <vector>
using namespace std;

/*
start: 9:04
over: 9:37
debug: 10:53
*/

const int MAXN = 2e5 + 5;
typedef pair<int, int> pii;
int T, n, a[MAXN], dep[MAXN], fa[MAXN], tot;
vector<int> t1[MAXN], col[MAXN];
vector<pii> t2[MAXN], op;
bool used[MAXN]; pii twin[MAXN];

void dfs1(int u) {
	used[u] = false;
	for (int v : t1[u]) {
		if (v == fa[u]) continue;
		dep[v] = dep[u] + 1;
		fa[v] = u; dfs1(v);
	} col[dep[u]].push_back(u);
}

int listhead(int u, int f = 0) {
	if (t2[u].size() == 1 && f) return u;
	for (pii p : t2[u]) {
		int v = a[p.second];
		if (v == f) continue;
		return listhead(v, u);
	}
}

void buildT2() {
	for (int i = 0; i <= 2 * n; i ++) col[i].clear();
	for (int i = 1; i <= n; i ++) twin[i] = {0, 0};
	for (int i = 1; i <= n; i ++) t2[i].clear();
	dfs1(1); for (int i = 1; i <= 2 * n; i ++) {
		if (twin[a[i]].first == 0) twin[a[i]].first = i;
		else twin[a[i]].second = i;
	} for (int d = 2 * n; ~d; d --) for (int u : col[d])
		if (used[u] || used[fa[u]]) continue;
		else { used[u] = used[fa[u]] = true; tot ++; 
			   if (a[u] == a[fa[u]]) continue;
			   t2[a[u]].push_back({u, fa[u]});
			   t2[a[fa[u]]].push_back({fa[u], u}); }
}

//***** 核心代码起始

inline int brother(int x) {
  // 找到同颜色的另一个节点
	pii & p = twin[a[x]];
	if (x == p.first) return p.second;
	return p.first;
} inline int match(int x) {
  // 找到匹配边中该点对应匹配的点
	for (pii e : t2[a[x]])
		if (e.first == x) return e.second;
	assert(false);
}

inline void solve(int mat, int bro) {
  // 不断循环，步进交换
	for (used[a[mat]] = true; mat != bro; ) {
		op.push_back({mat, bro});
		mat = match(mat), bro = brother(bro);
		used[a[bro]] = true; swap(mat, bro);
	}
}

void solveall() {
  // 优先处理链，然后再处理环
	for (int i = 1; i <= n; i ++) used[i] = false;
	for (int i = 1; i <= n; i ++) {
		if (used[i]) continue;
		if (t2[i].size() == 1) {
			int x = i, y = listhead(i);
			solve(t2[x][0].first, brother(t2[y][0].first));
		}
	} for (int i = 1; i <= n; i ++) {
		if (used[i]) continue;
		if (t2[i].size() == 0) continue;
		solve(t2[i][0].first, t2[i][1].second);
	}
}

//***** 核心代码结束

signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	for (cin >> T; T --; ) {
		cin >> n; op.clear(); used[0] = true; tot = 0;
		for (int i = 1; i <= 2 * n; i ++) cin >> a[i];
		for (int i = 1; i <= 2 * n; i ++) t1[i].clear();
		for (int i = 2; i <= 2 * n; i ++) {
			int u, v; cin >> u >> v;
			t1[u].push_back(v);
			t1[v].push_back(u);
		} buildT2(); solveall(); cout << tot << ' ' << op.size() << '\n';
		for (pii p : op) cout << p.first << ' ' << p.second << '\n';
	} return 0;
}
```

然后就是这样了，按照走之兄的话就是 too simple too ez
