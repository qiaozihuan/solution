## 题意

有一个 $n\times m$ 的网格房间，`1` 表示有家具，`0` 表示空地。你只能从左上角 $(1,1)$ 出发，每次向右或向下走，最终到达右下角 $(n,m)$，路上不能踩到家具。如果存在这样的路径，房间就是“好的”。

初始房间保证是好的，且左上和右下没有家具。现在有 $Q$ 次操作，每次尝试在一个**之前没有家具**的格子上放家具。如果放完之后房间仍然是好的，就真的放上去，输出 `1`；否则什么都不做，输出 `0`。

## 思考

直接每放一个家具就重新搜索会超时。因为只能向右向下走，我们可以先找出所有**可能被某条合法路径经过的格子**，称之为“关键格“。这些格子满足：既能从起点沿着规则走到它，又能从它沿着规则走到终点。

- 如果家具放在**非关键格**上，完全不影响任何路径，直接成功。
- 如果家具放在**关键格**上，这个格子被堵死，可能引发一系列“关键格”变成“非关键格”的变化：一个关键格如果“上边和左边都没有关键格”或者“下边和右边都没有关键格”，它就再也不可能被任何合法路径经过了，也必须删除。删除一个格子后，可能让它的邻居也不满足条件。

我们维护当前所有关键格，每次尝试放家具时，模拟一次删除传播。如果传播结束时所有关键格都被删光，或者碰到了某个之前就判定为 `0` 的格子，说明放了之后房间不再好，操作失败，需要回滚。否则操作成功，被删掉的格子标记为非关键格。

由于每个格子最多被加入关键格一次、被删除一次，总复杂度可以做到 $O(nm+Q)$。

## 实现

1. **预处理**\
   从 $(1,1)$ 出发，只向右向下 BFS，标记所有能到达的格子；再从 $(n,m)$ 出发，只向左向上 BFS，标记所有能到达的格子。两个标记同时为真的格子就是初始关键格。同时记录关键格的总数。\
   为了方便判断边界，可以在网格外围添加虚拟的关键格（如第 0 行的第 1 列，第 1 行的第 0 列等）。

2. **操作**\
   对于要放家具的格子 $(x,y)$：
   - 如果它当前不是关键格，放上去无影响，输出 `1`。
   - 否则，尝试删除一系列关键格：从 $(x,y)$ 开始，将它移除，然后检查它的四个邻居；若某个邻居不再满足“关键”条件，也将其移除，并继续检查它的邻居。用一个列表记录本次删除的所有格子。
   - 删除过程中，如果出现以下两种情况之一，说明操作**失败**：
     - 删除的格子数量等于当前关键格总数（路径全断）。
     - 删除波及到了之前某次判定为 `0` 的格子（这样的格子一旦被删，整个房间必然不再好）。\
       失败时需要回滚：将列表中的格子恢复为关键格状态，输出 `0`，并把本次尝试的 $(x,y)$ 标记，之后遇到它直接判定失败。
   - 否则操作**成功**：从关键格总数中减去删除的数量，输出 `1`，被删掉的格子不再加回。

[Submissions](https://www.luogu.com.cn/record/290429947)

::::info[Code]

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
const int N = 1e3 + 10;
int n, m, q;
int c[N][N];

int dx[4] = {0, 1, 0, -1}, dy[4] = {1, 0, -1, 0};
bool check(int x, int y){
	return 1 <= x && x <= n && 1 <= y && y <= m && c[x][y] != 1;
}

bool vis[N][N];
void bfs(int x, int y){
	queue <pair <int, int> > q;
	q.emplace(x, y);
	vis[x][y] = true;
	while(!q.empty()){
		int tx = q.front().first, ty = q.front().second;
		q.pop();
		for(int d = 0; d < 2; d ++){
			int nx = tx + dx[d], ny = ty + dy[d];
			if(!check(nx, ny) || vis[nx][ny]) continue;
			vis[nx][ny] = true;
			q.emplace(nx, ny);
		}
	}
}

bool vis2[N][N];
void bfs2(int x, int y){
	queue <pair <int, int> > q;
	q.emplace(x, y);
	vis2[x][y] = true;
	while(!q.empty()){
		int tx = q.front().first, ty = q.front().second;
		q.pop();
		for(int d = 2; d < 4; d ++){
			int nx = tx + dx[d], ny = ty + dy[d];
			if(!check(nx, ny) || vis2[nx][ny]) continue;
			vis2[nx][ny] = true;
			q.emplace(nx, ny);
		}
	}
}

bool chk(int x, int y){
	return (vis[x - 1][y] || vis[x][y - 1]) && (vis[x + 1][y] || vis[x][y + 1]);
}

int cnt;
bool flag[N][N], flg = false;
vector <pair <int, int> > del;
void bfs3(int x, int y){
	queue <pair <int, int> > q;
	vis[x][y] = false;
	del.emplace_back(x, y);
	q.emplace(x, y);
	while(!q.empty()){
		int tx = q.front().first, ty = q.front().second;
		q.pop();
		for(int d = 0; d < 4; d ++){
			int nx = tx + dx[d], ny = ty + dy[d];
			if(!check(nx, ny) || !vis[nx][ny]) continue;
			if(!chk(nx, ny)){
				if(flag[nx][ny]) goto end;
				vis[nx][ny] = false;
				del.emplace_back(nx, ny);
				q.emplace(nx, ny);
			}
		}
	}
	return;
	end:;
	flg = true;
	return;
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin >> n >> m;
	for(int i = 1; i <= n; i ++){
		for(int j = 1; j <= m; j ++){
			cin >> c[i][j];
		}
	}
	bfs(1, 1), bfs2(n, m);
	for(int i = 1; i <= n; i ++){
		for(int j = 1; j <= m; j ++){
			vis[i][j] = vis[i][j] && vis2[i][j];
			cnt += vis[i][j];
		}
	}
	vis[0][1] = vis[1][0] = true;
	vis[n][m + 1] = vis[n + 1][m] = true;
	cin >> q;
	while(q --){
		int x, y;
		cin >> x >> y;
		if(!vis[x][y]) cout << "1\n";
		else{
			del.clear();
			flg = false;
			bfs3(x, y);
			if(cnt == del.size() || flg){
				flag[x][y] = true;
				cout << "0\n";
				for(pair <int, int> i : del){
					vis[i.first][i.second] = true;
				}
			}
			else{
				cnt -= del.size();
				cout << "1\n";
			}
		}
	}
	return 0;
}
```
::::
