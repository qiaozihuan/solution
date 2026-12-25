[传送门](https://www.luogu.com.cn/problem/P10278)

### 吐槽

~~这是我目前为止写过最讨厌的代码。~~\
这是 `Farmer John` 家的栅栏。（图片来源于 `int_4096`）![](https://cdn.luogu.com.cn/upload/image_hosting/pdmpvbd0.png)  \
~~所以为什么要使用双关键字，害得我调了三天。~~

## 题意简述：

有一个所有边都平行于坐标轴的环（两条共端点的边互相垂直并且端点无序），每次给出两个环上的点，给较短的路径上的所有端点 $+1$，问每个端点的权。

## 分析

### 思路：

找到环，然后破环做差分。\
好像很简单，但是并不好写呀。（~~真的很不好写~~）\
我们逐步解决问题。

### 一、建出环

有一个性质，将 $x$ 或 $y$ 一致的点按另一维排序，连接第 $2i - 1$ 个与第 $2i$ 个。

#### 感性证明

因为拐角全是直角，在同一条轴上必定是垂直进入，沿轴走一段，再垂直离开。![](https://cdn.luogu.com.cn/upload/image_hosting/inpz9gr9.png)\
端点并不重合，所以一定是很多这样的相离的段，大概就感性证明了。\
代码如下：

```cpp
struct Point {
	int x, y, id;
	void input(const int& _id) {
		scanf("%d%d", &x, &y);
		id = _id;
	}
};
bool cmp_x(const Point& u, const Point& v) {
	if (u.x != v.x) return u.x < v.x;
	return u.y < v.y;
}
bool cmp_y(const Point& u, const Point& v) {
	if (u.y != v.y) return u.y < v.y;
	return u.x < v.x;
}
void build() {
	a[n + 1] = {-1, -1, -1};
	for (int i = 1; i <= n + 1; i++)
		dx[i] = dy[i] = a[i]; // point 类
	std::sort(dx + 1, dx + 1 + n, cmp_x);
	for (int i = 1, pre = 1; i <= n; i++)
		if (i == n || dx[i].x != dx[i + 1].x) {
			for (int j = pre; j <= i; j += 2)
				add_edge(dx[j].id, dx[j + 1].id); // 两两连边
			pre = i + 1;
		}
	std::sort(dy + 1, dy + 1 + n, cmp_y);
	for (int i = 1, pre = 1; i <= n; i++)
		if (i == n || dy[i].y != dy[i + 1].y) {
			for (int j = pre; j <= i; j += 2)
				add_edge(dy[j].id, dy[j + 1].id);
			pre = i + 1;
		}
}
```

很显然的排序与连边吧！

### 二、找到环

很简单，使用 `dfs`。

```cpp
Point ring[N];
int rcnt, id[N]; // id 为从编号映射到在环上的位置
bool vis[N];
void dfs(int u) { //
	ring[++rcnt] = a[u];
	vis[u] = 1;
	for (int v : G[u])
		if (!vis[v])
			dfs(v);
}
```

### 三、找到点在哪条边上

简单讨论可以知道要么在垂直于 $x$ 轴的边上，要么在垂直于 $y$ 轴的边上。\
可以使用二分找到 $x$ 相同的左右界。然后二分 $y$ 坐标大于查询的点的点。（可能比较绕，看代码吧。）

```cpp
bool check(int num, int l, int r) { // 检查是否在线段上
	int pl = std::min(l, r), pr = std::max(l, r);
	return (pl <= num && num <= pr);
}
piir check_x(int x, int y) { // 询问 x, y 在垂直于 x 轴的哪条边
	Point idx = {x, y, 0};
	Point* l = std::lower_bound(dx + 1, dx + 1 + n, idx, cmp_x); // 确定 x 相同的左界
	if (l->x != x) return BadPos; // 找不到
	Point* r = std::upper_bound(dx + 1, dx + 1 + n, idx, cmp_x); // 确定 x 相同的开右界
	int u = std::lower_bound(l, r, idx, cmp_y)->id;
	for (int v : G[u])
		if (a[v].x == a[u].x) { // 要垂直于 x 轴
			piir res = {u, v};
			if (id[u] > id[v]) res = {v, u};
			if (res.first == 1 && res.second == ring[n].id)
				std::swap(res.first, res.second);
			if (!check(y, a[res.first].y, a[res.second].y)) return BadPos;
			return res;
		}
	return BadPos;
}
```

有 `if (!check(y, a[res.first].y, a[res.second].y)) return BadPos;` 这一行是因为有如下情况。![](https://cdn.luogu.com.cn/upload/image_hosting/3jpfi61r.png)\
找垂直于 $y$ 轴的边同理。

### 四、破环成链

针对样例一，破环之后得到 $1, 3, 2, 4, 1$（环上 `dfs` 得到的点，最后再添一个 $1$）。\
对于第一个询问 `2 1 1 5` 找到分别在边 $(4, 1)$ 与 $(3, 2)$ 上。
我们描述一条边将更靠前的点放在前面（上面代码也是这样的）。但对于 $(1, n)$ 我们始终把 $n$ 放在前面。\
对于在端点上的点，我们认为它在破环后靠左的那条边上（所以点 `1 5` 在边 $(3, 2)$ 上而并非边 $(2, 4)$ 上）。

### 五、差分

这里有 `corner case`，需要特判（端点和在同一段上）。\
先上代码（别害怕）。

```cpp
ll ans[N], rans[N];
void add(int l, int r) {
	ans[l]++, ans[r + 1]--;
}

for (int rep = 1, x, y, u, v; rep <= q; rep++) {
  scanf("%d%d%d%d", &x, &y, &u, &v);
  piir f = find(x, y), s = find(u, v);
  ll df = dis_sum[id[f.first]] + dis({x, y, 0}, a[f.first]);
  ll ds = dis_sum[id[s.first]] + dis({u, v, 0}, a[s.first]); // 到 1 的距离
  if (df > ds) std::swap(f, s), std::swap(x, u), std::swap(y, v); // f 为更靠左的
  piir sx = {x, y}, sy = {u, v};
  ll dist = dis_sum[id[s.first]] - dis_sum[id[f.second]] + dis({x, y, 0}, a[f.second]) + dis({u, v, 0}, a[s.first]); // 见下方图片
  if (f.first == s.first && f.second == s.second) // 在同一段时需特判
  	dist = dis({x, y, 0}, {u, v, 0});
  ll rhs = ring_dis - dist; // 用总环长减去这一段得到绕一圈的长度
  if (dist < rhs) {
  	int pl = f.first;
  	piir l = {a[pl].x, a[pl].y};
  	if (sx == l || sy == l) add(id[pl], id[pl]);
  	int pr = s.second;
  	l = {a[pr].x, a[pr].y};
  	if (sx == l || sy == l) add(id[pr], id[pr]); // 先判断端点。
  	if (f.first == s.first && f.second == s.second)
  		continue;
  	add(id[f.second], id[s.first]); // 在同一段不应有这个
  } else {
  	add(1, id[f.first]);
  	if (s.second != 1)
  		add(id[s.second], n);
  	if (f.first == s.first && f.second == s.second) // 此时在同一段无需再判断端点，可以自行画图理解
  		continue;
  	int pl = f.second;
  	piir l = {a[pl].x, a[pl].y};
  	if (sx == l || sy == l) add(id[pl], id[pl]);
  	pl = s.first, l = {a[pl].x, a[pl].y};
  	if (sx == l || sy == l) add(id[pl], id[pl]); // 判断端点
  }
}
```

![](https://cdn.luogu.com.cn/upload/image_hosting/w1il1oa8.png)\
上图是求 `dist` 的方法。\
当需要绕一圈时，分别做一个前缀加和后缀加。但注意 `s` 为 $(n, 1)$ 时不应再有后缀（显然）。\
判断端点其实比较复杂，因为想要真正理解还是要自己手玩（才不是因为我不想画了），所以请自己画图理解。

### 六、Code

~~觉得题解区的都比较丑，结果自己写出来也不好看啊。。。~~

```cpp
#include <cstdio>
#include <algorithm>
#include <vector>
#include <cassert>
#include <utility>
#include <cmath>
using std::vector;
typedef long long ll;
const int N = 200005;
int q, n;
struct Point {
	int x, y, id;
	void input(const int& _id) {
		scanf("%d%d", &x, &y);
		id = _id;
	}
};
Point a[N], copy[N], same[N];
int top = 0;
vector<int> G[N];
ll dis(const Point& u, const Point& v) {
	return std::abs(u.x - v.x) + std::abs(u.y - v.y);
}
ll dis_sum[N], ring_dis;
bool cmp_x(const Point& u, const Point& v) {
	if (u.x != v.x) return u.x < v.x;
	return u.y < v.y;
}
bool cmp_y(const Point& u, const Point& v) {
	if (u.y != v.y) return u.y < v.y;
	return u.x < v.x;
}
void add_edge(int u, int v) {
	G[u].push_back(v);
	G[v].push_back(u);
}
Point dx[N], dy[N];
void build() { // to build edges;
	a[n + 1] = {-1, -1, -1};
	for (int i = 1; i <= n + 1; i++)
		dx[i] = dy[i] = a[i];
	std::sort(dx + 1, dx + 1 + n, cmp_x);
	for (int i = 1, pre = 1; i <= n; i++)
		if (i == n || dx[i].x != dx[i + 1].x) {
			for (int j = pre; j <= i; j += 2)
				add_edge(dx[j].id, dx[j + 1].id);
			pre = i + 1;
		}
	std::sort(dy + 1, dy + 1 + n, cmp_y);
	for (int i = 1, pre = 1; i <= n; i++)
		if (i == n || dy[i].y != dy[i + 1].y) {
			for (int j = pre; j <= i; j += 2)
				add_edge(dy[j].id, dy[j + 1].id);
			pre = i + 1;
		}
}
Point ring[N];
int rcnt, id[N]; // id 为从编号映射到在环上的位置
bool vis[N];
void dfs(int u) { // to find the circle;
	ring[++rcnt] = a[u];
	vis[u] = 1;
	for (int v : G[u])
		if (!vis[v])
			dfs(v);
}
typedef std::pair<int, int> piir;
const piir BadPos = {-1, -1};
bool check(int num, int l, int r) {
	int pl = std::min(l, r), pr = std::max(l, r);
	return (pl <= num && num <= pr);
}
piir check_x(int x, int y) { // 找 x, y 在垂直于 x 轴的边
	Point idx = {x, y, 0};
	Point* l = std::lower_bound(dx + 1, dx + 1 + n, idx, cmp_x);
	if (l->x != x) return BadPos;
	Point * r = std::upper_bound(dx + 1, dx + 1 + n, idx, cmp_x);
	int u = std::lower_bound(l, r, idx, cmp_y)->id;
	for (int v : G[u])
		if (a[v].x == a[u].x) {
			piir res = {u, v};
			if (id[u] > id[v]) res = {v, u};
			if (res.first == 1 && res.second == ring[n].id)
				std::swap(res.first, res.second);
			if (!check(y, a[res.first].y, a[res.second].y)) return BadPos;
			return res;
		}
	return BadPos;
}
piir check_y(int x, int y) { // 同上，变为 y 轴
	Point idx = {x, y, 0};
	Point* l = std::lower_bound(dy + 1, dy + 1 + n, idx, cmp_y);
	if (l->y != y) return BadPos;
	Point * r = std::upper_bound(dy + 1, dy + 1 + n, idx, cmp_y);
	int u = std::lower_bound(l, r, idx, cmp_x)->id;
	for (int v : G[u])
		if (a[v].y == a[u].y) {
			piir res = {u, v};
			if (id[u] > id[v]) res = {v, u};
			if (res.first == 1 && res.second == ring[n].id)
				std::swap(res.first, res.second);
			if (!check(x, a[res.first].x, a[res.second].x)) return BadPos;
			return res;
		}
	return BadPos;
}
piir find(int x, int y) {
	piir r = check_x(x, y), l = check_y(x, y);
	piir END = {ring[n].id, 1};
	piir cur = {x, y}, fir = {a[1].x, a[1].y};
	if (l == END && cur == fir) return l;
	if (r == END && cur == fir) return r;
	if (r != BadPos && (l == BadPos || id[l.first] > id[r.first])) return r;
	if (l != BadPos && (r == BadPos || id[r.first] > id[l.first])) return l;
	return r;
}
ll ans[N], rans[N];
void add(int l, int r) {
	ans[l]++, ans[r + 1]--;
}
void solve() {
	for (int rep = 1, x, y, u, v; rep <= q; rep++) {
		scanf("%d%d%d%d", &x, &y, &u, &v);
		piir f = find(x, y), s = find(u, v);
		ll df = dis_sum[id[f.first]] + dis({x, y, 0}, a[f.first]);
		ll ds = dis_sum[id[s.first]] + dis({u, v, 0}, a[s.first]);
		if (df > ds) std::swap(f, s), std::swap(x, u), std::swap(y, v);
		piir sx = {x, y}, sy = {u, v};
		ll dist = dis_sum[id[s.first]] - dis_sum[id[f.second]] + dis({x, y, 0}, a[f.second]) + dis({u, v, 0}, a[s.first]);
		if (f.first == s.first && f.second == s.second)
			dist = dis({x, y, 0}, {u, v, 0});
		ll rhs = ring_dis - dist;
		if (dist < rhs) {
			int pl = f.first;
			piir l = {a[pl].x, a[pl].y};
			if (sx == l || sy == l) add(id[pl], id[pl]);
			int pr = s.second;
			l = {a[pr].x, a[pr].y};
			if (sx == l || sy == l) add(id[pr], id[pr]);
			if (f.first == s.first && f.second == s.second)
				continue;
			add(id[f.second], id[s.first]);
		} else {
			add(1, id[f.first]);
			if (s.second != 1)
				add(id[s.second], n);
			if (f.first == s.first && f.second == s.second)
				continue;
			int pl = f.second;
			piir l = {a[pl].x, a[pl].y};
			if (sx == l || sy == l) add(id[pl], id[pl]);
			pl = s.first, l = {a[pl].x, a[pl].y};
			if (sx == l || sy == l) add(id[pl], id[pl]);
		}
	}
}
int main() {
	//qwq
	scanf("%d%d", &q, &n);
	for (int i = 1; i <= n; i++)
		a[i].input(i);
	build();
	dfs(1);
	for (int i = 1; i <= n; i++)
		ring_dis += dis(ring[i], ring[(i == n) ? 1 : i + 1]), id[ring[i].id] = i;
	for (int i = 2; i <= n; i++)
		dis_sum[i] += dis_sum[i - 1] + dis(ring[i], ring[i - 1]);
	solve();
	for (int i = 1; i <= n; i++)
		ans[i] += ans[i - 1];
	for (int i = 1; i <= n; i++)
		rans[ring[i].id] = ans[i];
	for (int i = 1; i <= n; i++)
		printf("%lld\n", rans[i]);
	return 0;
}
```

做这种题还是要仔细呀。
