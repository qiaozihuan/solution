## 题目分析

拿到题目，我们就发现题目并没有规定三种环的四个顶点的大小关系，这使得我们并不能很容易地去构造。于是考虑给每个环都钦定一个顺序。观察发现，每个环都有一种上下两行都递增的方案，于是考虑强制上下两行都递增。设左上角、左下角、右下角、右上角的整数分别为 $a,b,c,d$，则我们可以构造出下面的排列顺序：

| 类型                | 大小顺序        |
| ------------------- | --------------- |
| type1（第一列递增） | $a < d < b < c$ |
| type1（第一列递减） | $b < c < a < d$ |
| type2（第一列递增） | $a < b < c < d$ |
| type2（第一列递减） | $b < a < d < c$ |
| type3（第一列递增） | $a < b < d < c$ |
| type3（第一列递减） | $b < a < c < d$ |

这样，只要我们再强制每一行的第一列单调递增的话，所有环的大小顺序就确定了。然后根据钦定出来的大小顺序建图，跑拓扑排序即可。

## AC代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define all(a) a.begin(), a.end()
#define fr first
#define sc second
#define mkp make_pair
#define my_assert(cond, msg) do { \
	if((!cond)) { \
		cerr << "Assertion failed in" << __FILE__ << " line " << __LINE__ << ": " << msg; \
		abort(); \
	} \
} while(0)
using ll = long long;
using ull = unsigned long long;
using int128 = __int128;
using uint128 = unsigned __int128;
using db = double;
using ldb = long double;
using pii = pair<int, int>;

constexpr int N = 2.5e5 + 10;
int n, m, deg[N], ans[510][510];
vector<int> e[N];

int getid(pii p) {
	auto [x, y] = p;
	return (x - 1) * m + y;
}
pii getpos(int id) {
	int x = id / m + 1, y = id % m;
	if(!y) x--, y = m;
	return {x, y};
}

vector<int> topo() {
	for(int u = 1; u <= n * m; u++)
		for(auto v : e[u]) deg[v]++;
	vector<int> order;
	queue<int> q;
	for(int i = 1; i <= n * m; i++)
		if(!deg[i]) q.push(i);
	while(!q.empty()) {
		int u = q.front();
		q.pop();
		order.push_back(u);
		for(auto v : e[u]) {
			deg[v]--;
			if(!deg[v]) q.push(v);
		}
	}
	return order;
}

void solve() {
	cin >> n >> m;

	for(int i = 1; i <= n; i++) {
		for(int j = 1; j < m; j++)
			e[getid({i, j})].push_back(getid({i, j + 1}));
		if(i < n) e[getid({i, 1})].push_back(getid({i + 1, 1}));
	}

	for(int i = 1; i < n; i++) {
		bool typ = 1;
		for(int j = 1; j < m; j++) {
			char ch;
			cin >> ch;
			switch(ch) {
				case '1': {
					if(typ) {
						e[getid({i, j + 1})].push_back(getid({i + 1, j}));
						typ = 1;
					} else {
						e[getid({i + 1, j + 1})].push_back(getid({i, j}));
						typ = 0;
					}
					break;
				}
				case '2': {
					if(typ) {
						e[getid({i, j})].push_back(getid({i + 1, j}));
						e[getid({i + 1, j + 1})].push_back(getid({i, j + 1}));
						typ = 0;
					} else {
						e[getid({i + 1, j})].push_back(getid({i, j}));
						e[getid({i, j + 1})].push_back(getid({i + 1, j + 1}));
						typ = 1;
					}
					break;
				}
				case '3': {
					if(typ) {
						e[getid({i, j})].push_back(getid({i + 1, j}));
						e[getid({i + 1, j})].push_back(getid({i, j + 1}));
						e[getid({i, j + 1})].push_back(getid({i + 1, j + 1}));
						typ = 1;
					} else {
						e[getid({i + 1, j})].push_back(getid({i, j}));
						e[getid({i, j})].push_back(getid({i + 1, j + 1}));
						e[getid({i + 1, j + 1})].push_back(getid({i, j + 1}));
						typ = 0;
					}
					break;
				}
			}
		}
	}

	vector<int> order(topo());
	for(int i = 0; i < n * m; i++) {
		auto [x, y] = getpos(order[i]);
		ans[x][y] = i + 1;
	}

	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= m; j++) cout << ans[i][j] << ' ';
		cout << '\n';
	}
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T = 1;
	// cin >> T;
	while(T--) solve();
	return 0;
}
```
