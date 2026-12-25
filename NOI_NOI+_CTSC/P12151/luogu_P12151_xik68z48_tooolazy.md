### 题意

本文段截取自个人小记。

> [**P12151 【MX-X11-T5】「蓬莱人形 Round 1」俄罗斯方块**](https://www.luogu.com.cn/problem/P12151)
>
> 给定一个长度为 $n$ 的序列，其中每个元素由 $(h_i,a_i,b_i)$  三元组组成，再给出一个整数 $k$。
>
> 你可以进行若干次操作，每次操作选择一个下标 $i$，然后让 $h_i$ 增加 $a_i$，并选定一个 $j\in[i+1,i+k]$，让 $h_j$ 减少 $b_i$，每个下标只能操作一次。
>
> 给出若干次询问 $(l_i,r_i,x_i)$，回答能否只操作 $[l_i,r_i]$ 间的下标，使得区间内所有 $a_i\le x$，回答 `Yes` 或 `No`。
>
> 极限数据：$3$ 次多测，$1\le k\le 5$，值域 $10^6$，$n\le2\times10^4,q\le10^5$，时限 $4\ \rm s$。

本文分三段，详细介绍此题思考历程，主打清新与自然顺畅。

### Phase A. 动态规划部分

> 操作本身的意义就是——让稍小的 $i$ 吃亏，受到 $+a_i$ 变得稍劣，从而赚取优化 $j\in[i+1,i+k]$ 的机会，使之 $-b_i$ 变得更优，达到一个『劫富济贫』的效果（谔谔你语文怎么能这么差...
>
> 由于 $k$ 很小，所以考虑状态压缩。**先来做全局询问**，我们设状态 $f(i,S)$ 表示最小化前缀 $[1,i]$ 内的 $\max h_j$，用 $S$ 来记录 $[i-k+1,i]$ 各元素的操作情况。每个元素的操作情况具体分三种：
>
> 1. 其没有被操作过（指 **没有** 给自己加入 $+a_j$ 的增量，更不可能分配 $-b_j$ 的增量给别人）。
> 2. 其已经确定被操作过，加入了 $+a_j$ 的增量，并且 $-b_j$ 的增量也 **已经分配** 到 $[1,i]$ 中的某个位置。
> 3. 其已经确定被操作过，加入了 $+a_j$ 的增量，但 $-b_j$ 的增量还 **没有确定（要）分配** 到 $[i+1,n]$ 中的哪个位置。
>
> 我们把 1, 2. 两情况统称为 **确定态**，3. 称为 **未定态**，因为前者不对 $[i+1,n]$ 的下标产生后续的影响。
>
> 将未定态的 $i$ 记录到 $S$ 中，确定态不加入集合，进行动态规划。每次枚举 $S$ 的子集 $T$，令之贡献到 $h_{i+1}$，进行后续转移：
> $$
> \begin{array}{}
> \max\Bigg\{f(i,S),h_{i+1}-\displaystyle\sum_{j\in T}b_j\Bigg\}&\rarr&{\rm chk}\displaystyle\min_{T\subset S}\Big\{f(i+1,S/T)\Big\}\\
> \max\Bigg\{f(i,S),h_{i+1}-\displaystyle\sum_{j\in T}b_j+a_{i+1}\Bigg\}&\rarr&{\rm chk}\displaystyle\min_{T\subset S}\Big\{f(i+1,S/T\cup\{i+1\})\Big\}
> \end{array}
> $$
> 为了符合题面，我们要求，如果 $S$ 里面包含了 $i-k+1$，那么 $T$ 必须也选上 $i-k+1$，否则不进行转移。子集枚举有 $O(3^k)$，单询问暴力，则时间复杂度可以做到 $O(nq3^k)$，可以通过 $15\rm\ pts$ 的小数据和性质 A 的 $10\rm\ pts$。

### Phase B. 线段树套矩乘

> 考虑 **上升到区间询问**。首先要发现 $\min$ 对 $\max$ 满足分配律：
> $$
> \max\Big\{\min\{x,y\},z\Big\}=\min\Big\{\max\{x,z\},\max\{y,z\}\Big\}\\
> $$
> 好吧，二元运算符前置，波兰表达式确实看着很不自然，但我很确定我没有写错（？）。也许我应该这么写：
> $$
> (x\min y)\max z=(x\max z)\min(y\max z)\\
> $$
> 于是考虑矩阵乘法。我们定义答案（行）向量恰有 $2^k$ 维，对应每一个 $S$，初始化全部为 $+\infty$（单位矩阵）。
>
> 为了构造转移矩阵，我们反写转移方程：
> $$
> f(i,S)=\min_{S\cap T=\varnothing}\begin{Bmatrix}\begin{array}{l}\max\Bigg\{f(i-1,S\cup T),h_{i}-\displaystyle\sum_{j\in T}b_j\Bigg\}&(i\notin S)\\\max\Bigg\{f(i-1,S/\{i\}\cup T),h_{i}+a_{i}-\displaystyle\sum_{j\in T}b_j\Bigg\}&(i\in S)\end{array}\end{Bmatrix}
> $$
> 我们直接枚举所有集合 $S,T$，判断是否满足 $S\cap T\neq\varnothing$，然后再要求 $i-k\notin S$，若满足，则：
> $$
> M_{S/\{i\}\cup T,S}=\begin{cases}
> h_i-\displaystyle\sum_{j\in T}b_j&(i\notin S)\\
> h_i+a_i-\displaystyle\sum_{j\in T}b_j&(i\in S)
> \end{cases}
> $$
> 其它不满足情况的下标，直接 $M_{i,j}=+\infty$，最后线段树处理。
>
> > 或者改成 `int/bitset` 的形式，左边为小端，位权小，右边为大端，位权大，枚举所有 $s,t\in[0,2^k)$：
> >
> > $$
> > M_{(2s+t)\&(2^k-1),s}=\begin{cases}
> > +\infty&\big((2s)\&(t)\neq 0\big)\\
> > h_i-\displaystyle\sum_{2^j\in t} b_{i-k+j}&(2^{k-1}\notin s)\\
> > h_i+a_i-\displaystyle\sum_{2^j\in t}b_{i-k+j}&(2^{k-1}\in S)
> > \end{cases}
> > $$
> > 左侧越界时则 $a_j=+\infty,b_j=-\infty$，参考下面一模一样的代码：
> >
> > ```c++
> > memset(mt, 0x3f, sizeof mt); // int mt[32][32];
> > for (int s = 0; s <= S; s ++) for (int t = 0; t <= S; t ++) {
> >     if ((s << 1) & t) { continue; } int v = h[nl]; // 计算这个位置的值，丢到队列里面根据值排序
> >     if (s & (1 << (k - 1))) v += a[nl];
> >     for (int tt = t; tt; tt &= tt - 1) {
> >         int j = log2(lowbit(tt)); int pos = nl - k + j;
> >         if (pos <= 0) { v = 0x3f3f3f3f; break; } v -= b[pos];
> >     } mt[s][t] = v;
> > }
> > ```
>
> 发现 `pushup` 要矩阵乘法，所以预处理其实是 $O(n8^k)$ 的。
>
> 询问直接用向量乘矩阵 $O(4^k)$，不要 `merge` 变成矩阵乘矩阵 $O(8^k)$ 了。
>
> 总时间复杂度可以做到 $O(n8^k+q4^k\lg n)$，期望 $50\sim 70\rm\ pts$，卡常也是分数的一部分。

### Phase C. 询问离线 & `bitset` 优化

> 部分分 $x_i$ 全部相同启发我们使用 `bitset` 优化。对于矩阵元素，若其 $>x_i$ 则直接改写成 $1$ 即可，$\le x_i$ 的则改写为 $0$，意义显然正确，这样矩阵乘法就可以多上一个 `bitset` 了，取 $\min$ 等价于 `bitset.all()`，取 $\max$ 等价于求或。
>
> 倘若我们对 $x_i$ 扫描一下，从小到大依次处理询问，每一次把若干（叶子节点上的）矩阵的若干元素从 $1$ 改成 $0$，并由此对整棵线段树进行更新，不断 `pushup`。
>
> 我们将这些点取出来，根据它们从 $1$ 变 $0$ 的时刻进行排序，然后继续扫描，适时加入，分析一波时间复杂度。
>
> 初始扫描权值极小，矩阵里面全都是 $1$（$+\infty$），每次从 $1$ 改 $0$，向上继续 `pushup` 也只能从 $1$ 变 $0$。
>
> 欸，这矩阵大小 $O(4^k)$ 的，线段树节点又只有 $O(n)$ 个，所以可以翻转的总比特数其实只有 $O(n4^k)$。
>
> 我们考虑让每一次翻转至多贡献 $O\Big(\dfrac{2^k}w\Big)$ 的时间复杂度，然后发现这很唐... 假如我们翻转了左儿子的 $(i,j)$，那么右儿子能与之配对的下标肯定都是 $(j,0\sim 2^k-1)$，这里用 `bitset` 求一个 $\rm NOT$（`~`）可以了；
>
> 然后它贡献出来的下标也对应父亲的 $(i,0\sim 2^k-1)$，为了保证时间复杂度，我们不能让本就为 $0$ 的位置重新贡献时间复杂度，所以我们再把刚才就求到的 `bitset` 再 $\rm AND$（`&`）上父亲，最后一路数 `lowbit` 抠出来就好了。
>
> 右儿子也类似，btw，这个矩阵不仅要记录每一行的 `bitset`，还要记录每一列的 `bitset`。时间复杂度 $O\Big(\dfrac{n 8^k+q4^k\lg n}{w}\Big)$，不卡常，时限宽松（至少笔者没有卡常，但跑得也 [不算太优](https://www.luogu.com.cn/record/230976824) /xk），可以通过所有数据。

### Phase Z. 实现参考

受限于编译器确定的静态模板，`bitset` （也许）需要手动的更灵活更亲切的实现，反正我是手写了。

你会骂我说我的代码写的很不工程，无所谓，OI $\neq$ 开发。展示代码参考实现细节，略压行勿喷（（（：

```c++
#include <algorithm>
#include <iostream>
#include <cassert>
#include <vector>
using namespace std;

//#define NDEBUG
#define ls(x) ((x) << 1)
#define rs(x) (ls(x) | 1)
#define ave(l, r) (((l) + (r)) >> 1)
#define fa(x) ((x) >> 1)

const int MAXN = 2e4 + 5;
const int MAXQ = 1e5 + 5;
const int MAXK = 5, MAXS = 32;

int n, q, k, T, S; unsigned U;

struct bitset { // 一般般的实现，里面相当一部分方法其实根本没有用（
	
	unsigned int_v; // 能用 ui 就别用 ll, 2 ** 5 == 32 正好够用
	
	explicit bitset(unsigned v = 0) : int_v(v & U) {}
	explicit bitset(bool flg) : int_v(flg * U) {}
	
	inline bool operator [] (int x) const { return int_v & (1u << x); }
	inline bitset operator & (bitset k) const { return bitset(int_v & k.int_v); }
	inline bitset operator &= (bitset k) { return bitset(int_v &= k.int_v); }
	inline bitset operator | (bitset k) const { return bitset(int_v | k.int_v); }
	inline bitset operator |= (bitset k) { return bitset(int_v |= k.int_v); }
	inline bitset operator ^ (bitset k) const { return bitset(int_v ^ k.int_v); }
	inline bitset operator ^= (bitset k) { return bitset(int_v ^= k.int_v); }
	inline bitset operator << (int x) const { return bitset((int_v << x) & U); }
	inline bitset operator <<= (int x) { return bitset(int_v = ((int_v << x) & U)); }
	inline bitset operator >> (int x) const { return bitset(int_v >> x); }
	inline bitset operator >>= (int x) { return bitset(int_v >>= x); }
	
	inline bitset operator ~ () const { return bitset(~int_v); }
	inline bitset operator ++ () { return bitset(++ int_v); }
	inline bitset operator ++ (int) { return bitset(int_v ++); }
	
	inline void reset() { int_v = 0; }
	inline void set() { int_v = U; }
	inline void reset(int k) { int_v &= U ^ (1u << k); }
	inline void set(int k) { int_v |= (1u << k); }
	inline void flip() { int_v ^= U; }
	inline void flip(int k) { int_v ^= (1u << k); }
	inline void write(bool v) { int_v = v * U; }
	inline void write(int k, bool v) { if (v) set(k); else reset(k); }
	
	inline bool any() const { return int_v; }
	inline operator bool () const { return int_v; }
	inline operator unsigned () const { return int_v; }
	inline bool none() const { return int_v == 0; }
	inline bool notall() const { return int_v < U; }
	inline bool all() const { return int_v == U; }
	
	inline int back() const { assert(any()); return int_v & -int_v; } // lowbit
	inline void pop_back() { assert(any()); int_v &= int_v - 1; } // 去掉一个 lowbit
	
//	inline void print() const { for (int i = 0; i <= S; i ++) cout << (*this)[i]; }
	
};

int h[MAXN], a[MAXN], b[MAXN], lg[65537]; bool ans[MAXQ];
struct QUERYS { int l, r, x, i; } qry[MAXQ];
struct FLIPS { int nd, x, y, v; }; vector<FLIPS> wait;

inline int lg2(unsigned x) { return x <= 65536 ? lg[x] : 16 + lg[x >> 16]; } // 手写 lg2，实测你直接 __builtin_log2 或者 __lg 也没啥差距

struct matrix {
	
	bitset r[MAXS], c[MAXS];
	
	inline void set() { for (int i = 0; i <= S; i ++) r[i].set(), c[i].set(); }
	inline void set(int x, int y) { r[x].set(y); c[y].set(x); }
	inline void reset() { for (int i = 0; i <= S; i ++) r[i].reset(), c[i].reset(); }
	inline void reset(int x, int y) { r[x].reset(y); c[y].reset(x); }
	inline void flip() { for (int i = 0; i <= S; i ++) r[i].flip(), c[i].flip(); }
	inline void flip(int x, int y) { r[x].flip(y); c[y].flip(x); }
	inline void write(bool v) { if (v) set(); else reset(); }
	inline void write(int x, int y, int v) { r[x].write(y, v); c[y].write(x, v); }
	
//	inline void print() const { for (int i = 0; i <= S; i ++) r[i].print(), cout << endl; }
	
} sgt[MAXN << 2];

//void printSGT(int nl = 1, int nr = n, int x = 1) {
//	cout << "[" << nl << ", " << nr << "]:\n"; sgt[x].print();
//	if (nl == nr) { return; } int mid = ave(nl, nr);
//	printSGT(nl, mid, ls(x)); printSGT(mid + 1, nr, rs(x));
//}

void buildSGT(int nl = 1, int nr = n, int x = 1) {
	sgt[x].set(); if (nl == nr) {
		for (int s = 0; s <= S; s ++)
			for (int t = 0; t <= S; t ++) {
				if ((s << 1) & t) { continue; } int v = h[nl]; // 计算这个位置的值，丢到队列里面根据值排序
				if (s & (1 << (k - 1))) v += a[nl];
				for (int tt = t; tt; tt &= tt - 1) {
					int j = lg[tt & -tt]; int pos = nl - k + j;
					if (pos <= 0) { v = 0x3f3f3f3f; break; } v -= b[pos];
				} if (v >= 0x3f3f3f3f) continue;
				wait.push_back({x, ((s << 1) | t) & S, s, v});
			} return;
	} int mid = ave(nl, nr);
	buildSGT(nl, mid, ls(x));
	buildSGT(mid + 1, nr, rs(x));
}

bitset gloRESULT, __tmp;

void querySGT(int l, int r, int nl = 1, int nr = n, int x = 1) {
	if (nr < l || r < nl) return;
	if (l <= nl && nr <= r) {
		for (int i = 0; i <= S; i ++)
			__tmp.write(i, (gloRESULT | sgt[x].c[i]).all()); // 用向量乘，不要用矩阵直接 merge 上来
		gloRESULT = __tmp; return;
	} int mid = ave(nl, nr);
	querySGT(l, r, nl, mid, ls(x));
	querySGT(l, r, mid + 1, nr, rs(x));
}

void flipSGT(int r, int c, int x) { // 这里实现需要注意，稍微写拉了就 gg 了
	sgt[x].flip(r, c); if (x == 1) return;
	if (~x & 1) { bitset res = sgt[fa(x)].r[r] & ~sgt[x + 1].r[c]; // 只找有意义的位置，用 lowbit 一位一位抠出来
		for (; res.any(); res.pop_back()) flipSGT(r, lg2(res.back()), fa(x));
	} else { bitset res = sgt[fa(x)].c[c] & ~sgt[x - 1].c[r];
		for (; res.any(); res.pop_back()) flipSGT(lg2(res.back()), c, fa(x));
	}
//	sgt[x].flip(r, c);
//	while (x = fa(x)) {
//		for (int i = 0; i <= S; i ++)
//			for (int j = 0; j <= S; j ++)
//				sgt[x].write(i, j, (sgt[ls(x)].r[i] | sgt[rs(x)].c[j]).all());
//	}
}

int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	for (int i = 2; i <= 65536; i ++) lg[i] = 1 + lg[i >> 1];
	for (cin >> T >> T; T --; ) {
		cin >> n >> q >> k; S = (1 << k) - 1;
		U = (unsigned)((1ll << (1 << k)) - 1);
		for (int i = 1; i <= n; i ++) cin >> h[i];
		for (int i = 1; i <= n; i ++) cin >> a[i];
		for (int i = 1; i <= n; i ++) cin >> b[i];
		wait.clear(); buildSGT(); __tmp.reset();
		for (int i = 1; i <= q; i ++) {
			int l, r, x; cin >> l >> r >> x; qry[i] = {l, r, x, i};
		} sort(qry + 1, qry + 1 + q, [] (QUERYS a, QUERYS b) { return a.x < b.x; }); // 听说有人被卡常，实在不行就把 sort 换计排吧
		sort(wait.begin(), wait.end(), [] (FLIPS a, FLIPS b) { return a.v < b.v; });
		auto ptr = wait.begin(); for (int i = 1; i <= q; i ++) {
			QUERYS qq = qry[i]; while (ptr != wait.end() && ptr -> v <= qq.x) {
				flipSGT(ptr -> x, ptr -> y, ptr -> nd); ptr ++;
			} gloRESULT.set(); gloRESULT.reset(0);
			querySGT(qq.l, qq.r); ans[qq.i] = gloRESULT[0];
		} for (int i = 1; i <= q; i ++) cout << (ans[i] ? "No" : "Yes") << '\n';
	} return 0;
}
```

由于 $\ne+\infty$ 的点值实际上和子集枚举相关，所以 `wait.size()` 是 $O(n3^k)$ 的，实际复杂度上界也许会更紧。

[这里](https://www.luogu.com.cn/record/231000345) 还有一份 deekpsee 帮我卡常的代码（主要就是把 `struct bitset` 直接换成 `unsigned int` 和把 `sort(wait)` 换成了手写的计数排序），确实快了不少。

### 闲言

非常感谢 MiniLong 学长愿意分享这么一道好题，虽然我和 TA 不熟（这就是你不 at 他的原因？），而且这题我订正了将近三周（（（（谔谔谔谔谔 我对不住学长更对不住林总啊啊啊

非常感谢 murder_drones 学长愿意和我一起探讨这道题目，TA 以光速秒掉了这题的 Phase A & B 并和我深入探讨 Phase C 的实现。没有 TA 我可能这辈子也写不出来 P12151，因为我看不懂别人的题解（（（

哎呦我本来有一大堆话想要说的，突然哽喉咙不好意思说了，哈哈人怎么能这样好笑（我想要说的前人们都 [CUT]

这题从 7.25 见面到 8.14 晚终于战胜，真的是好题，你们都过来给我做（其实是因为中途摆烂、写一半不会了不写了、终于写完结果挂了不会调于是咕咕，遂至今

哎呦卧槽我好颓废啊，哎呦卧槽 AI 太好用了你们知道吗
