首先考虑对于一个给定的联通大陆，如何对它进行“描边”。\
找到它最靠左上角的那个点，并钦定从这个点的左侧相邻格向下逆时针走。\
由于要“向内”紧贴描边，每次决策按左、前、右、后的优先级尝试走一格。

> 例：设当前方向是向右，那么拓展优先级是：上、右、下、左。


----------

然后考虑如何把曲折的海岸线改成直线。\
直接从一个点划直线到另一个点状态数过多，且不好判定围成的区域内是否有 `x`。\
但反过来想，**填海造陆**是简单的，只需要把原地图填充成按上面行走策略步数最少的地图即可。

一个简单的 Case 是：如果当前点 `.` 周围（四连通）有 $\geq 3$ 个 `A`，则这个点填 `A` 一定不劣。

如果当前点周围八连通没有 `x`，且周围四连通存在两个相邻 `A`，即形如：

```cpp
?A?
A.?
???
```

那么它可以填上 `A`。\
于是你喜提了一个 WA，原因是（下面 `B` 也是大陆）：

```cpp
AAA
A..
A.B
```

形如这样的一个拐角，如果把中间填上了，可能会把某个 `x` 到外侧的通路截断。\
所以需要特判那相邻两个 `A` 的对面 `B` 处是否有大陆。\
另外，在 bfs 扩展的过程中可能会出现新的简单 Case（四连通周围有 $\geq 3$ 个 `A`），需要一并判定。

```cpp
#include <bits/stdc++.h>
#define PII pair<int, int>
using namespace std;
const int N = 1005;
const int dx[] = {-1, 0, 1, 0}, dy[] = {0, 1, 0, -1};	// 0 2 4 6
const int dxx[] = {-1, -1, 0, 1, 1, 1, 0, -1}, dyy[] = {0, 1, 1, 1, 0, -1, -1, -1};
int n, m;
char mp[N][N];

int run(int sx, int sy) {
	int x = sx, y = sy, fx = 2, cnt = 0;
	while (1) {
		for (int t = -1; t <= 2; t++) {
			int f = (fx + t + 4) % 4;
			int xx = x + dx[f], yy = y + dy[f];
			if (xx < 1 || xx > n || yy < 1 || yy > m || mp[xx][yy] != '.') continue;
			++cnt, x = xx, y = yy, fx = f;
			break;
		}
		if (x == sx && y == sy) break;
	}
	return cnt;
}

queue<PII> q;
inline bool chk(int i, int j) {
	int cnt = 0;
	for (int k = 0; k < 4; k++) {
		int x = i + dx[k], y = j + dy[k];
		if (x < 1 || x > n || y < 1 || y > m || mp[x][y] != 'A') continue;
		++cnt;
	}
	return (cnt >= 3);
}
void fill() {
	for (int i = 2; i < n; i++)
		for (int j = 2; j < m; j++) if (mp[i][j] == '.') {
			if (chk(i, j)) q.push({i, j});
		}
	while (q.size()) {
		int x = q.front().first, y = q.front().second; q.pop();
//		cout << "Filled: " << x << ' ' << y << endl;
		if (mp[x][y] == 'A') continue;
		mp[x][y] = 'A';
		for (int i = 0; i < 4; i++) {
			int xx = x + dx[i], yy = y + dy[i];
			if (xx < 1 || xx > n || yy < 1 || yy > m) continue;
			if (chk(xx, yy)) q.push({xx, yy});
		}
	}
}

void print() {
	puts("\n---------------------------------------");
	for (int i = 1; i <= n; i++, puts(""))
		for (int j = 1; j <= m; j++) putchar(mp[i][j]);
	puts("---------------------------------------\n");
}

inline bool chk2(int i, int j) {
	for (int k = 0; k < 8; k++) {
		int x = i + dxx[k], y = j + dyy[k];
		if (x < 1 || x > n || y < 1 || y > m) continue;
		if (mp[x][y] == 'x') return 0;
	}
	
	bool pre = 0;
	for (int k = 0; k <= 4; k++) {
		int t = k % 4, x = i + dx[t], y = j + dy[t];
		if (x < 1 || x > n || y < 1 || y > m || mp[x][y] != 'A') { pre = 0; continue; }
		if (!pre) pre = 1;
		else {
			int tt = (t + (k - 1) + 4) % 8;	// oppsite
			int xx = i + dxx[tt], yy = j + dyy[tt];
			if (mp[xx][yy] == 'A') continue;
			return 1;
		}
	}
	return 0;
}
void fill2() {
	for (int i = 2; i < n; i++)
		for (int j = 2; j < m; j++) if (mp[i][j] == '.') {
			if (chk2(i, j)) q.push({i, j});
		}
	while (q.size()) {
		int x = q.front().first, y = q.front().second; q.pop();
		if (mp[x][y] == 'A' || (!chk(x, y) && !chk2(x, y))) continue;
//		cout << "Filled: " << x << ' ' << y << endl;
		mp[x][y] = 'A';
		for (int i = 0; i < 4; i++) {
			int xx = x + dx[i], yy = y + dy[i];
			if (xx < 1 || xx > n || yy < 1 || yy > m) continue;
			if (chk(xx, yy) || chk2(xx, yy)) q.push({xx, yy});
		}
	}
}

int main() {
//	freopen("P2976_9.in", "r", stdin);
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; i++) scanf("\n %s", mp[i] + 1);
	
	fill();
//	print();
	fill2();
//	print();
	
	int sx = 0, sy = 0;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			if (mp[i][j] == 'A') { sx = i, sy = j - 1; break; }
		}
		if (sx) break;
	}
	if (sy == 0) return 998244353;
	printf("%d\n", run(sx, sy));
	return 0;
}

/*
10 11
...........
.A...AAAAA.
.A.AAA...A.
.A.A...A.A.
.A.A.x.A.A.
.A.A...A.A.
.A.AAAAA.A.
.A.......A.
.AAAAAAAAA.
...........

12 11
...........
.AAAAAAAAA.
.AAAAA...A.
.AAAAA.x.A.
.AAAAA...A.
.AAAAA...A.
.....A...A.
.A...A...A.
.A.......A.
.A.......A.
.AAAAAAAAA.
...........

12 19 
...................
...................
....AAA............
....AAA.x..........
..x.AAA...AAAAA....
....AAAAAAAAAAA....
....AAAAAAAAAAA....
....AAAAAAA...A....
.xx.AAAAAAA.x.A....
....AAAAAAA........
...AAAAAAAAAAAAA...
...................
*/
```
