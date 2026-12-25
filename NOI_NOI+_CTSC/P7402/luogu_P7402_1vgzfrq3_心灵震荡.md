一个看起来和其他题解状态与转移都不同的 DDP 做法。

## Solution 1

先考虑一个朴素的 $O(n^2q)$ 做法。

对于区间加，我们就暴力在原数组上加一下。

对于查询，考虑 DP.

容易发现一个性质，每段的末尾一定是这一段中的最大/最小值，证明显然。

定义状态 $f_{i}$ 表示前 $i$ 个数中任意分段，$i$ 为最后一段末尾得到的权值的最大值。转移的时候枚举上一段的末尾 $j$，显然有转移 $f_{i} = \max\limits_{j<i} \{f_j + |a_{j+1}-a_i|\}$.

## Solution 2

考虑优化。常见的套路是通过分讨 $a_{j+1}$ 与 $a_i$ 的大小关系把绝对值去掉，有 $a_i - a_{j+1}$ 和 $a_{j+1} - a_i$ 两种情况。

- 若 $a_{j+1} < a_i$，则有 $f_i = \max\limits_{j<i, a_{j+1}<a_i} \{f_j + a_i - a_{j+1}\} = a_i + \max\limits_{j<i, a_{j+1}<a_i} \{f_j - a_{j+1}\}$；
- 若 $a_{j+1} > a_i$，则有 $f_i = \max\limits_{j<i, a_{j+1}>a_i} \{f_j - a_i + a_{j+1}\} = -a_i + \max\limits_{j<i, a_{j+1}>a_i} \{f_j + a_{j+1}\}$.

考虑在枚举转移的过程中动态维护 $f_j - a_{j + 1}$ 与 $f_j + a_{j + 1}$ 的前缀最大值，分别记为 $g_{j, 0}$ 和 $g_{j, 1}$.

有以下转移方程：

$$
\begin{aligned}
& f_i \gets f_{i - 1} + \max(g_{i - 1, 0} + a_i, g_{i - 1} - a_i).\\
& g_{i, 0} \gets \max(g_{i - 1, 0}, f_i - a_{i + 1}).\\
& g_{i, 1} \gets \max(g_{i - 1, 1}, f_i + a_{i + 1}).
\end{aligned}
$$

这样做是 $O(nq)$ 的。

## Solution 3

注意到转移式只有 $\max$ 和加法两种运算，并且转移的范围都很小，所以考虑矩乘优化。

> 普通的矩阵乘法无法处理 $\max$ 相关问题，考虑一个新定义的广义矩乘。
> 
> 定义 $A \otimes B = C$，则 $\displaystyle C_{i, j} = \min_{k = 1}^M (A_{i, k} + B_{k, j})$.
>
> 广义情况也**满足结合律**，故可以使用快速幂优化。
>
> 更进一步的扩展：对于两个符号 $\operatorname{op_1}, \operatorname{op_2}$，若 $\operatorname{op_2}$ 对 $\operatorname{op_1}$ 满足分配律，则都可以得到以 $\displaystyle C_{i, j} ={\operatorname{op_1}}_{k = 1}^M (A_{i, k} \operatorname{op_2} B_{k, j})$ 定义的扩展矩阵乘法。

$g$ 数组的转移是从同下标的 $f_i$ 而来，这样看起来不太好做，所以考虑将 $f_i$ 的转移式带入下面。

可以得到：

