~~感谢 Side 推题，这里属于是重投一遍蹭社贡来了（~~

---

我们来考虑一个东西：

$$\sum_{v=l}^rdist(u,v)=\sum_{v=l}^udist(u,v)-\sum_{v=r+1}^udist(u,v)$$

记：

$$\text{sum}(u,l)=\sum_{v=l}^udist(u,v)
\\\Rightarrow\sum_{v=l}^rdist(u,v)=\text{sum}(u,l)-\text{sum}(u,r+1)$$

我们的目标就是快速求解 $\text{sum}$。

---

进入下一步之前，我们需要发掘一些最短路更深的性质。

思考一下，两点之间的最短路，究竟能长什么样子，又究竟应该怎么走呢？（终点在起点左边）

首先，我们可以发掘出一个重要的性质：

- 不可能连续往右走两步（或者更多步）；不可能从 $i$ 开始走了两步之后走不到 $i$ 的左边。

	证明是简单的——假如走到了 $i$ 后往右走了，然后又走了若干步才到 $j$，然后才从 $j$ 跨过了 $i$ 到了左边...
    
    既然 $j$ 能到 $i$ 左边，那为什么 $i$ 不直接到 $j$ 呢？
    
    所以，任何走两步、三步甚至更多步的走法，都可以规约成只往右走一次。
    
接下来，可以得到另一个性质：

- $\textbf{Lemma 1.}$（路径方向的单调性）路径里至多在开头往右走一步；只要开始往左，势必就是一个劲往左，不可能中途往右。

	假设掉头后，往右走到的点是 $w$，那么我们势必能够找到路径中另外两个直接相连的点 $j\larr i$，且 $j<w<i$，这样的话 $w$ 就是 $i$ 可一步达的，明显更优。
    
但是这些还不够，我们需要一个最重要的性质：

- $\textbf{Lemma 2.}$（贪心的正确性）除了最后一步以外，每一步都贪心地往 $l_i$ 最小的 $i$ 走，这样势必最优。

	$l_i$ 越小，意味着走过去之后的可选项越多，就可以更快地扩张可达点的区间；相反，如果路径中有一个点不是这样走的，那么它的 $l_i$ 不够大，被最优解给包含了，那么势必劣。
    
通过这个思路，我们还可以知道一个事：

- $\textbf{Lemma 3.}$（距离的单调性）对于任意的 $w<v<u$，势必有 $dist(v,u)\le dist(w,u)$。

	根据我们贪心的思想，每一次的移动、每一次的扩张，产生的可达区间都是一段连续的，$[1,u]$ 的后缀，所以势必正确。
    
---

接下来，我们该考虑着手解决下一个问题：求 $u$ 在 $k$ 步之内可达的点集（考虑 $\text{sum}$ 的求解，故不考虑 $>u$ 的点）。

根据 $\textbf{Lemma 3.}$，我们会知道，这个集合势必是连续的，是 $[1,u]$ 的一段后缀，并且长度随 $k$ 单调递增。

那么，我们设 $f(u,k)$ 表示从 $u$ 开始，根据 $\textbf{Lemma 2.}$ 的理论，走 $k$ 步到达的点（$l_i$ 最小的 $i$）是什么。

为了方便我们的递推，我们钦定，$f$ 的路径链，不可以往右走，包括开头。

这个东西非常简单，明显会有：

$$f(u,a+b)=f\big(f(u,a),b\big)$$

因为，相同位置的下一步一定相同，没有后效性，这是根据 $\textbf{Lemma 2.}$ 和 $\textbf{Lemma 3.}$ 得到的。

所以，这个东西可以轻松地使用倍增做，只要再提前套一个 ST 表，把 $f(\cdot,2^0)$ 做一下就可以了，可以参考笔者最下面的实现。

---

由于 $f$ 的定义是只能往左走，所以根据 $\textbf{Lemma 1.}$，我们还需要分讨来解决开头往左还是往右的问题。

实际上并不难，我们可以通过 $\textbf{Lemma 2.}$ 对贪心的阐述，来得知第一步的方向：

