### 前提说明

不是，这个相似度和样例。。。

链接：[P8047 [COCI 2015/2016 #4] GALAKSIJA](https://www.luogu.com.cn/problem/P8047)，[P3359 改造异或树](https://www.luogu.com.cn/problem/P3359)。

说明，本题解是我从另一题目所迁移。由于算法一致，我也不好修改什么。。

### 题意

有 $n$ 个节点，$n - 1$ 条边，组成了一棵树。

需要找出无序对 $(x, y)$ 满足：

- $x \neq y$。
- $x, y$ 连通。
- $x, y$ 异或简单路径权值为 $0$。

但是每一次会摧毁一条边，然后输出无序对数量。

### 写题小日志：

看题 ing。。。

思考。然后我悟啦。

然后没有初始化。坠。

### 思路

首先知道删除边没有建边合并好，所以倒着加边。

然后发现操作非常简单。前两个直接是正常的并查集，最后一个等价于两点到当前并查集根的异或和为 $0$。

难度在于合并。

首先合并根为 $X, Y$ 的两集合时，可以将 $X$ 的根设为 $Y$。然后假设 $X$ 中的 $x$ 和 $Y$ 中的 $y$ 有连边，我们直接计算 $X$ 到根的异或为 两点分别到原来根的异或和异或上边权。

关键在于计算次数。

计算式子很好推，但是转移时可以通过枚举元素个数少的集合进行遍历计算。由于每一次找到的是少的集合，相当于最劣状态下的满二叉树每一次遍历了 $n$ 个叶子结点，注意到复杂度是 $O(n\log_2 {n})$ 的。

### 代码

```cpp
#include <iostream>
#include <unordered_map>

#define int long long

using namespace std;
const int N = 1e5 + 5;
int n, a[N], b[N], z[N], id[N], f[N], v[N];
int siz[N];
unordered_map<int, int> mp[N];
int ans = 0;
int Ans[N];
inline int find(int x) {
	if (f[x] == x) return f[x];
	int w = f[x];
	find(f[x]);
	v[x] ^= v[w];
	return f[x] = find(f[x]);
}
inline void init() {
	for (int i = 1; i <= n; i++) {
		f[i] = i;
		siz[i] = 1;
		v[i] = 0;
		mp[i][0]++;
	}
	return ;
}
inline void merge(int x, int y, int w) {
	int X = find(x), Y = find(y);
	if (X == Y) return ;
	if (siz[X] >= siz[Y]) {
		swap(x, y);
		swap(X, Y);
	}
	// meijv x zhao y 
	for (auto items : mp[X]) {
		int need = items.first ^ w ^ v[x] ^ v[y];
		ans += mp[Y][need] * items.second;
		mp[Y][need] += items.second;
	}
	siz[Y] += siz[X];
	f[X] = Y;
	v[X] = w ^ v[x] ^ v[y];
	return ;
}
signed main() {
	ios :: sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	init();
	for (int i = 1; i < n; i++) {
		cin >> a[i] >> b[i] >> z[i];
	}
	for (int i = n - 1; i >= 1; i--) {
		cin >> id[i];
	}
	Ans[n] = 0;
	for (int i = 1; i < n; i++) {
		merge(a[id[i]], b[id[i]], z[id[i]]);
		Ans[n - i] = ans;
	}
	for (int i = 1; i <= n; i++) cout << Ans[i] << '\n';
	return 0;
}
```
