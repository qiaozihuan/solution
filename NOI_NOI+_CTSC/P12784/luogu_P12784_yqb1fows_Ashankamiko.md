好好玩的题。
#### 题意
有一个 $(2n+1)(2n+1)$ 的地图，每个格子会有一个脚印指向前一个探索者下一步去哪，或是空地，或是宝藏的位置。保证探索者不会重复探索同一个位置且宝藏只有一个。

初始位于 $(n+1,n+1)$，并且 $(n+1,n+1)$ 的脚印指向北。

在 $30000$ 步内找到宝藏的位置。

$1 \le n \le 2000$。
## 思路
不难想到分治，通过不断缩小矩阵大小得到宝藏位置。

每次分治从中间切开矩阵，考虑如何判断位于哪个矩阵，容易想到若一个矩阵里有宝藏则进入这个矩阵的脚步数肯定大于出去这个矩阵的脚步数，因为找到宝藏就不会出来了。

因此判断一个矩阵内是否有宝藏需要知道这个矩阵的流量，需要知道这个矩阵边界的两行，才能判断出去的步数和进入的步数。

分析一下纯探索边界的步数。第一次大约走 $4n$ 步，第二次走 $2n$ 步，后面走 $n,\frac{n}{2},\frac{n}{4}\dots$ 步，不难发现这大概只需要 $8n$ 步即可，算上其他移动 $30000$ 步足够。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define in cin
#define out cout
char maps[4005][4005];
int n;
namespace player {
	int x, y;
	void left() {
		y--;
		out << '<' << endl;
		char ch; in >> ch;
		if (ch == 'G') exit(0);
		maps[x][y] = ch;
	}
	void right() {
		y++;
		out << '>' << endl;
		char ch; in >> ch;
		if (ch == 'G') exit(0);
		maps[x][y] = ch;
	}
	void down() {
		x++;
		out << 'v' << endl;
		char ch; in >> ch;
		if (ch == 'G') exit(0);
		maps[x][y] = ch;
	}
	void up() {
		x--;
		out << '^' << endl;
		char ch; in >> ch;
		if (ch == 'G') exit(0);
		maps[x][y] = ch;
	}
	void move(int tx, int ty) {
		while (x < tx) down();
		while (x > tx) up();
		while (y < ty) right();
		while (y > ty) left();
	}
};
using player::down;
using player::up;
using player::left;
using player::right;
using player::move;
bool check(int lx, int ly, int rx, int ry) {
	int cnt = 0;
	if (lx <= n + 1 && ly <= n + 1 && n + 1 <= rx && n + 1 <= ry) cnt++;
	for (int i = ly; i <= ry; i++) cnt += maps[lx - 1][i] == 'v', cnt += maps[rx + 1][i] == '^', cnt -= maps[lx][i] == '^', cnt -= maps[rx][i] == 'v';
	for (int i = lx; i <= rx; i++) cnt += maps[i][ly - 1] == '>', cnt += maps[i][ry + 1] == '<', cnt -= maps[i][ly] == '<', cnt -= maps[i][ry] == '>';
	return cnt > 0;
}
void solve(int lx, int ly, int rx, int ry) {
	int midx = lx + rx >> 1, midy = ly + ry >> 1;
	move(midx, midy);
	if (rx - lx >= ry - ly) {
		for (int i = 0; i < ry - midy; i++) right();
		down();
		for (int i = 0; i < ry - ly; i++) left();
		up();
		for (int i = 0; i < midy - ly; i++) right();
		if (check(lx, ly, midx, ry)) solve(lx, ly, midx, ry);
		else solve(midx + 1, ly, rx, ry);
	} else {
		for (int i = 0; i < rx - midx; i++) down();
		right();
		for (int i = 0; i < rx - lx; i++) up();
		left();
		for (int i = 0; i < midx - lx; i++) down();
		if (check(lx, ly, rx, midy)) solve(lx, ly, rx, midy);
		else solve(lx, midy + 1, rx, ry);
	}
}
signed main() {
	ios::sync_with_stdio(false), in.tie(nullptr), out.tie(nullptr);
	in >> n;
	maps[n + 1][n + 1] = '^', player::x = n + 1, player::y = n + 1, solve(1, 1, n << 1 | 1, n << 1 | 1);
	return 0;
}
```