如果 $u$ 的右边存在 $v$ 使得 $l_v\le u$，那么它可以参与竞争；而其中 $l_v$ 最小的 $v$ 的 $l_v$ 如果可以超过 $w\in[l_u,u]$ 中最小的 $l_w$，那我们的第一步就走 $v$，否则往左走。

说白了还是比谁的 $l$ 更小，这里也是套用上面的 ST 表就可以。

---

可能还不够，我们还需要倍增一些其它的东西：

$g(u,a+b)=g\big(f(u,a),b\big)$，表示从 $u$ 开始 $k$ 步及之内，可以到达的编号最小的点，初始状态是 $g(u,2^0)=l_u$，就这样。

$h(u,k)=\displaystyle\sum_{i=g(u,k)}^udist(u,i)$，或者说，$h(u,k)=\text{sum}\big(u,g(u,k)\big)$。

准备好了吗孩子们？接下来就是 $h$ 的递推公式辣（$v=f(u,k)$）：

$$h(u,a+b)=h(u,a)+h(v,b)+a\cdot\big(v-g(v,b)\big)-(a+1)\cdot\big(v-g(u,a)\big)$$

~~仔细看应该能看懂（陶艺~~

剩下的就是一些很恶心的分讨和倍增板子了，于是做完了。

---

最后放一个笔者调了两天的实现，感觉用了结构体看着可爱很多：

```c++
int st[MAXN][MAXP];

inline int __minl(int u, int v) { return l[u] < l[v] ? u : v; }

inline int minl(int l, int r) {
	int p = __builtin_log2(r - l + 1), len = 1 << p;
	return __minl(st[r][p], st[l + len - 1][p]);
}

struct QwQ { int f, g, h, from, step; } qwq[MAXN][MAXP];

QwQ merge(QwQ b, QwQ a) {
	QwQ res(b);
	res.from = a.from, res.step += a.step;
	res.h = a.h + b.h + a.step * (b.from - b.g)
		- (a.step + 1) * (b.from - a.g);
	return res;
}

void initializaiton() {
	for (int i = 1; i <= n; i ++) {
		st[i][0] = i;
		for (int p = 1, l = 1; i - l - l >= 0; p ++, l <<= 1)
			st[i][p] = __minl(st[i][p - 1], st[i - l][p - 1]);
	}
	for (int p = 0; p < MAXP; p ++) qwq[1][p] = {-1, 1, 0, 1, 0};
	for (int u = 2; u <= n; u ++) {
		qwq[u][0] = {minl(l[u], u), l[u], u - l[u], u, 1};
		for (int p = 1; ; p ++) {
			qwq[u][p] = merge(qwq[qwq[u][p - 1].f][p - 1], qwq[u][p - 1]);
			if (qwq[u][p].f == -1) {
				for (int q = p + 1; q < MAXP; q ++) qwq[u][q] = qwq[u][p];
				break;
			}
		}
	}
}

inline int sum(int ll, int u) {
	int __goleft = qwq[u][0].f, __goright = minl(u, n);
	if (l[__goleft] <= l[__goright]) {
		QwQ res = {u, u, 0, u, 0};
		for (int p = MAXP - 1; p >= 0; p --) {
			if (res.f == -1 || qwq[res.f][p].g < ll) continue;
			res = merge(qwq[res.f][p], res);
		}
		return res.h + (res.g - ll) * (res.step + 1);
	}
	if (ll >= l[u]) return u - ll;
	QwQ res = {__goright, __goright, 0, __goright, 0};
	for (int p = MAXP - 1; p >= 0; p --) {
		if (res.f == -1 || qwq[res.f][p].g < ll) continue;
		res = merge(qwq[res.f][p], res);
	}
	res.h += (res.g - ll) * (res.step + 1);
	res.h += u - ll;
	return res.h - (__goright - l[u]);
}
```

最后感谢 [@Dovish](https://www.luogu.com.cn/article/2baaj4vb)，其实这篇题解大部分都是贺 TA 的理论（