$$
\begin{aligned}
& g_{i, 0} \gets \max(g_{i - 1, 0}, \max(g_{i - 1, 0} + a_i - a_{i + 1}, g_{i - 1, 1} - a_i - a_{i + 1}).\\
& g_{i, 1} \gets \max(g_{i - 1, 1}, \max(g_{i - 1, 0} + a_i + a_{i + 1}, g_{i - 1, 1} - a_i + a_{i + 1}).
\end{aligned}
$$

整理得

$$
\begin{aligned}
& g_{i, 0} \gets \max(g_{i - 1, 0} + \max(0, a_i - a_{i + 1}), g_{i - 1, 1} - a_i - a_{i + 1}).\\
& g_{i, 1} \gets \max(g_{i - 1, 0} + a_i + a_{i + 1}, g_{i - 1, 1} + \max(0, -a_i + a_{i + 1})).
\end{aligned}
$$

这个东西就可以塞进矩阵乘法了。

对每个点维护一个广义矩阵 $F_i = \begin{bmatrix} f_i & g_{i, 0} & g_{i, 1} \end{bmatrix}$.

考虑根据转移式构造一个矩阵，

$$
G_i =
\begin{bmatrix}
-\infty & -\infty & -\infty \\
a_i & \max(0, a_i - a_{i + 1}) & a_i + a_{i + 1} \\
-a_i & -a_i - a_{i + 1} & \max(0, -a_i + a_{i + 1})
\end{bmatrix}
$$


有 $F_i = F_{i - 1} \otimes G_i$.

可以得到 $F_n = F_{n-1} \otimes G_n = \cdots = F_1 \otimes (G_2 \otimes G_3 \otimes \cdots \otimes G_n)$.

用线段树维护区间矩乘即可。

~~这时候就可以通过没有修改的情况~~，可以获得 $0$ 分。

其实本题最难的部分在于修改。

考虑单次区间加对矩阵造成的影响。

- 对 $i \in [l, r-1]$，形如相邻两项相减的部分不会发生变化（原因是这两项都会变化，差值不变），形如两项相加/相减的部分会变化 $\pm 2k$，只有一项的部分会变化 $\pm k$.
- 对 $i \in [1, l-1) \cap (r, n]$，不会造成任何影响。

后一部分不用管，前一部分可以直接维护一个区间加的 tag，每次遍历到一个区间就直接 pushdown 即可。

现在剩下的就只有 $l-1$ 和 $r$ 这两个位置。可以用树状数组维护所有 $a_i$，然后暴力更新 $F_{l-1}$ 与 $F_r$ 即可。

边界和细节比较多，可以参考代码仔细看一下。

## Code

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 2e5 + 5;
const int inf = 1e18;

int n, q, a[N], f[N], g[N][2], l, r, x;
int ct[N];

inline int lowbit(int x)
{
	return (x & (-x));
}

int qur(int x)
{
	if(x > n) return 0;
	int res = 0;
	while(x) res += ct[x], x -= lowbit(x);
	return res;
}

void add(int x, int k)
{
	while(x <= n)
	{
		ct[x] += k;
		x += lowbit(x);
	}
	return;
}

struct matrix
{
	int c[3][3];
	
	matrix operator * (const matrix &mt) const
	{
		matrix res;
		for(int i = 0; i < 3; i++)
		for(int j = 0; j < 3; j++)
			res.c[i][j] = -inf;
		for(int i = 0; i < 3; i++)
		for(int j = 0; j < 3; j++)
		for(int k = 0; k < 3; k++)
			res.c[i][j] = max(res.c[i][j], c[i][k] + mt.c[k][j]);
		return res;
	}
};

inline matrix getmtr(int x)
{
	// 注意这里不能写成 a[x] 和 a[x + 1]，要在树状数组上查询以得到当前的值
	int ax = qur(x), ax1 = qur(x + 1);
	matrix res;
	// 按照式子构建矩阵
	res.c[0][0] = -inf;
	res.c[0][1] = -inf;
	res.c[0][2] = -inf;
	res.c[1][0] = ax;
	res.c[1][1] = max(0ll, ax - ax1);
	res.c[1][2] = ax + ax1;
	res.c[2][0] = -ax;
	res.c[2][1] = -ax - ax1;
	res.c[2][2] = max(0ll, -ax + ax1);
	return res;
}

struct node
{
	int l, r, tag;
	matrix mt;
} tree[N << 2];

void maketag(int x, int k) // 修改有影响的项
{
	tree[x].tag += k;
	tree[x].mt.c[1][0] += k;
	tree[x].mt.c[1][2] += 2 * k;
	tree[x].mt.c[2][0] -= k;
	tree[x].mt.c[2][1] -= 2 * k;
	return;
}

void pushdown(int x)
{
	maketag(x << 1, tree[x].tag);
	maketag(x << 1 | 1, tree[x].tag);
	tree[x].tag = 0;
}

void pushup(int x)
{
	tree[x].mt = tree[x << 1].mt * tree[x << 1 | 1].mt;
}

void build(int l, int r, int x)
{
	tree[x].l = l, tree[x].r = r;
	tree[x].tag = 0;
	if(l == r)
	{
		tree[x].mt = getmtr(l);
		return;
	}
	int mid = (l + r) >> 1;
	build(l, mid, x << 1);
	build(mid + 1, r, x << 1 | 1);
	pushup(x);
	return;
}

void update(int l, int r, int k, int x) // 区间加
{
	if(l <= tree[x].l && tree[x].r <= r)
		return (void) (maketag(x, k));
	int mid = (tree[x].l + tree[x].r) >> 1;
	pushdown(x);
	if(l <= mid) update(l, r, k, x << 1);
	if(mid < r) update(l, r, k, x << 1 | 1);
	pushup(x);
	return;
}

void modi(int p, int x) // 单点暴力修改
{
	if(p <= tree[x].l && tree[x].r <= p)
		{tree[x].mt = getmtr(p); return;}
	int mid = (tree[x].l + tree[x].r) >> 1;
	pushdown(x);
	if(p <= mid) modi(p, x << 1);
	if(mid < p) modi(p, x << 1 | 1);
	pushup(x);
	return;
}

matrix query(int l, int r, int x) // 查询 [l, r] 内的区间矩乘
{
	if(l <= tree[x].l && tree[x].r <= r)
		return tree[x].mt;
	int mid = (tree[x].l + tree[x].r) >> 1;
	pushdown(x);
	// 分讨左右区间的位置，乘的方向必须是左 -> 右，不能有误
	if(l <= mid && mid < r) return query(l, r, x << 1) * query(l, r, x << 1 | 1);
	else if(l <= mid) return query(l, r, x << 1);
	else if(mid < r) return query(l, r, x << 1 | 1);
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	for(int i = 1; i <= n; i++)
		cin >> a[i], add(i, a[i]), add(i + 1, -a[i]);
	build(1, n, 1);
	for(int c = 1; c <= q; c++)
	{
		cin >> l >> r >> x;
		add(l, x);
		add(r + 1, -x); // 用树状数组维护 a[i]（区间加转化为差分数祖上单点加）
		if(l <= r - 1) update(l, r - 1, x, 1); // 区间加
		// 暴力修改 l - 1 和 r 两个位置
		if(l > 0) modi(l - 1, 1);
		modi(r, 1);
		
		matrix st;
		for(int i = 0; i < 3; i++)
		for(int j = 0; j < 3; j++)
			st.c[i][j] = -inf;
		f[1] = 0;
		g[1][0] = max(-qur(1), -qur(2));
		g[1][1] = max(qur(1), qur(2));
		st.c[0][0] = f[1];
		st.c[0][1] = g[1][0];
		st.c[0][2] = g[1][1]; // 提前处理 F[1]
		if(2 <= n)
		{
			matrix rt = st * query(2, n, 1);
			cout << rt.c[0][0] << '\n';
		}
		else cout << 0 << '\n';
	}
	return 0;
}
```
