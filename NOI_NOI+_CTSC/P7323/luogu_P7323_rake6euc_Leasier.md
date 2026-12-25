首先可以注意到 $(u, v)$ 合法等价于 $(v, u)$ 合法。

考虑在一个括号序列的基础上添加一对同色括号，即：

- 已知点对 $(u, v)$ 合法。
- 有同色左括号边 $x \to v, x \to w$。
- 则点对 $(u, w)$ 合法。

或者说，$v, w$ 两个点是完全等价的。

于是一个暴力的想法是：

- 对于每个等价类 $S$，令 $\forall x \in S, \operatorname{belong}_x = S$。初始每个等价类只含一个点。
- 每次选取 $\operatorname{belong}_v \neq \operatorname{belong}_w$，使得有同色左括号边 $x \to v, x \to w$，然后合并 $\operatorname{belong}_v, \operatorname{belong}_w$。
- 重复该过程直接没有两个等价类被合并。
- 答案为所有等价类的 $C_{size}^2$ 之和，因为此时无法在等价类间构造出一对同色左右括号。

但直接做的时间复杂度为 $O(nm)$，显然不能通过。

注意到有效的合并只有 $O(n)$ 次，考虑用数据结构维护这一过程。

我们对每个等价类开一个 map，key 为颜色，val 为该颜色的出边指向的任意一点。

每当我们新加入一条边，若 $v$ 所在等价类的 map 中不含 $w$ 这一 key，则将 $(w, u)$ 插入；否则，我们可以合并 $w$ 对应 val 和 $u$。

考虑拿一个 queue 维护所有待合并项，每次取出两个可合并的等价类启发式合并，仿照新加入一条边的方式合并其 map 即可。

时间复杂度为 $O(n \log n + m \log^2 n)$。

代码：
```cpp
#include <iostream>
#include <queue>
#include <map>
#include <cstdio>

using namespace std;

typedef long long ll;

int root[300007], size[300007];
queue<pair<int, int> > q;
map<int, int> mp[300007];

inline void init(int n){
	for (int i = 1; i <= n; i++){
		root[i] = i;
		size[i] = 1;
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

int get_root(int x){
	if (root[x] == x) return x;
	return root[x] = get_root(root[x]);
}

inline void merge(int x, int y){
	int x_root = get_root(x), y_root = get_root(y);
	if (x_root != y_root){
		if (size[x_root] > size[y_root]) swap(x_root, y_root);
		root[x_root] = y_root;
		size[y_root] += size[x_root];
		for (map<int, int>::iterator i = mp[x_root].begin(); i != mp[x_root].end(); i++){
			int ch = i->first, u = i->second;
			if (!mp[y_root].count(ch)){
				mp[y_root][ch] = u;
			} else {
				q.push(make_pair(mp[y_root][ch], u));
			}
		}
		mp[x_root].clear();
	}
}

inline ll comb_2(int n){
	return (ll)n * (n - 1) / 2;
}

int main(){
	int n = read(), m = read(), k = read();
	ll ans = 0;
	init(n);
	for (int i = 1; i <= m; i++){
		int u = read(), v = read(), w = read();
		if (!mp[v].count(w)){
			mp[v][w] = u;
		} else {
			q.push(make_pair(mp[v][w], u));
		}
	}
	while (!q.empty()){
		pair<int, int> pr = q.front();
		q.pop();
		merge(pr.first, pr.second);
	}
	for (int i = 1; i <= n; i++){
		if (get_root(i) == i) ans += comb_2(size[i]);
	}
	cout << ans;
	return 0;
}
```
