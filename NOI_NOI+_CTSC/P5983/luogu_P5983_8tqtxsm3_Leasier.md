感觉维护最上最下两条可行路径有点太抽象了。

------------

直接维护连通性实在是太抽象了，考虑来维护一些特殊的路径——比如说**最靠上**（即可行时尽量往 $y$ 递增方向走）和**最靠下**（即可行时尽量往 $x$ 递增方向走）的路径，记之为 $P_1, P_2$。

- 当 $(x, y)$ 在 $P_1$ 上方或 $P_2$ 下方或在 $P_1, P_2$ 之间，其对 $P_1, P_2$ 无影响，于是可以插入。
- 当 $(x, y)$ 同时在 $P_1, P_2$ 上，显然所有路径都会经过这里，于是插入后不存在合法路径。
- 当 $(x, y)$ 在 $P_1, P_2$ 之一上，其会发生变化但必然存在合法路径，我们来讨论其变化。下面钦定 $(x, y) \in P_1$。

我们首先需要一种便于维护的方式表出 $P_1$：考虑设 $\operatorname{up}_i$ 表示 $P_1$ 在第 $i$ 列上最下方点的 $x$ 坐标，初始 $\forall i \in [0, m), \operatorname{up}_i = 1$，$\operatorname{up}_m = n$。

于是一个 $(x, y)$ 在 $P_1$ 上等价于 $x \in [\operatorname{up}_{y - 1}, \operatorname{up}_y]$。

当我们需要绕过一个 $(x, y)$，首先我们需要 $\forall i \in [y - 1, m]$，令 $\operatorname{up}_i \leftarrow \max(\operatorname{up}_i, x + 1)$。

但问题在于此时 $(x + 1, y - 1)$ 的右边或上边可能存在原来在 $P_1$ 下方的障碍，现在我们同样需要绕过它们。

递归处理即可。不难发现任何一个障碍都只会至多一次从“在 $P_1$ 下方”变为“在 $P_1$ 上方”，于是递归总次数为 $O(q)$。

树状数组维护 $\operatorname{up}_i$ 即可。

$P_2$ 可以类似地维护。时间复杂度为 $O(q(\log n + \log m))$。

代码：
```cpp
#include <set>
#include <cstdio>

using namespace std;

set<int> s1[100007], s2[100007];

inline int lowbit(int x){
	return x & (-x);
}

namespace Up {
	int tree[100007];
	
	inline void chkmax(int n, int x, int k){
		n++;
		x++;
		while (x <= n){
			tree[x] = max(tree[x], k);
			x += lowbit(x);
		}
	}
	
	inline int get_val(int x){
		int ans = 0;
		x++;
		while (x > 0){
			ans = max(ans, tree[x]);
			x -= lowbit(x);
		}
		return ans;
	}
	
	void forbid(int x, int y, int n, int m){
		if (x < get_val(y - 1)) return;
		s1[x].erase(y);
		s2[y].erase(x);
		chkmax(m, y - 1, x + 1);
		if (x < n){
			set<int>::iterator it = s1[x + 1].lower_bound(y - 1);
			if (it != s1[x + 1].end()) forbid(x + 1, *it, n, m);
		}
		if (y > 1){
			set<int>::iterator it = s2[y - 1].lower_bound(x + 1);
			if (it != s2[y - 1].begin()) forbid(*(--it), y - 1, n, m);
		}
	}
}

namespace Down {
	int tree[100007];
	
	inline void init(int n){
		n++;
		for (register int i = 1; i <= n; i++){
			tree[i] = 0x7fffffff;
		}
	}
	
	inline void chkmin(int x, int k){
		x++;
		while (x > 0){
			tree[x] = min(tree[x], k);
			x -= lowbit(x);
		}
	}
	
	inline int get_val(int n, int x){
		int ans = 0x7fffffff;
		n++;
		x++;
		while (x <= n){
			ans = min(ans, tree[x]);
			x += lowbit(x);
		}
		return ans;
	}
	
	void forbid(int x, int y, int n, int m){
		if (x > get_val(m, y)) return;
		s1[x].erase(y);
		s2[y].erase(x);
		chkmin(y, x - 1);
		if (x > 1){
			set<int>::iterator it = s1[x - 1].lower_bound(y + 1);
			if (it != s1[x - 1].begin()) forbid(x - 1, *(--it), n, m);
		}
		if (y < m){
			set<int>::iterator it = s2[y + 1].lower_bound(x - 1);
			if (it != s2[y + 1].end()) forbid(*it, y + 1, n, m);
		}
	}
}

inline int read(){
	int ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = ans * 10 + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}

inline bool check(int x, int y, int n, int m){
	if (s1[x].count(y)) return false;
	int p1 = Up::get_val(y - 1), q2 = Down::get_val(m, y);
	if (x < p1 || x > q2) return false;
	int p2 = Up::get_val(y), q1 = Down::get_val(m, y - 1);
	bool f = p1 <= x && x <= p2, g = q1 <= x && x <= q2;
	if (f && g) return true;
	if (f){
		Up::forbid(x, y, n, m);
	} else if (g){
		Down::forbid(x, y, n, m);
	} else {
		s1[x].insert(y);
		s2[y].insert(x);
	}
	return false;
}

int main(){
	int n = read(), m = read(), k = read(), v = 0;
	Down::init(m);
	Up::chkmax(m, 0, 1);
	Up::chkmax(m, m, n);
	Down::chkmin(0, 1);
	Down::chkmin(m, n);
	for (register int i = 1; i <= k; i++){
		int r = read(), c = read(), z = read(), x, y;
		x = (r ^ v) % n + 1;
		y = (c ^ v) % m + 1;
		if (check(x, y, n, m)){
			printf("TAK\n");
			v ^= z;
		} else {
			printf("NIE\n");
		}
	}
	return 0;
}
```
