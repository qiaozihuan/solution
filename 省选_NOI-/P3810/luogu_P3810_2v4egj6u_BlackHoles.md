注：本文通过模板题详解 CDQ 分治，并分段附上代码以供理解。本文略长，但保证详细！

### CDQ 分治应用背景

动态规划的优化，点对有关问题，化动态问题为静态。

### CDQ 分治算法流程

以本题为例。

我们将三个属性用结构体存储。（$a$，$b$，$c$ 分别为第一、二、三关键字）

我们按关键字顺序进行排序。

排序后，我们对点对进行去重，在结构体当中记录个数。

同时，我们在结构体中记录该点对贡献的答案，即 $ans_{i}$ 表示满足 $a_j \le a_i$ 且 $b_j \le b_i$ 且 $c_j \le c_i$ 的 $j$ 的个数。（暂时不考虑自身重复贡献，去重后每个点按单独考虑）

```cpp
struct Node {
	int a, b, c;
	int ans, num; // num 为重复个数。
} ar[N], tmp[N];

bool cmp(Node x, Node y) {
	return (x.a < y.a) || (x.a == y.a && x.b < y.b) || (x.a == y.a && x.b == y.b && x.c < y.c);
}

sort(tmp + 1, tmp + m + 1, cmp);
// 去重，统计个数。
int cnt = 0;
for (int i = 1; i <= m; ++i) {
    ++cnt;
    if (i == m || check(tmp[i], tmp[i+1])) {
        ar[++n] = tmp[i], ar[n].num = cnt;
        cnt = 0;
    }
}
```

接下来是 CDQ 分治的**重点部分**。

其名为分治，必然有分治的思想。

假如此时处理区间 $[l,r]$ 的点对，我们取中间值 $mid$，将其分为 $[l, mid]$ 和 $(mid, r]$ 两个区间，分别处理其中满足条件的点对，再设计算法处理跨越两个区间的点对（$l \le i \le mid$，$mid < j \le r$）。

于是采取递归的方法：

```cpp
void CDQ(int l, int r) {
	if (l == r)
		return ;
	int mid = (l + r) >> 1;
	CDQ(l, mid), CDQ(mid + 1, r);
	// 设计算法处理跨越区间的点对。
	return ;
} 
```

那么对于这题，如何设计算法？为方便叙述，将 $[l, mid]$ 区间命名为 $A$ 区间，$(mid, r]$ 区间命名为 $B$ 区间。

首先我们已经按 $a$ 进行了排序，所以有性质：对于任意 $i \in A$，$j \in B$，都有 $a_i \le a_j$。

所以，我们需要统计的是满足 $i \in A$，$j \in B$，且满足 $b_i \le b_j$ 且 $c_i \le c_j$ 的个数。

我们接着对 $A$ 和 $B$ 这两个区间分别按 $b$ 进行排序，注意到原先的性质仍然存在。

我们使用两个双指针，$pl$ 和 $pr$ 分别指向 $A$ 和 $B$ 区间的数，初始时都指向各自区间最左边的数。注意到当 $pr$ 向右移动时，满足 $b_i \le b_{pr}$ 的 $i$ 只会向右移动，且原先的 $i$ 一定满足。于是我们得到单调性：$pr$ 向右移动时，$pl$ 也只会向右移动。

所以对于 $pr$，区间 $[l, pl]$ 的数 $i$ 都满足 $a_i \le a_{pr}$ 且 $b_i \le b_{pr}$。我们只需要统计区间 $[l, pl]$ 中有多少个数满足 $c_i \le c_{pr}$ 即可。

于是容易想到对 $c$ 建立一个权值树状数组（线段树也可以，更繁琐），$pl$ 向右移动时将 $c_{pl}$ 加入数组，对于 $pr$ 查询 $[1, c_{pr}]$ 的个数即可。

有很多细节需要注意：每次递归函数中都要清空树状数组，且不能暴力清空，否则影响复杂度，复杂度分析后面有。

代码不长。

