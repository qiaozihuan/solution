## 题目概括：

[P12087 [RMI 2019] 好数 / Lucky Numbers](https://www.luogu.com.cn/problem/P12087)

给定一个 $n$ 位数字，我们记为 $m$，其第 $n$ 位为 $x_i$，以及 $q$ 次操作或询问。

幸运数：当且仅当该数字在十进制下不包含 `13` 这个连续子串且该数字为非负数。

求出 $[0,m]$ 中幸运数字的个数，同时支持一种操作和一种询问：

- 操作：将 $x_p$ 改为 $d$。
- 询问：求出 $[0,\overline{x_lx_{l+1}\dots x_r}]$ 中幸运数字的个数。

## 思路分析：

1. 不难发现一种数位 dp 算法，我们定义如下状态 $f_{i,0/1,0/1}$ 表示目前我们考虑前 $i$ 位，且目前选择的前 $i$ 位和 $m$ 的前 $i$ 位重合情况为状态的第二维，当前为是否等于 $1$ 为状态的第三维。

2. 按照我们的状态定义，答案就是 $f_{n,0,0}+f_{n,0,1}+f_{n,1,0}+f_{n,1,1}$，但我们发现直接列出转移式子似乎并不是很好做，又注意到题目中的修改操作和提取字串查询，我们立刻想到了矩阵加速，于是我们尝试直接写出矩阵转移过程，为了适应题目中的修改，我们很容易想到用数字给矩阵编号，分别得到矩阵 $M_0$ 到 $M_9$。

3. 具体的，我们令 $dp_i=\begin{bmatrix}f_{i,0,0}&f_{i,0,1}&f_{i,1,0}&f_{i,1,1}\end{bmatrix}$ 这些矩阵一定满足 $dp_{i-1}\cdot M_{x_i}=dp_i$，那我们来思考如何构造这个矩阵。

4. 我们知道一种很简单的构造方式，首先我们对状态编号，编号映射如下：
    |0,0|1  |
    |:-:|:-:|
    |0,1|2  |
    |1,0|3  |
    |1,1|4  |
    
    然后我们这样排列出一个空的矩阵：
    
    |   |1  |2  |3  |4  |
    |:-:|:-:|:-:|:-:|:-:|
    |1  |   |   |   |   |
    |2  |   |   |   |   |
    |3  |   |   |   |   |
    |4  |   |   |   |   |
    
    我们把竖向的状态对横向的状态的贡献所对应的系数，填写到它们交叉格子里，就能够造出来转移矩阵啦！
    
5. 我先展示填写好的矩阵，然后再逐一讲解：
    $$
    M_a=
    \begin{bmatrix}
    9&1&0&0\\
    8&1&0&0\\
    a-[a>1]&[a>1]&[a\ne 1]&[a=1]\\
    a-[a>1]-[a>3]&[a>1]&[a\notin\{1,3\}]&[a=1]
    \end{bmatrix}
    $$
    这里的中括号为艾弗森括号：对于 $[P]$ 而言，当 $P$ 为真时 $[P]=1$ 否则 $[P]=0$。

6. 那上面这个矩阵是怎么来的呢，我们先看第一行，这是状态 $1$ 对其它状态的贡献：
    - 对状态 1：前面的前缀已经不同了，可以取任意一个数值都不会变成相同，但是不能为 $1$，所以共有 $9$ 个。
    - 对状态 2：前面的前缀已经不同了，但是要求为 $1$ 所以只能取 $1$ 这个数字，共 $1$ 个。
    - 对状态 3： 前面的已经不同，无论怎么改都不能相同，无法贡献，为 $0$。
    - 对状态 4： 前面的已经不同，无论怎么改都不能相同，无法贡献，为 $0$。

7. 我们继续看第二行，这是状态 2 对其它状态的贡献：
    - 对状态 1：前面的前缀已经不同，可以任意取一个数字，又因为不能包含 $13$，这里已经包含 $1$，所以后面的不能选 $3$，转移到的状态也不允许包含 $1$，最后的可选数字总共有 $8$ 个。
    - 对状态 2：我们不能包含 $13$，但是状态限定要求这一位只能选择 $1$，这两者并不冲突，最后能选择的数字个数即为 $1$ 个。
    - 对状态 3： 前面的已经不同，无论怎么改都不能相同，无法贡献，为 $0$。
    - 对状态 4： 前面的已经不同，无论怎么改都不能相同，无法贡献，为 $0$。

8. 我们继续看第三行，这是状态 3 对其它状态的贡献：
    - 对状态 1：由于我们是从目前所选则的与 $m$ 的前缀先等，我们想要转移到不相等的状态，那么我们能选择的数字一定满足 $d\in[0,a-1]$，共 $a$ 个数字，如果 $a>1$，那么这个范围就会包括 $1$，但是转移到的状态 1 不允许为 $1$，所以要去掉，于是减掉 $[a>1]$，最后为 $a-[a>1]$。
    - 对状态 2：同样的，我们转移过去也可以选择 $d\in[0,a-1]$，但转移状态要求一定 $1$，所以要么 $1\in[0,a-1]$ 要么就无法转移，所以就是 $[a>1]$。
    - 对状态 3：为了保持前缀相同，那么我们只能选择 $a$，也就是只有 $1$ 种，但如果 $a=1$ 但是转移状态要求 $a\ne 1$ 矛盾，那么就无法转移，所以应该为 $[a\ne 1]$。
    - 对状态 4：同理为了保持前缀相同，我们同样需要选择 $a$，但是这里状态要求必须要满足 $a=1$，所以一旦 $a\ne 1$ 就无法转移，所以就是 $[a=1]$。

9. 我们继续看第四行，这是状态 4 对其它状态的贡献：
    - 对状态 1：由于我们是从目前所选则的与 $m$ 的前缀先等，我们想要转移到不相等的状态，那么我们能选择的数字一定满足 $d\in[0,a-1]$，共 $a$ 个数字，如果 $a>1$，那么这个范围就会包括 $1$，但是转移到的状态 1 不允许为 $1$，所以要去掉，于是减掉 $[a>1]$，同时这里前面一位是 $1$ 所以这一位也不能是 $3$，一旦 $a>3$ 那么就会包含，所以还要减去 $[a>3]$，最后为 $a-[a>1]-[a>3]$。
    - 对状态 2：同样的，我们转移过去也可以选择 $d\in[0,a-1]$，但转移状态要求一定 $1$，所以要么 $1\in[0,a-1]$ 要么就无法转移，这里不需要额外讨论 $a=3$ 的情况，因为这两个条件是不矛盾的，$1\ne 3$，所以就是 $[a>1]$。
    - 对状态 3：为了保持前缀相同，那么我们只能选择 $a$，也就是只有 $1$ 种，但如果 $a=1$ 但是转移状态要求 $a\ne 1$ 矛盾，那么就无法转移，同时由于不能包含 $13$ 的限制，$a\ne 3$ 也会发生矛盾，所以应该为 $[a\notin\{1,3\}]$。
    - 对状态 4：同理为了保持前缀相同，我们同样需要选择 $a$，但是这里状态要求必须要满足 $a=1$，所以一旦 $a\ne 1$ 就无法转移，同时 $a=1$ 和 $a\ne 3$ 并不矛盾，不需要考虑，所以就是 $[a=1]$。

10. 至此我们分析好了矩阵，我们来首先考虑第一个问题，$[0,m]$ 中有多少个满足的数字呢？首先我们要确认初始状态的 $dp_0$，也就是什么都没选，那么这个状态是满足第三个的，什么都没选为空，长度为 $0$ 的前缀也是空，所以前缀相等，同时空肯定和 $1$ 不等，因此只有状态 $3$ 满足这个特征，于是 $dp_0=\begin{bmatrix}0&0&1&0\end{bmatrix}$，按照我们定义的矩阵的地推关系 $dp_{i-1}\cdot M_{x_i}=dp_i$，答案就是 $dp_n=dp_0\cdot M_{x_1}\cdot M_{x_2}\dots M_{x_n}$。

11. 同样的我们对于中间的一段数字 $l$ 到 $r$ 答案也可以写成 $dp_0\cdot M_{x_l}\cdot M_{x_{l+1}}\dots M_{x_r}$。所以我们需要维护快速求出区间矩阵乘法的算法或者是数据结构。

12. 同时题目还带有修改操作，也就是改变 $x_i$，这也会进而改变其对应的矩阵，所以我们实际上要找的算法或数据结构一定能支持区间乘法操作和单点修改，我们立刻想到了线段树和树状数组，但是这里树状数组我们无法使用，因为有的矩阵不可逆，比如：
    $$
    M_3=\begin{bmatrix}
    9&1&0&0\\
    8&1&0&0\\
    2&1&1&0\\
    2&1&0&0
    \end{bmatrix}
    $$
    我们注意到这个矩阵可以划分成四个 $2\times 2$ 的小矩阵，而且其中右上角的那个是 $0$ 矩阵，是个分块上三角，所以我们可以用整体分块行列式 $\det(M_3)=\det(U)\det(T)$，来计算，其中 $U$ 表示左上矩阵，$T$ 表示右下矩阵，$\det(U)=9\times 1-8\times 1=9-8=1$，$\det(T)=1\times 0-0\times 0=0-0=0$，所以 $\det(M_3)=1\times 0=0$，因此该矩阵不满秩，不可逆。
    找不到逆矩阵我们就没法使用树状数组，因为它要求维护信息具有可逆性，但是 $M_3$ 不可逆，所以就是不能用，而不是如某些题解所说只是太麻烦。

13. 现在我们剩下的候选数据结构只有线段树，自然就是线段树了，建树时存储矩阵，然后就是模板了。

## 具体实现流程：

1. 随机的头文件和变量，以及把矩阵封装成结构体，方便传递。
```cpp
#include <bits/stdc++.h>
#define int long long
#define lc (p*2)
#define rc (p*2+1)
using namespace std;
struct node {
	int a[5][5];
}tree[400001], m[11];
const int mod = 1e9 + 7;
int num[100001];
```

2. 加法取模优化。
```cpp
void add(int& a, int b) {
	a += b;
	if (a >= mod)
		a -= mod;
	if (a < 0)
		a += mod;
}
```

3. 矩阵乘法，这里先用 `long long` 存储统一取模，节省时间复杂度。
```cpp
node ctime(node a, node b) {
	node c;
	for (int i = 1; i <= 4; i++)
		for (int j = 1; j <= 4; j++)
			c.a[i][j] = 0;
	for (int i = 1; i <= 4; i++)
		for (int j = 1; j <= 4; j++)
			for (int k = 1; k <= 4; k++)
				c.a[i][j] += a.a[i][k] * b.a[k][j];
	for (int i = 1; i <= 4; i++)
		for (int j = 1; j <= 4; j++)
			c.a[i][j] %= mod;
	return c;
}
```

4. 初始化每个数字对应的矩阵 $M$。
```cpp
void init() {
	for (int i = 0; i <= 9; i++) {
		m[i].a[1][1] = 9;
		m[i].a[1][2] = 1;
		m[i].a[1][3] = 0;
		m[i].a[1][4] = 0;
		m[i].a[2][1] = 8;
		m[i].a[2][2] = 1;
		m[i].a[2][3] = 0;
		m[i].a[2][4] = 0;
		m[i].a[3][1] = i - (i > 1);
		m[i].a[3][2] = (i > 1);
		m[i].a[3][3] = (i != 1);
		m[i].a[3][4] = (i == 1);
		m[i].a[4][1] = i - (i > 1) - (i > 3);
		m[i].a[4][2] = (i > 1);
		m[i].a[4][3] = (i != 1 && i != 3);
		m[i].a[4][4] = (i == 1);
	}
}
```

5. 线段树上传。
```cpp
void push_up(int p) {
	tree[p] = ctime(tree[lc], tree[rc]);
}
```

6. 线段树建树。
```cpp
void build(int l, int r, int p) {
	if (l == r) {
		tree[p] = m[num[l]];
		return;
	}
	int mid = (l + r) / 2;
	build(l, mid, lc);
	build(mid + 1, r, rc);
	push_up(p);
}
```

7. 线段树单点矩阵更新。
```cpp
void update(int l, int r, int p, int x, int k) {
	if (l == x && l == r) {
		tree[p] = m[k];
		return;
	}
	int mid = (l + r) / 2;
	if (x <= mid)
		update(l, mid, lc, x, k);
	else
		update(mid + 1, r, rc, x, k);
	push_up(p);
}
```

8. 线段树区间矩阵乘积查询。
```cpp
node query(int l, int r, int p, int ql, int qr) {
	if (ql <= l && r <= qr)
		return tree[p];
	int mid = (l + r) / 2;
	if (qr <= mid)
		return query(l, mid, lc, ql, qr);
	else if (ql > mid)
		return query(mid + 1, r, rc, ql, qr);
	else
		return ctime(query(l, mid, lc, ql, qr), query(mid + 1, r, rc, ql, qr));
}
```

9. 求 $dp_0\cdot M$，这里只算了第三项的，因为 $dp_0$ 只有第三项有贡献而且是 $1$，所以矩阵第三行的和就是答案。
```cpp
int get_ans(node a) {
	int res = 0;
	for (int i = 1; i <= 4; i++)
		add(res, a.a[3][i]);
	return res;
}
```

10. 主函数调用操作。
```cpp
signed main() {
	init();
	int n, q;
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		char c;
		cin >> c;
		num[i] = c - '0';
	}
	build(1, n, 1);
	cout << get_ans(tree[1]) << '\n';
	while (q--) {
		int op, a, b;
		cin >> op >> a >> b;
		if (op == 1)
			cout << get_ans(query(1, n, 1, a, b)) << '\n';
		else
			update(1, n, 1, a, b);
	}
	return 0;
}
```
## 完整代码：
```cpp
#include <bits/stdc++.h>
#define int long long
#define lc (p*2)
#define rc (p*2+1)
using namespace std;
struct node {
	int a[5][5];
}tree[400001], m[11];
const int mod = 1e9 + 7;
int num[100001];
void add(int& a, int b) {
	a += b;
	if (a >= mod)
		a -= mod;
	if (a < 0)
		a += mod;
}
node ctime(node a, node b) {
	node c;
	for (int i = 1; i <= 4; i++)
		for (int j = 1; j <= 4; j++)
			c.a[i][j] = 0;
	for (int i = 1; i <= 4; i++)
		for (int j = 1; j <= 4; j++)
			for (int k = 1; k <= 4; k++)
				c.a[i][j] += a.a[i][k] * b.a[k][j];
	for (int i = 1; i <= 4; i++)
		for (int j = 1; j <= 4; j++)
			c.a[i][j] %= mod;
	return c;
}
void init() {
	for (int i = 0; i <= 9; i++) {
		m[i].a[1][1] = 9;
		m[i].a[1][2] = 1;
		m[i].a[1][3] = 0;
		m[i].a[1][4] = 0;
		m[i].a[2][1] = 8;
		m[i].a[2][2] = 1;
		m[i].a[2][3] = 0;
		m[i].a[2][4] = 0;
		m[i].a[3][1] = i - (i > 1);
		m[i].a[3][2] = (i > 1);
		m[i].a[3][3] = (i != 1);
		m[i].a[3][4] = (i == 1);
		m[i].a[4][1] = i - (i > 1) - (i > 3);
		m[i].a[4][2] = (i > 1);
		m[i].a[4][3] = (i != 1 && i != 3);
		m[i].a[4][4] = (i == 1);
	}
}
void push_up(int p) {
	tree[p] = ctime(tree[lc], tree[rc]);
}
void build(int l, int r, int p) {
	if (l == r) {
		tree[p] = m[num[l]];
		return;
	}
	int mid = (l + r) / 2;
	build(l, mid, lc);
	build(mid + 1, r, rc);
	push_up(p);
}
void update(int l, int r, int p, int x, int k) {
	if (l == x && l == r) {
		tree[p] = m[k];
		return;
	}
	int mid = (l + r) / 2;
	if (x <= mid)
		update(l, mid, lc, x, k);
	else
		update(mid + 1, r, rc, x, k);
	push_up(p);
}
node query(int l, int r, int p, int ql, int qr) {
	if (ql <= l && r <= qr)
		return tree[p];
	int mid = (l + r) / 2;
	if (qr <= mid)
		return query(l, mid, lc, ql, qr);
	else if (ql > mid)
		return query(mid + 1, r, rc, ql, qr);
	else
		return ctime(query(l, mid, lc, ql, qr), query(mid + 1, r, rc, ql, qr));
}
int get_ans(node a) {
	int res = 0;
	for (int i = 1; i <= 4; i++)
		add(res, a.a[3][i]);
	return res;
}
signed main() {
	init();
	int n, q;
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		char c;
		cin >> c;
		num[i] = c - '0';
	}
	build(1, n, 1);
	cout << get_ans(tree[1]) << '\n';
	while (q--) {
		int op, a, b;
		cin >> op >> a >> b;
		if (op == 1)
			cout << get_ans(query(1, n, 1, a, b)) << '\n';
		else
			update(1, n, 1, a, b);
	}
	return 0;
}
```
