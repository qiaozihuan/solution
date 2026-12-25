这是一个更便于理解的做法，时间可能慢一点但是复杂度正确。

## 题意

原题已经非常清晰。 [____题目链接____](https://www.luogu.com.cn/problem/P11820)

## 分析

### step 1

如果题目只是让**判断是否有解**，应该怎么做？

由于此时器材之间互不影响，如果每一种器材都有解，那么整个题就有解。所以考虑一种器材什么时候有解。

如果 $l_i$ 各不相同，显然是有解的，我们直接让每个人在 $l_i$ 健身就可以了。

但很可能 $l_i$ 相同，此时就要决策，让一个更紧迫的人先健身，其它的往后延。

具体来说，从左往右扫描时间 $t$，将：

- 刚好从 $t$ 开始，也就是 $l_i$ 等于 $t$ 的。
- 前面没匹配到时间，顺延到 $t$ 的。

从中选最紧迫，也就是 $r_i$ 最小的放在这个位置，然后其它继续往后拖。

此时的无解条件是什么？如果在某一时刻 $t_0$，所有顺延到 $t_0$ 的人，其中存在一个人，有 $r_i<t_0$，也就是延了半天已经超过右端点的限制了，那这个人就无法健身，无解。

我们发现无论是上面安排“最紧迫的人”，还是判断是否无解，都要取出 $r_i$ 最小的。

所以维护小根堆，从左往右遍历 $t$，遍历到一个 $l_i$ 就把对应的 $r_i$ 加入，每个 $t$ 都取出**一个**最小的 $r_i$ 分配掉，过程中判断无解即可。

### step 2

考虑原题。现在要让没人的时间点尽量多，怎么处理？

每个器材用的总时间是固定的等于用这个器材的人数，所以要让**所有器材之间使用的时间点尽量重叠**。换句话说，就是**一个人健身的时候，让能健身的都健掉**。

从左往右遍历所有时间，当一个人要健身的时候，能一起健身的都处理掉。

所以现在的问题就是，怎样选一个人的健身时间，使得能一起健身的人尽量多？

由于我们是从左往右遍历的，所以优先遍历到的时间点，能一起健身的人就很少，因为现在还很早，很多 $l_i$ 都还在后面。反之，如果把它拖到最后面，也就是不能再拖（到达 $r_i$），此时能一起健身的人都在，这样统一处理，更优。

所以现在的贪心和刚刚是反过来的，让**所有人先预计在 $\boldsymbol{r_i}$ 健身**。具体来说，如果遍历到一个人到右端点 $r_i$ 了，必须健身了，就让所有 $l_j\le r_i$ 的 $j$ 都健身，把这些人预计的 $r_i$ 删除。

### step 3

很容易想到问题：同一种器材有两个人 $a$ 和 $b$ 他们 $r_a=r_b$，此时肯定是不能让他们同时健身的。

所以就要预先把这种情况排除掉，也就是把一个人的预计 $r_i$ 往前挪到不重合的位置。

怎么往前挪很明显，往前移一格即可，关键是**选哪个留下**。仔细思考就会发现，往前挪了之后可能还是会冲突，那又得决策哪个留下，剩下的又要继续往前。

所以**从右往左**遍历 $t$，如果有一个人 $t<l_i$，挪出区间了，那这个人再也分配不了了，所以往前挪的决策是很重要的。

这又是一个显然的贪心，选 $l_i$ 较小，也就是**限制更松的往前**；$l_i$ 较大，也就是**限制更紧的留下**。如果这样都会把一些人挪出限制，那就无解。

于是就结束了。

## 实现

把刚刚的思路理一遍。

### part 1

出题人非常无聊，$k \le 10^9$，所以我们先离散化。

---

这里 $pid$ 是个 $\operatorname{map}$ 来储存映射。

```
scan(n, ptot);
for (int i = 1, p; i <= n; i++) {
	scan(per[i].l, per[i].r);
	scan(p), stap[i] = p, orgp[i] = p;
}
std::sort(stap + 1, stap + n + 1);
ptot = std::unique(stap + 1, stap + n + 1) - stap - 1;
for (int i = 1; i <= ptot; i++) pid[stap[i]] = i;
for (int i = 1; i <= n; i++) per[i].p = pid[orgp[i]];
```

---

### part 2

对每个 $p$ 的所有人，获得每个人真实、不冲突的 $r_i$，也就是上面 step 3 往前挪的过程。

要把一堆东西往前挪，然后每次找出 $l_i$ 最小的删除……

> 左偏树是 **一种** 支持在 $O(\log_2 n)$ 的时间复杂度内进行合并的 **堆式** 数据结构。$^{[1]}$

::::success[左偏树模板]
```
namespace LH {
	static constexpr int NODE = MAXN;
	std::map<int, int> rt; int tot;
	std::set<int> All;
	struct node {
		int lson, rson, dis;
		pair val; node() {}
		node(pair val_) : val(val_),
			lson(0), rson(0), dis(0) {}
	} t[NODE];
	#define ls(p) t[p].lson
	#define rs(p) t[p].rson
	inline void Init(void) {
		rt.clear(), tot = 0, All.clear();
	}
	inline void pushup(int p) {
		t[0].dis = -1, t[p].dis = t[rs(p)].dis + 1;
	}
	inline void create(int &p, pair x) {
		t[p = ++tot] = node(x), pushup(p);
	}
	int merge(int p, int q) {
		if (p == 0) return q;
		else if (q == 0) return p;
		if (t[p].val < t[q].val) swap(p, q);
		rs(p) = merge(rs(p), q);
		if (t[ls(p)].dis < t[rs(p)].dis)
			swap(ls(p), rs(p));
		return pushup(p), p;
	}
	void Insert(int pos, int x, int id) {
		int np; create(np, mkp(x, id));
		rt[pos] = merge(rt[pos], np), All.insert(pos);
	}
	inline bool Empty(int pos) { return rt[pos] == 0; }
	inline pair Top(int pos) { return t[rt[pos]].val; }
	void Erasetop(int pos) { rt[pos] = merge(ls(rt[pos]), rs(rt[pos])); }
	void Merge(int x, int y) { rt[x] = merge(rt[x], rt[y]); }
	#undef ls
	#undef rs
}
```
::::

我们考虑对每个 $t$ 都建一棵左偏树，然后从右往左合并，每次合并后，取出堆顶并删除，再往左合并。

---

先把所有都塞进去。

```
using LH::All; LH::Init();
for (int i = 0; i < il[p].size(); i++)
	LH::Insert(il[p][i].r, il[p][i].l, i);
```


从后往前遍历出现的 $r_i$，则当前这一堆东西能分配的区间为 $(All_{i-1},All_i]$，剩下的就要和 $All_{i-1}$ 的合并了。

所以循环条件 `t > l && !LH::Empty(r)`：

- 到 $All_{i-1}$ 了，要重新合并了，结束。
- 所有都删光了，再往前没意义，结束。

对于每一个 $t$，找出堆中最大的 $l_i$，如果 $t$ 已经小于 $l_i$ 了，就无解；否则就更新 $r_i$，然后删掉。

结束后要把剩下的和前面的合并。

```
for (auto it = All.rbegin(); it != All.rend(); it++) {
	auto nxt = it; nxt++; int r = *it;
	int l = (nxt == All.rend() ? 0 : *nxt);
	for (int t = r; t > l && !LH::Empty(r); t--) {
		if (LH::Top(r).fst > t) std::cout << strans, exit(0);
		else il[p][LH::Top(r).scd].r = t, LH::Erasetop(r);
	}
	LH::Merge(l, r);
}
```

如果 $t$ 到 $1$ 之前还有剩下的，说明分配不完，也无解（这里是最后都塞到 $0$ 里面）。

```
if (!LH::Empty(0)) std::cout << strans, exit(0);
```

---

### part 3

现在所有 $r_i$ 都没冲突了，无解也判完了，就进行刚刚的分配，也就是**让“迫不得已健身的人”带上一堆人一起健身**那一步，并统计有多少“迫不得已健身的人”即为答案。

---

先把所有事件都加入：$-1$ 表示加入 $l_i$，已经可以被带着一起健身了；$1$ 表示加入 $r_i$，必须要健身了。如果被别人带着一起健身了，就把这个人的 $r_i$，也就是 $1$ 删去。

按时间排好序。

```
for (int p = 1; p <= ptot; p++) {
	for (auto &it : il[p]) {
		evs.emplace_back(it.l, it.r, -1, it.id, p);
		evs.emplace_back(it.r, it.r, 1, it.id, p);
	}
}
sort(evs.begin(), evs.end());`
```

$cur_p$ 储存所有当前能健身且器材编号为 $p$ 的人，按 $r_i$ 排序；$usp$ 储存所有当前有人能健身的 $p$，小优化。

- 如果遇到 $-1$，就把这个人塞进去。
- 如果遇到 $1$，并且这个人还没有健身，就要被迫健身了，调用 $\operatorname{operate}$。

```
for (event &ev : evs) {
	if (ev.type == -1) {
		cur[ev.p].insert(person2(ev.r, ev.id));
		usp.insert(ev.p);
	} else {
		if (cur[ev.p].find(person2(ev.r, ev.id))
			== cur[ev.p].end()) continue;
		operate(ev.t), cnt++;
	}
}
```

来看 $\operatorname{operate}$ 函数。

由于每个器材只能删一个，所以现在取出 $cur_p$ 头是最优的。

这里是因为 $cur$ 存储的是 $r_i$，队头是 $r$ 最小的，先把最小的处理掉是最优的，因为刚刚说过 $r$ 要是较大，可以跟后面合并。

如果空了，从 $usp$ 里面删去；过程中空的用 $sil$ 存储，最后统一删。

```
inline void operate(int curt) {
	static std::vector<int> sil; sil.clear();
	for (int p : usp) {
		auto it = cur[p].begin();
		ans[(*it).id] = curt, cur[p].erase(it);
		if (cur[p].empty()) sil.emplace_back(p);
	}
	for (int p : sil) usp.erase(p);
}
```

结束。

## 复杂度

所有排序 $O(n \log n)$。

设 $cnt_p$ 为使用 $p$ 器材的人数，显然：

$$\sum_{p=1}^{ptot}cnt_p=n$$

则左偏树操作：

$$\sum_{p=1}^{ptot} O(cnt_p \log cnt_p)\le O(n \log n)$$

最后 $\operatorname{operate}$ 的复杂度不太直观，但是可以看到每个事件最多遍历两次，共 $2n$ 个事件，所以复杂度 $O(n\log n)$。

总复杂度 $O(n\log n)$，瓶颈在于排序和可并堆维护。

## 代码

其实题解区大佬们的纯 $\operatorname{set}$ 维护我没怎么看懂。

我觉得可能可并堆的写法更好调，脑子不容易乱，但是码量大一点，其实也还好。

代码有注释，放心看。

::::success[AC code]
```
#include <bits/stdc++.h>
#define fst first
#define scd second
#define mkp std::make_pair
#define pair std::pair<int, int>

namespace FIO {
	constexpr int Buf = (int)(1e6) + 10;
	inline char fgetchar(void) {
		static char buf[Buf];
		static char *p1 = buf, *p2 = buf;
		if (p1 != p2) return *p1++;
		int len = fread(buf, 1, Buf, stdin);
		p1 = buf, p2 = buf + len;
		return len == 0 ? EOF : *p1++;
	}
	#define g fgetchar
	#define p putchar
	#define is(a) ('0' <= a && a <= '9')
	template <typename T> inline void scan(T &x) {
		x = 0; int f = 1; char a = g();
		for (; !is(a); a = g()) if (a == '-') f = -1;
		for (; is(a); a = g()) x = (x << 1) + (x << 3) + (a ^ '0'); x *= f;
	}
	template <typename T> inline void print(T x) {
		if (x < 0) p('-'), x = -x;
		if (x >= 10) print(x / 10);
		p('0' + x % 10);
	}
	inline void scan(void) {}
	inline void print(void) {}
	template <typename T, typename... Args>
	void scan(T &x, Args &... other) { scan(x), scan(other...); }
	template <typename T, typename... Args>
	void print(T x, char e, Args ...other) { print(x), p(e), print(other...); }
	#undef g
	#undef p
	#undef is
} using namespace FIO;

static const int inf = 0x3f3f3f3f;
inline int max(int a, int b) { return a > b ? a : b; }
inline int min(int a, int b) { return a < b ? a : b; }
inline void swap(int &a, int &b) { (a ^ b) && (a ^= b ^= a ^= b); }

static constexpr int MAXN = (int)(1e6) + 10;
static constexpr int MAXP = MAXN;
const std::string strans = "NIE"; // 无解 

namespace LH {
	static constexpr int NODE = MAXN;
	std::map<int, int> rt; int tot;
	// 这里因为 t 的范围大，所以用 map 维护每个 t 的根 
	std::set<int> All; // 所有出现过的 r 
	struct node {
		int lson, rson, dis;
		pair val; node() {}
		// 这里的 val 为 {l, id}，也就是左端点和人的编号 
		node(pair val_) : val(val_),
			lson(0), rson(0), dis(0) {}
	} t[NODE];
	#define ls(p) t[p].lson
	#define rs(p) t[p].rson
	inline void Init(void) {
		rt.clear(), tot = 0, All.clear();
	}
	inline void pushup(int p) {
		t[0].dis = -1, t[p].dis = t[rs(p)].dis + 1;
	}
	inline void create(int &p, pair x) {
		t[p = ++tot] = node(x), pushup(p);
	}
	int merge(int p, int q) {
		if (p == 0) return q;
		else if (q == 0) return p;
		if (t[p].val < t[q].val) swap(p, q);
		rs(p) = merge(rs(p), q);
		if (t[ls(p)].dis < t[rs(p)].dis)
			swap(ls(p), rs(p));
		return pushup(p), p;
	}
	void Insert(int pos, int x, int id) {
		int np; create(np, mkp(x, id));
		rt[pos] = merge(rt[pos], np), All.insert(pos);
	}
	inline bool Empty(int pos) { return rt[pos] == 0; }
	inline pair Top(int pos) { return t[rt[pos]].val; }
	void Erasetop(int pos) { rt[pos] = merge(ls(rt[pos]), rs(rt[pos])); }
	void Merge(int x, int y) { rt[x] = merge(rt[x], rt[y]); }
	#undef ls
	#undef rs
}

struct person {
	int l, r, p; person() {}
} per[MAXN];

struct person1 {
	int l, r, id; person1() {}
	person1(int l_, int r_, int id_) :
		l(l_), r(r_), id(id_) {}
	inline friend bool operator<
	(const person1 &a, const person1 &b)
	{ return a.r < b.r; }
}; std::vector<person1> il[MAXP];
// 每个 p 开始时是独立的，分开用 vector 存储 

struct person2 {
	int r, id; person2() {}
	person2(int r_, int id_) :
		r(r_), id(id_) {}
	inline friend bool operator<
	(const person2 &a, const person2 &b)
	{ return a.r != b.r ? a.r < b.r : a.id < b.id; }
}; std::set<person2> cur[MAXP];

struct event { // 每个事件 
	int t, r, type, id, p; event() {}
	event(int t_, int r_, int type_, int id_, int p_) :
		t(t_), r(r_), type(type_), id(id_), p(p_) {}
	inline friend bool operator<
	(const event &a, const event &b)
	{ return a.t != b.t ? a.t < b.t : a.type < b.type; }
}; std::vector<event> evs;

int n, ptot, tot; std::map<int, int> pid;
int stap[MAXN], orgp[MAXN], cnt, ans[MAXN];
std::unordered_set<int> usp;
void getr(int p);
inline void operate(int curt);

signed main(void) {
//	freopen("test.in", "r", stdin);
//	freopen("test.out", "w", stdout);
//	operate_ios();
	scan(n, ptot);
	for (int i = 1, p; i <= n; i++) {
		scan(per[i].l, per[i].r);
		scan(p), stap[i] = p, orgp[i] = p;
		// orgp 为原本每个 p_i 的编号 
	}
	std::sort(stap + 1, stap + n + 1); // stap 用来离散化 
	ptot = std::unique(stap + 1, stap + n + 1) - stap - 1;
	for (int i = 1; i <= ptot; i++) pid[stap[i]] = i;
	for (int i = 1; i <= n; i++) per[i].p = pid[orgp[i]];
	for (int i = 1; i <= n; i++)
		il[per[i].p].emplace_back
			(per[i].l, per[i].r, i); // 分类存储 
	for (int p = 1; p <= ptot; p++) getr(p); // 更新 r 
	for (int p = 1; p <= ptot; p++) {
		for (auto &it : il[p]) {
			evs.emplace_back(it.l, it.r, -1, it.id, p); // 进入 
			evs.emplace_back(it.r, it.r, 1, it.id, p); // 退出 
		}
	}
	sort(evs.begin(), evs.end());
	for (event &ev : evs) {
		if (ev.type == -1) {
			cur[ev.p].insert(person2(ev.r, ev.id));
			usp.insert(ev.p);
		} else {
			if (cur[ev.p].find(person2(ev.r, ev.id))
				== cur[ev.p].end()) continue;
				// 如果没找到，说明从 cur 里面被删除了，就跳过 
			operate(ev.t), cnt++; // 迫不得已要健身了，cnt++ 
		}
	}
	print(cnt, '\n');
	for (int i = 1; i <= n; i++) print(ans[i], '\n');
	return 0;
}

void getr(int p) {
	using LH::All; LH::Init();
	for (int i = 0; i < il[p].size(); i++)
		LH::Insert(il[p][i].r, il[p][i].l, i);
	for (auto it = All.rbegin(); it != All.rend(); it++) {
		auto nxt = it; nxt++; int r = *it;
		int l = (nxt == All.rend() ? 0 : *nxt);
		// 如果到最前面了，那左端点是 1，可以看作 l = 0 
		for (int t = r; t > l && !LH::Empty(r); t--) {
			if (LH::Top(r).fst > t) std::cout << strans, exit(0);
			else il[p][LH::Top(r).scd].r = t, LH::Erasetop(r);
		}
		LH::Merge(l, r); // 注意是把后面的合并到前面 
	}
	if (!LH::Empty(0)) std::cout << strans, exit(0);
}

inline void operate(int curt) {
	static std::vector<int> sil; sil.clear();
	for (int p : usp) {
		auto it = cur[p].begin();
		ans[(*it).id] = curt, cur[p].erase(it); // 更新、移除 
		if (cur[p].empty()) sil.emplace_back(p); // 空了，要删 
	}
	for (int p : sil) usp.erase(p); // 删掉空的 
}
```
::::

### 注释

$[1]$ 若不了解左偏树，可参考[可并堆模板](https://www.luogu.com.cn/problem/P3377)和[这篇题解](https://www.luogu.me/article/j1mqfet0)，此段文字引用自这篇题解。
