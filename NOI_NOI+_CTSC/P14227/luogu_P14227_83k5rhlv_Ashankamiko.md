拿到最优解了！[_OokoukioO_](https://www.luogu.com.cn/user/1665658) 是我的小号。

题目说每次的询问可以不是排列，这就启发我们询问非排列的序列。

定义 $\operatorname{query}$ 函数：容易发现，若我们想知道 $x,y$ 的位置，可以找到一个 $mid$，对于位置 $pos$，若 $pos \le mid$，输出 $x$，否则输出 $y$。

询问出有 $k$ 个位置正确，然后就有三种情况：
- $k=0$：直接确定 $y$ 在左边，$x$ 在右边。
- $k=1$：不确定在哪边，**但能知道 $x,y$ 在同一边。**
- $k=2$：也能直接确定 $x,y$ 的位置。

接下来考虑 $k=1$ 的情况：假设用三个连续的数 $a,b,c$，并且 $\operatorname{query(a,b)}=\operatorname{query(b,c)}=1$，则 $a,b,c$ 在同一边，因此我们可以一直不处理 $\operatorname{query(x,y)}=1$ 的情况，直到出现 $\operatorname{query(n,m)} \neq 1$，然后就能确定 $a,b,c$ 一定和 $n$ 或 $m$ 在同一边。
## AC 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define in cin
#define out cout
#define int long long
#define ios ios::sync_with_stdio(false), in.tie(nullptr), out.tie(nullptr)
int n, ans[1005];
int query(int mid, int x, int y) {
	out << "0 ";
	for (int i = 1; i <= mid; i++) out << x << ' ';
	for (int i = mid + 1; i <= n; i++) out << y << ' ';
	out << endl;
	int X;
	in >> X;
	return X;
}
void solve(int l, int r, vector <int> v) {
	if (l == r) {
		ans[l] = v[0];
		return;
	}
	vector <int> nxt[2];
	int mid = l + r >> 1, id = 0;
	for (int i = 0; i + 1 < v.size(); i++) {
		int x = query(mid, v[i], v[i + 1]);
		if (x == 1) continue;
        x = !x;
		while (id <= i) nxt[x].push_back(v[id++]);
		nxt[x ^ 1].push_back(v[id++]), i++;
	}
	if (id < v.size()) {
		int x = 0;
		if (nxt[0].size() == mid - l + 1) x = 1;
		while (id < v.size())
			nxt[x].push_back(v[id++]);
	}
	solve(l, mid, nxt[0]), solve(mid + 1, r, nxt[1]);
}
signed main() {
	ios;
	in >> n;
	vector <int> v;
	for (int i = 1; i <= n; i++) v.push_back(i);
	solve(1, n, v);
	out << "1 ";
	for (int i = 1; i <= n; i++) out << ans[i] << ' ';
	out << endl;
	return 0;
}
```
