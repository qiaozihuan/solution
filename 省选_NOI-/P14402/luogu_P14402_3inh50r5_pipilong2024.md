考虑建下列有向边。
- 滑到四个方向的第一个冰块前，代价为 $1$。
- 移动到四个方向的非冰块相邻格点，代价为 $2$。

题目所求即为 $(r_1,c_1)$ 到 $(r_2,c_2)$ 的最短路。

容易发现这样子建边而不考虑生成冰块会存在很多非法路径，下证所有非法路径均不是最短路：
- 若考虑操作一所生成的冰块，直接返回等价于操作二，若绕一圈回到起点（例如先向右滑动到冰块前，并在起点生成一个冰块，再依次往下左上回到最初的位置）代价至少为 $3$，这一步劣于直接向下移动一格，代价为 $2$。
- 若考虑操作二所生成的冰块，直接前进（例如先向右，左滑动，移动到右边一格，再继续向右滑动）劣于只执行一步操作一，若是继续绕一圈再回到原位，步数显然只会更多。

证毕。

那么下面只需建边跑一个最短路即可。
:::success[AC]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pii pair<int,int>
#define pip pair<int,pii>
const int maxn = 1e3 + 10;
const int dx[] = {0, 1, 0, -1}, dy[] = {1, 0, -1, 0};
int R, C, r1, c1, r2, c2;
bool mp[maxn][maxn];
int Up[maxn][maxn], Dn[maxn][maxn], Lt[maxn][maxn], Rt[maxn][maxn];
int vis[maxn][maxn], d[maxn][maxn];
priority_queue<pip, vector<pip>, greater<pip>>q;
void init() {
	for (int i = 1; i <= R; i++) {
		for (int j = 1; j <= C; j++) {
			Lt[i][j] = Lt[i][j - 1] + 1;
			if (mp[i][j]) Lt[i][j] = -1;
		}
		for (int j = C; j >= 1; j--) {
			Rt[i][j] = Rt[i][j + 1] + 1;
			if (mp[i][j]) Rt[i][j] = -1;
		}
	}
	for (int j = 1; j <= C; j++) {
		for (int i = 1; i <= R; i++) {
			Up[i][j] = Up[i - 1][j] + 1;
			if (mp[i][j]) Up[i][j] = -1;
		}
		for (int i = R; i >= 1; i--) {
			Dn[i][j] = Dn[i + 1][j] + 1;
			if (mp[i][j]) Dn[i][j] = -1;
		}
	}
}//提前跑出每个格点滑动到四个方向第一个冰块前所需移动的距离 
void slip(int k, int &x, int &y) {
	if (k == 0) y -= Lt[x][y];
	else if (k == 1) y += Rt[x][y];
	else if (k == 2) x -= Up[x][y];
	else x += Dn[x][y];
}
signed main() {
	//freopen("skate.in", "r", stdin);
	//freopen("skate.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> R >> C;
	for (int i = 1; i <= R; i++) {
		string str;
		cin >> str, str = "-" + str;
		for (int j = 1; j <= C; j++) mp[i][j] = (str[j] == '#');
	}
	init();
	cin >> r1 >> c1 >> r2 >> c2;
	for (int i = 1; i <= R; i++) for (int j = 1; j <= C; j++) d[i][j] = 1e18;
	d[r1][c1] = 0, q.push({0, {r1, c1}});
	while (!q.empty()) {
		auto [val, _] = q.top();
		auto [x, y] = _;
		q.pop();
		if (vis[x][y]) continue;
		vis[x][y] = 1;
		for (int k = 0; k < 4; k++) {
			int nx = x + dx[k], ny = y + dy[k];
			if (nx < 1 || nx > R || ny < 1 || ny > C || mp[nx][ny]) continue;
			if (d[nx][ny] <= val + 2) continue;
			d[nx][ny] = val + 2;
			q.push({d[nx][ny], {nx, ny}});
		}//移动相邻格点 
		for (int k = 0; k < 4; k++) {
			int nx = x, ny = y;
			slip(k, nx, ny);
			if (nx < 1 || nx > R || ny < 1 || ny > C || mp[nx][ny]) continue;
			if (d[nx][ny] <= val + 1) continue;
			d[nx][ny] = val + 1;
			q.push({d[nx][ny], {nx, ny}});
		}//滑动 
	}
	if (d[r2][c2] == 1e18) d[r2][c2] = -1;
	cout << d[r2][c2];
	return 0;
}
```
:::
