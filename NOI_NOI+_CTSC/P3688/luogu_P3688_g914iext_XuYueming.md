## 前言

题目链接：[洛谷](https://www.luogu.com.cn/problem/P3688)；[UOJ](https://uoj.ac/problem/291)；[LOJ](https://loj.ac/p/2251)。

UOJ 上有很强的数据。

[**更好的阅读体验**](https://www.cnblogs.com/XuYueming/p/18697443)。

## 题意简述

yzh 做 OI 题维护序列 $\{a_n\}$。

她实现了一个后缀和查询函数 $\displaystyle f(x) = \begin{cases}
0  & \text{ if } x=0 \\
\sum\limits_{i=x}^n a_i  & \text{ otherwise }
\end{cases}$，和一个区间查询函数 $g(l, r) = f(r) - f(l - 1)$，显然，她并没有意识到这里有些小问题。以上运算都是在 $\mathbb{F}_2$ 意义下进行的。

初始 $a_i = 0$。这道问题有 $m$ 次操作，每种操作类型为单点加一、区间查询。单点加参数是一个区间 $[l_i, r_i]$，表示随机选取 $p\in[l_i, r_i]$，让 $a_p\gets a_p+1$；区间查询是正常的区间查询和在 $\mathbb{F}_2$ 意义下的结果。

现在，你需要对每一个查询，求出她错误的实现依然能够得到正确答案的概率，对 $998244353$ 取模。

$n,m\leq10^5$。

## 题目分析

### 初步分析

肯定要分析 $g(l, r)$ 什么时候正确。不妨对 $l = 1$ 与否进行讨论。

1. $l = 1$。
    此时 $f(l - 1) = f(0) = 0$。
    $$
    \begin{aligned}
        g(l, r) &= \sum\limits_{i=l}^r a_i  \\
        \Leftrightarrow\quad \sum\limits_{i=r}^n a_i &= \sum\limits_{i=l}^r a_i  \\
        \Leftrightarrow\quad \sum\limits_{i=r+1}^n a_i &= \sum\limits_{i=l}^{r-1} a_i  \\
        \Leftrightarrow\quad \sum\limits_{i=1}^n a_i - \sum\limits_{i=1}^r a_i &= \sum\limits_{i=l}^{r-1} a_i  \\
        \Leftrightarrow\quad \sum\limits_{i=1}^n a_i - \sum\limits_{i=1}^{r-1} a_i - a_r &= \sum\limits_{i=l}^{r-1} a_i  \\
        \Leftrightarrow\quad \sum\limits_{i=1}^n a_i - a_r &= 2\sum\limits_{i=l}^{r-1} a_i  \\
    \end{aligned}
    $$
    注意到在模 $2$ 意义下，右侧为 $0$。
    $$
    \begin{aligned}
        \Leftrightarrow\quad \sum\limits_{i=1}^n a_i=a_r
    \end{aligned}
    $$
    左侧就是到目前位置我们进行了多少次操作，这个随便维护。我们就把问题具象化成求某一个位置为 $0/1$ 的概率。
2. $l > 1$。
    $$
    \begin{aligned}
        g(l, r) &= \sum\limits_{i=l}^r a_i  \\
        \Leftrightarrow\quad \sum\limits_{i=r}^n a_i-\sum\limits_{i=l-1}^n a_i &= \sum\limits_{i=l}^r a_i  \\
        \Leftrightarrow\quad \sum\limits_{i=l}^r a_i + \sum\limits_{i=l-1}^{r-1}a_i &= 0  \\
        \Leftrightarrow\quad a_{l-1}+a_{r} + 2\sum\limits_{i=l}^{r-1}a_i &= 0  \\
        \Leftrightarrow\quad a_{l-1}+a_{r} &= 0  \\
        \Leftrightarrow\quad a_{l-1} &= a_{r}  \\
    \end{aligned}
    $$
    问题简化成求两个位置值相等的概率。

### 暴力模拟

我们考虑一个 $\mathcal{O}(nm)$ 的算法。

对于第一个问题（求 $a_i=x$ 的概率），我们考虑维护 $f[0/1]$ 表示 $a_i=0/1$ 的概率，初始 $f[0] = 1, f[1] = 0$。

$\mathcal{O}(m)$ 地枚举一个包含 $i$ 的修改 $[l, r]\ni i$，那么它恰好修改到 $a_i$ 的概率为 $p=\dfrac{1}{r-l+1}$。也就是说，$a_i$ 有 $p$ 的概率变化，$1-p$ 的概率不变化。那么 $f'[o] \gets p\cdot f[\neg o] + (1-p)f[o]$。于是解决了该问题。

**不怎么有用的发现**：事实上，我们只维护 $f[0] / f[1]$ 即可，因为 $f[0]+f[1] \equiv 1$。

对于第二个问题，我们想当然地求出 $f_{l-1}[0/1], f_r[0/1]$，答案为 $f_{l-1}[0]f_r[0] + f_{l-1}[1]f_r[1]$。但是，这是错误的。

我们发现，有些操作对 $a_{l-1}, a_r$ 的影响不是独立的。对于一个修改 $[ql, qr]\supseteq[l-1,r]$，那么倘若随机到了 $a_{l-1}$，那么此时 $a_r$ 必不可能被修改。这看上去似乎很棘手，事实上，我们仅需将状态扩充至 $f[0/1][0/1]$ 表示 $a_{l-1}, a_r$ 的值即可。这样，对于完全包含 $[l-1, r]$ 的转移为 $f'[x][y]\gets p\cdot f[\neg x][y]+p\cdot f[x][\neg y] + (1-2p)f[x][y]$。剩下仅包含一个端点的转移类似第一个问题。初值 $f[0][0]=1$，其他为 $0$。

```cpp
namespace $pts50 {

pair<int, int> Q[N];

void modify(int l, int r) {
	Q[++X] = { l, r };
}

mint query(int l, int r) {
	if (l > 1) {
		--l;
		mint a[2][2] = {
			{ 1, 0 },
			{ 0, 0 }
		};
		for (int i = 1; i <= X; ++i) {
			mint t[2][2] = {{ a[0][0], a[0][1] }, { a[1][0], a[1][1] }};
			mint p = inv[Q[i].second - Q[i].first + 1];
			if (Q[i].first <= l && r <= Q[i].second) {
				for (int x : { 0, 1 })
					for (int y : { 0, 1 })
						a[x][y] = t[!x][y] * p + t[x][!y] * p + t[x][y] * (1 - p * 2);
			} else if (Q[i].first <= l && l <= Q[i].second) {
				for (int o : { 0, 1 }) {
					a[0][o] = t[0][o] * (1 - p) + t[1][o] * p;
					a[1][o] = t[1][o] * (1 - p) + t[0][o] * p;
				}
			} else if (Q[i].first <= r && r <= Q[i].second) {
				for (int o : { 0, 1 }) {
					a[o][0] = t[o][0] * (1 - p) + t[o][1] * p;
					a[o][1] = t[o][1] * (1 - p) + t[o][0] * p;
				}
			}
		}
		return a[0][0] + a[1][1];
	} else {
		mint a[] = { 1, 0 };
		for (int i = 1; i <= X; ++i)
			if (Q[i].first <= r && r <= Q[i].second) {
				mint p = inv[Q[i].second - Q[i].first + 1];
				mint t[] = { a[0], a[1] };
				a[0] = t[0] * (1 - p) + t[1] * p;
				a[1] = t[1] * (1 - p) + t[0] * p;
			}
		return a[X & 1];
	}
}

void solve() {
	for (int op, l, r, i = 1; i <= m; ++i) {
		scanf("%d%d%d", &op, &l, &r);
		if (op == 1) {
			modify(l, r);
		} else {
			printf("%d\n", query(l, r).raw());
		}
	}
}

}
```

### 抽丝剥茧，转化为熟悉的模型

问题都分析到这了，矩阵呼之欲出了。~~各种数据结构在你脑海里的形象愈发清晰。~~

#### 问题一

先来看看好下手的问题一。我们把 $f[0/1]$ 看做一个 $1\times 2$ 的矩阵，那么对于一个修改，就可以构造出转移矩阵：

$$
\begin{bmatrix}
\small{f[0]} & \small{f[1]}
\end{bmatrix}
\times
\begin{bmatrix}
1-p & p \\
p & 1-p
\end{bmatrix}
=
\begin{bmatrix}
\small{f'[0]} & \small{f'[1]}
\end{bmatrix}
$$

然后，我们请出一个能够区间乘矩阵，单点查询的数据结构。线段树是也。

于是，我们在线地解决了问题一，修改 / 询问 $\mathcal{O}(w^3\log n)$，其中 $w=2$。

#### 问题二

类似的，我们把 $f[0/1][0/1]$ 拍扁成一个 $1\times 4$ 的矩阵，并构造出转移矩阵。

1. 完全包含

  $$
  \begin{bmatrix}
  \scriptsize{f[0][0]} & \scriptsize{f[0][1]} & \scriptsize{f[1][0]} & \scriptsize{f[1][1]}
  \end{bmatrix}
  \times
  \begin{bmatrix}
  1-2p&p&p&  \\
  p&1-2p& &p  \\
  p& &1-2p&p  \\
  &p&p&1-2p
  \end{bmatrix}
  =
  \begin{bmatrix}
  \scriptsize{f'[0][0]} & \scriptsize{f'[0][1]} & \scriptsize{f'[1][0]} & \scriptsize{f'[1][1]}
  \end{bmatrix}
  $$

2. 仅包含左端点

$$
  \begin{bmatrix}
  \scriptsize{f[0][0]} & \scriptsize{f[0][1]} & \scriptsize{f[1][0]} & \scriptsize{f[1][1]}
  \end{bmatrix}
  \times
  \begin{bmatrix}
  1-p&&p&  \\
  &1-p&&  \\
  p&&1-p&p  \\
  &p&&1-p
  \end{bmatrix}
  =
  \begin{bmatrix}
  \scriptsize{f'[0][0]} & \scriptsize{f'[0][1]} & \scriptsize{f'[1][0]} & \scriptsize{f'[1][1]}
  \end{bmatrix}
$$

3. 仅包含右端点

$$
  \begin{bmatrix}
  \scriptsize{f[0][0]} & \scriptsize{f[0][1]} & \scriptsize{f[1][0]} & \scriptsize{f[1][1]}
  \end{bmatrix}
  \times
  \begin{bmatrix}
  1-p&p&&  \\
  p&1-p&&  \\
  &&1-p&p  \\
  &&p&1-p
  \end{bmatrix}
  =
  \begin{bmatrix}
  \scriptsize{f'[0][0]} & \scriptsize{f'[0][1]} & \scriptsize{f'[1][0]} & \scriptsize{f'[1][1]}
  \end{bmatrix}
$$

但是，这时候，我们发现有了区间包含关系的限制，十分地不好搞。

发现如果拍到一个二维笛卡尔坐标系上，这是二维数点状物。俗话说得好，二维数点，静态扫描线而动态 CDQ 也。这里我们使用 CDQ 分治就能解决问题。

三维偏序，一维时间，时间轴分治解决；再一维双指针维护解决；最后一维，数据结构解决。

我们先递归解决 $L=[l, mid], R=(mid, r]$，然后考虑 $L$ 中的修改对 $R$ 中的询问产生的影响。

（这里我们先递归了 $R$，而不是递归 $L$，然后解决跨过分治中心，再递归 $R$，是因为修改的顺序并不影响答案，所以是对的。事实上，严格按照修改的顺序分治也可以。）

考虑完全包含、包含左端点两种情况，包含右端点类似。

我们先分别把 $L, R$ 里所有操作按照左端点升序排序。

考虑以此枚举 $i\in R$，同时双指针维护所有左端点小于等于 $i$ 的左端点的 $j$。

![](https://cdn.luogu.com.cn/upload/image_hosting/qi75ysna.png)

上图中，中间灰色的线表示分治中心，右侧黑色的竖线表示我们枚举的 $i$。我们可以把左侧的 $j$ 分为三类。

- 红色：这一类右端点已经小于 $i$ 的左端点，没有用处，忽略。
- 蓝色：这一类右端点大于等于 $i$ 的右端点，是完全包含类型。
- 绿色：这一类右端点小于 $i$ 的右端点，仅包含 $i$ 的左端点。

所以我们~~情不自禁~~使用两个数据结构，分别维护两种转移矩阵。查询的时候，按照需要查询即可。这个数据结构需要支持单点修改，区间查询矩阵乘。动态开点线段树即可。

于是，我们离线地解决了问题二。时间复杂度不难分析出为 $\mathcal{O}\Big(w^3 m\log m(\log m+\log n)\Big)$，其中 $w = 4$。

### 收尾工作（~~卡常~~）

整体空间复杂度很不错，差不多是线性的 $\mathcal{O}(w^2 (n + m))$。

整体时间复杂度在两只 $\log$ 的基础上有矩阵乘法 $w^3$ 的加持，十分难受。

我们发现，由于我们提到修改的顺序不影响答案，那么我们把处理右端点提出来，做两次 CDQ 分治，这样，每次分治内部不需要排序，而是使用原地归并。将 $(\log m+\log n)$ 因子优化为了 $\log n$ 因子。

我们再次发现，在处理完全包含类型时，我们的区间查询是后缀查询，那么用一棵树状数组代替一棵线段树，时间复杂度没有变化，但是常数更小了。由于我不会动态开点树状数组这种科技，所以采用了时间戳清空。

我们又又发现，线段树可以搞一搞。我们多维护一个 `bool` 类型的标记，表示这个节点的矩阵是不是单位矩阵，在询问时，如果遇到一个单位矩阵，就不进行矩阵乘法。在新建节点时，我们采用直接赋值，而不是先弄成单位矩阵，再做一次矩阵乘法。

我们努努力，把矩阵乘法手动做循环展开。

我们上传统手艺，加上超级快读快写。

我们发现，我们终于过了这题……

## 代码

见[我的博客](https://www.cnblogs.com/XuYueming/p/18697443)。
