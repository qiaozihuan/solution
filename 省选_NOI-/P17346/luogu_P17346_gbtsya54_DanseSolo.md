upd 26.09.27：搜索部分增加了记忆化剪枝，优化了代码运行时间，感谢审核员提醒。

---

观察到 $m \le 10$，且棋子数随轮数减少，于是很自然的想到搜索。直接 DFS 枚举吃子顺序，每层列出全部合法吃子后，按起点、终点字典序排序，依次尝试是否可行、并记录不可行的棋盘状态。需要注意的是，每轮仅能吃一子，即象、车、后吃子的移动路径上不能存在其他棋子。

理论时间复杂度上界约为 $O(m^2 \cdot (5 n^2)^m)$，不过实际上受到移动以及吃子限制以及剪枝约束、搜索空间远小于这个上界就是了。

```cpp line-numbers
#include<bits/stdc++.h>
#define LoveFurina ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
#define F(x, l, r) for(int x = l; x <= r; ++x)
#define B(x, r, l) for(int x = r; x >= l; --x)
#define ll long long
using namespace std;

const int M = 12;

int n, m;
struct Node {
	char form; int x, y; bool exi;
} pie[M];

struct Move {
	int i, j; string loc1, loc2;
	inline bool operator < (const Move &rhs) const {
		return loc1 != rhs.loc1 ? loc1 < rhs.loc1 : loc2 < rhs.loc2;
	}
};
string sol[M];
bool found = 0;

unordered_set<string> dead;

inline bool checkEmpty(int i, int j) {
	Node &a = pie[i], &b = pie[j];
	int ox = min(max(b.x - a.x, -1), 1);
	int oy = min(max(b.y - a.y, -1), 1);
	int x = a.x + ox, y = a.y + oy;
	while (x != b.x || y != b.y) {
		F (k, 1, m) {
			Node &c = pie[k];
			if (c.exi && c.x == x && c.y == y) return 0;
		}
		x += ox, y += oy;
	}
	return 1;
}

inline bool can(int i, int j) {
	Node &a = pie[i], &b = pie[j];
	int dx = abs(a.x - b.x), dy = abs(a.y - b.y);
	switch (a.form) {
		case 'N': {
			return dx == 1 && dy == 2 || dx == 2 && dy == 1;
			break;
		}
		case 'K': {
			return dx <= 1 && dy <= 1;
			break;
		}
		case 'R': {
			if (!!dx && !!dy) return 0;
			return checkEmpty(i, j);
			break;
		}
		case 'B': {
			if (dx != dy) return 0;
			return checkEmpty(i, j);
			break;
		}
		case 'Q': {
			if (!!dx && !!dy && dx != dy) return 0;
			return checkEmpty(i, j);
			break;
		}
		default: cout << "Furina & Focalors SUPERMACY!";
	}
}

inline string getPos(int x, int y) {
	return string(1, 'A' + x - 1) + string(1, '0' + y);
}

inline string getState() {
    vector<string> vec;
    F (i, 1, m) if (pie[i].exi) 
        vec.push_back(string(1, pie[i].form) + getPos(pie[i].x, pie[i].y));
    sort(vec.begin(), vec.end());
    string res;
    for (auto &h : vec) res += h;
    return res;
}

inline void dfs(int stp) {
	if (found) return;
	if (stp == m) {
		found = 1;
		return;
	}
	
	string sta = getState();
	if (dead.count(sta)) return;
	
	vector<Move> vec;
	F (i, 1, m) if (pie[i].exi) F (j, 1, m) if (i != j && pie[j].exi) if (can(i, j))
		vec.push_back({i, j, getPos(pie[i].x, pie[i].y), getPos(pie[j].x, pie[j].y)});
	sort(vec.begin(), vec.end());
	
	for (auto &h : vec) {
		Node &a = pie[h.i], &b = pie[h.j]; int tmpX = a.x, tmpY = a.y;
		a.x = b.x, a.y = b.y, b.exi = 0;
		sol[stp] = string(1, pie[h.i].form) + ": " + h.loc1 + " -> " + h.loc2;
		dfs(stp + 1); if (found) return;
		a.x = tmpX, a.y = tmpY, b.exi = 1;
	}
	
	dead.insert(sta);
}

signed main() {
	LoveFurina;
	
	cin >> n >> m;
	F (i, 1, m) {
		char p, x, y; cin >> p >> x >> y;
		pie[i] = {p, x - 'A' + 1, y - '0', 1};
	}
	
	dfs(1);
	if (!found) cout << "No solution";
	else F (i, 1, m - 1) cout << sol[i] << '\n';
	
return 0;
}

// 生命如同戏剧，你永远预料不到转折出现在哪一篇章。
// 世间的奇遇之所以存在，就是为了给世人带来转机。

```
