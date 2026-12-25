### 题意
给一张 $n \times n$ 的网格图，初始每个相邻格子之间都有一条边，接下来每次删除一条边，然后判断删除的这条边的两点是否还连通。强制在线。
## 思路
不强制在线，直接离线倒序，并查集：[AT_abc447_e](https://www.luogu.com.cn/problem/AT_abc447_e)。

~~但是这题暴力能拿 $93$ 分。~~

题目说依次删边，这个过程反过来，然后维护连通性不就行了吗？

具体地：如果两个点已经在同一联通块内了，再合并会成环，那么就意味着这两个点无法到达。

注意判断的时候不能直接按照题意来，要判断另一条边的那个点与这个点是否连通，如果已经连通了，加上这条边会成环。这样就可以全面维护连通性，因为其他方向的联通块有传递性。
## AC 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define in cin
#define out cout
#define int long long
#define ios ios::sync_with_stdio(false), in.tie(nullptr), out.tie(nullptr)
int n, k, fa[1505 * 1505], ans = 1;
int id(int x, int y) {
	return x * n + y;
}
int find(int x) {
	if (fa[x] == x)
		return x;
	return fa[x] = find(fa[x]);
}
void merge(int x, int y) {
	fa[find(x)] = find(y);
}
signed main() {
	ios;
	in >> n >> k;
	for (int i = 1; i < n; i++)
		for (int j = 1; j < n; j++)
			fa[id(i, j)] = id(i, j);
	while (k--) {
		int a1, b1, a2, b2, a, b;
		char ch1, ch2, ch;
		in >> a1 >> b1 >> ch1 >> a2 >> b2 >> ch2;
		if (ans)
			a = a1, b = b1, ch = ch1;
		else
			a = a2, b = b2, ch = ch2;
		if (ch == 'E') {
			if (find(id(a, b)) == find(id(a, b - 1)))
				ans = 0;
			else
				ans = 1;
			merge(id(a, b), id(a, b - 1));
		} else {
			if (find(id(a - 1, b)) == find(id(a, b)))
				ans = 0;
			else
				ans = 1;
			merge(id(a, b), id(a - 1, b));
		}
		if (ans)
			out << "TAK\n";
		else
			out << "NIE\n";
	}
	return 0;
}
```
