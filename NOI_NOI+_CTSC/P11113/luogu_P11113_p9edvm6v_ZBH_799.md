## 题目分析

暴力模拟是非常简单的，但这样做是 $\mathcal O(nmq)$ 的，显然无法通过。而题目又没有给我们其他有效信息，所以我们只能优化暴力。通过手动模拟发现：

- 对于形如 `LL`、`LR` 这种相邻字符都是操作同一根水平或竖直轴的，只用保留后一个操作即可。

- 对于形如 `LUL` 的操作，最后面的那个操作不会产生任何影响，可以删去。

考虑这样简化操作串之后会变成什么样子。设简化后的操作串为 $t$，对于操作 $t_i$，它不可能和 $t_{i+1}$ 操作同一根水平或竖直轴，这样的话，$t_i$ 和 $t_{i+2}$ 操作的就是同一根水平或竖直轴。但 $t_i$ 又不可能和 $t_{i+2}$ 相等，于是 $t_i$ 只能和 $t_{i+2}$ 方向相反，这样的话，$t_i$ 就和 $t_{i+4}$ 相等。于是我们就得到 $t$ 一定形如 $X,Y,\operatorname{opp}(X),\operatorname{opp}(Y),X,Y,\operatorname{opp}(X),\operatorname{opp}(Y),\dots$，其中 $\operatorname{opp}(X)$ 表示 $X$ 的相反方向。这也就是说 $t$ 的周期为 $4$。于是我们考虑再周期上做文章。

当我们执行完第一个周期之后，我们会发现棋子在角落里形成了一个阶梯的形状，并且我们发现后面不管执行多少遍周期，这些棋子占用的位置总是不会变的。于是我们考虑对每个位置 $p$ 记录一个 $to_p$，表示执行完一个周期之后原本在 $p$ 上的棋子会跑到 $to_p$ 去。因为不管执行多少遍周期，这些棋子占用的位置总是不会变的，所以 $to$ 序列一定会形成若干个置换环。这样的话，假设我们一共要执行 $k$ 个周期，当前位置 $p$ 所在的置换环长度为 $l$，我们只需要将 $p$ 上的棋子移动到置换环上 $p$ 的 $k \bmod l$ 个点之后的位置即可。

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

const int N = 1e6 + 10;
int n, m, to[N];
bool vis[N];
vector<vector<int>> ring;

int getdr(char ch) {
	if(ch == 'L') return 0;
	if(ch == 'U') return 1;
	if(ch == 'R') return 2;
	return 3;
}

int getid(pii p) {return (p.fr - 1) * m + p.sc;}
pii getpos(int x) {return x % m ? mkp(x / m + 1, x % m) : mkp(x / m, m);}

void work(vector<string> &a, vector<vector<int>> &id, string str) {
	for(auto ch : str) {
		if(ch == 'L' || ch == 'R') {
			for(int i = 1; i <= n; i++) {
				string cur;
				vector<int> num;
				for(int j = 1; j <= m; j++) {
					if(islower(a[i][j])) {
						cur += a[i][j];
						num.push_back(id[i][j]);
					}
				}
				if(ch == 'L') {
					a[i] = ' ' + cur + string(m - cur.size(), '.');
					for(int j = 1; j <= cur.size(); j++) id[i][j] = num[j - 1];
					fill(id[i].begin() + cur.size() + 1, id[i].end(), 0);
				} else {
					a[i] = ' ' + string(m - cur.size(), '.') + cur;
					fill(id[i].begin() + 1, id[i].begin() + m - cur.size() + 1, 0);
					for(int j = 1; j <= cur.size(); j++) id[i][j + m - cur.size()] = num[j - 1];
				}
			}
		} else {
			for(int i = 1; i <= m; i++) {
				string cur;
				vector<int> num;
				for(int j = 1; j <= n; j++) {
					if(islower(a[j][i])) {
						cur += a[j][i];
						num.push_back(id[j][i]);
					}
				}
				if(ch == 'U') {
					for(int j = 1; j <= cur.size(); j++) a[j][i] = cur[j - 1], id[j][i] = num[j - 1];
					for(int j = cur.size() + 1; j <= n; j++) a[j][i] = '.', id[j][i] = 0;
				} else {
					for(int j = 1; j <= n - cur.size(); j++) a[j][i] = '.', id[j][i] = 0;
					for(int j = 1; j <= cur.size(); j++) a[j + n - cur.size()][i] = cur[j - 1], id[j + n - cur.size()][i] = num[j - 1];
				}
			}
		}
	}
}

void dfs(int x, int id) {
	if(vis[x] || !x) return;
	vis[x] = 1;
	ring[id].push_back(x);
	dfs(to[x], id);
}

void solve() {
	cin >> n >> m;
	vector<string> a(n + 1);
	for(int i = 1; i <= n; i++) {
		cin >> a[i];
		a[i] = ' ' + a[i];
	}
	string str;
	cin >> str;

	string s;
	for(auto ch : str) {
		while(1) {
			if(s.empty()) {
				s += ch;
				break;
			}
			if(!((getdr(ch) ^ getdr(s.back())) & 1)) {
				s.pop_back();
				continue;
			}
			if(s.size() > 1 && s[s.size() - 2] == ch) break;
			s += ch;
			break;
		}
	}

	if(s.size() <= 8) {
		vector<vector<int>> id(n + 1, vector<int> (m + 1));
		work(a, id, s);
		for(int i = 1; i <= n; i++) {
			for(int j = 1; j <= m; j++) cout << a[i][j];
			cout << '\n';
		}
		return;
	}

	vector<vector<int>> id1(n + 1, vector<int> (m + 1));
	int tot = 0;
	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= m; j++) {
			if(a[i][j] == '.') continue;
			id1[i][j] = ++tot;
		}
	}
	work(a, id1, s.substr(0, 4));
	vector<pii> pos1(tot);
	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= m; j++) {
			if(!id1[i][j]) continue;
			pos1[id1[i][j] - 1] = {i, j};
		}
	}

	vector<pii> pos2(tot);
	vector<string> b(a);
	vector<vector<int>> id2(id1);
	work(b, id2, s.substr(4, 4));
	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= m; j++) {
			if(!id2[i][j]) continue;
			pos2[id2[i][j] - 1] = {i, j};
		}
	}
	fill(to + 1, to + n * m + 1, 0);
	for(int i = 0; i < tot; i++) to[getid(pos1[i])] = getid(pos2[i]);

	fill(vis + 1, vis + n * m + 1, 0);
	ring.clear();
	for(int i = 1; i <= n * m; i++) {
		if(vis[i]) continue;
		ring.push_back(vector<int> ());
		dfs(i, ring.size() - 1);
	}

	int tim = (s.size() >> 2) - 2, rem = s.size() & 3;
	vector<string> res(n + 1, string(m + 1, ' '));
	for(auto &vec : ring) {
		for(int i = 0; i < vec.size(); i++) {
			auto [x1, y1] = getpos(vec[i]);
			auto [x2, y2] = getpos(vec[(i + tim % vec.size()) % vec.size()]);
			res[x2][y2] = b[x1][y1];
		}
	}
	vector<vector<int>> id(n + 1, vector<int> (m + 1));
	work(res, id, s.substr(0, rem));

	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= m; j++) cout << res[i][j];
		cout << '\n';
	}
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int T = 1;
	cin >> T;
	while(T--) solve();
	return 0;
}
```