```cpp
void CDQ(int l, int r) {
	if (l == r)
		return ;
	int mid = (l + r) >> 1;
	CDQ(l, mid), CDQ(mid + 1, r);
	sort(ar + l, ar + mid + 1, cmpb), sort(ar + mid + 1, ar + r + 1, cmpb);
	int pl = l, pr = mid + 1;
	while (pr <= r) {
		while (pl <= mid && ar[pl].b <= ar[pr].b) {
			tr.add(ar[pl].c, ar[pl].num);
			++pl;
		}
		ar[pr].ans += tr.sum(ar[pr].c);
		++pr;
	}
	for (int k = l; k < pl; ++k) // 清空树状数组。
		tr.add(ar[k].c, -ar[k].num);
	return ;
} 
```

最后统计答案时不要忘记重复点对的贡献！

好吧，差点忘记写复杂度分析了。

### 时间复杂度分析

外层排序：$O(n \log n)$。

内层 CDQ 分治：单次排序与维护树状数组 $O(n \log n)$，总时间复杂度 $T(n) = O(n \log n) + 2T(\frac{n}{2}) = O(n (\log n) ^ 2)$。

### 完整代码

```cpp
// CDQ 分治模板。
#include <bits/stdc++.h>
#define lowbit(x) (x & -x);
using namespace std;
typedef long long ll;
const int N = 100005;
const int V = 200005;
int n, m, k;
ll tot[N];
struct Node {
	int a, b, c;
	int ans, num; // num 为重复个数。
} ar[N], tmp[N];
struct Tree {
	int t[V];
	int sum(int x) {
		int res = 0;
		while (x) {
			res += t[x];
			x -= lowbit(x);
		}
		return res;
	}
	void add(int x, int val) {
		while (x < V) {
			t[x] += val;
			x += lowbit(x);
		}
		return ;
	}
} tr;
int read(void) {
	int x = 0;
	char ch = getchar();
	while (!isdigit(ch))
		ch = getchar();
	while (isdigit(ch)) {
		x = x * 10 + ch - 48;
		ch = getchar();
	}
	return x;
}
void write(int x) {
	if (x > 9)
		write(x / 10);
	putchar(x % 10 + 48);
	return ;
}
bool cmp(Node x, Node y) {
	return (x.a < y.a) || (x.a == y.a && x.b < y.b) || (x.a == y.a && x.b == y.b && x.c < y.c);
}
bool cmpb(Node x, Node y) {
	return x.b < y.b;
}
bool check(Node x, Node y) {
	return (x.a != y.a || x.b != y.b || x.c != y.c);
}
void CDQ(int l, int r) {
	if (l == r)
		return ;
	int mid = (l + r) >> 1;
	CDQ(l, mid), CDQ(mid + 1, r);
	sort(ar + l, ar + mid + 1, cmpb), sort(ar + mid + 1, ar + r + 1, cmpb);
	int pl = l, pr = mid + 1;
	while (pr <= r) {
		while (pl <= mid && ar[pl].b <= ar[pr].b) {
			tr.add(ar[pl].c, ar[pl].num);
			++pl;
		}
		ar[pr].ans += tr.sum(ar[pr].c);
		++pr;
	}
	for (int k = l; k < pl; ++k) // 清空树状数组。
		tr.add(ar[k].c, -ar[k].num);
	return ;
} 
int main(void) {
	m = read(), k = read();
	for (int i = 1; i <= m; ++i)
		tmp[i].a = read(), tmp[i].b = read(), tmp[i].c = read();
	sort(tmp + 1, tmp + m + 1, cmp);
	// 去重，统计个数。
	int cnt = 0;
	for (int i = 1; i <= m; ++i) {
		++cnt;
		if (i == m || check(tmp[i], tmp[i+1])) {
			ar[++n] = tmp[i], ar[n].num = cnt;
			cnt = 0;
		}
	}
	CDQ(1, n);
	// 统计重复贡献！
	for (int i = 1; i <= n; ++i) {
		int real_ans = ar[i].ans + ar[i].num - 1; // 最后统计自身的重复贡献！
		tot[real_ans] += ar[i].num;
	}
	for (int i = 0; i < m; ++i) {
		write(tot[i]);
		putchar('\n');
	}
	return 0;
}
```
