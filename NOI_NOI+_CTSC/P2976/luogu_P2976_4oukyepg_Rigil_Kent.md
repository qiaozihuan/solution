在 $H \times W$ 的地图上，存在水（`.`）、大陆（`A`）与小岛（`x`）。我们需要求一条长度最短的环形路线，使得：

- 路线只能经过水。

- 路线应包裹整个大陆。

- 路线不应包裹任一小岛。

---

我们考虑**填海造陆**。

对于每个格子，考虑以其为中心的 $3\times 3$ 方格。

设当前格子为 $(i,j)$。

- 与 $(i,j)$ 直接相连的 $4$ 个格子中只有 $1$ 个及以下为大陆时， $(i,j)$ 暂时不填。（Case 1）



- 与 $(i,j)$ 直接相连的 $4$ 个格子中有 $2$ 个为大陆时，分两种情况讨论：

  - 填上 $(i,j)$ 后，会将该 $3\times 3$ 方格中的水分成两部分，则 $(i,j)$ 暂时不填。（Case 2.1）

  - 填上 $(i,j)$ 后，不会将该 $3\times 3$ 方格中的水分成两部分，则将 $(i,j)$ 填为大陆。（Case 2.2）

- 与 $(i,j)$ 直接相连的 $4$ 个格子中有 $3$ 个及以上为大陆时，将 $(i,j)$ 填为大陆。（Case 3）


以下是每种情况的举例。

```
// Case 1:
A..
A..
...
```
```
// Case 2.1:
AA.
...
.A.

AA.
A..
A.x
```
```
// Case 2.2:
AA.
A..
A..
```
```
// Case 3:
AA.
A.A
...
```

若将 $(i,j)$ 填为大陆，需重新判断周围 $8$ 个格子的情况。

---

填海造陆后，求大陆周长即可。

由第一次出现的大陆的上面一格开始（令第一步正方向朝右），每一步依次尝试右转、直走、左转，直至走回起点。走过的格子数即为答案。

---

Code。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1005;
const int d1[4][2] = {{-1, 0}, {0, -1}, {1, 0}, {0, 1}};
const int d2[8][2] = {{-1, -1}, {0, -1}, {1, -1}, {1, 0}, {1, 1}, {0, 1}, {-1, 1}, {-1, 0}};

int n, m, a[N][N];

int t[5];

int read ()
{
	int ret = 0	, f = 1; char ch = getchar ();
	while (ch < '0' || ch > '9')
	{
		if (ch == '-') f = -f;
		ch = getchar ();
	}
	while (ch >= '0' && ch <= '9') ret = (ret << 3) + (ret << 1) + (ch & 15), ch = getchar ();
	return ret * f; 
}

bool chk (int x, int y)
{
	if (x < 1 || y < 1 || x > n || y > m) return 0;
	return 1;
}

void f (int x, int y)
{
	int cnt = 0;
	
	for (int i = 0; i <= 3; i++)
	{
		int now_x = x + d1[i][0], now_y = y + d1[i][1];
		if (chk(now_x, now_y))
		{
			if (a[now_x][now_y] == 'A') t[++cnt] = i;
		}
	}
	
	if (cnt <= 1) return;
	
	if (cnt == 2)
	{
		int id = -1;
		if (t[2] - t[1] == 1) id = t[1];
		if (t[2] - t[1] == 3) id = 3;
		if (id == -1) return;
		if ((id == 0 && a[x + 1][y + 1] != '.')) return;
		if ((id == 1 && a[x - 1][y + 1] != '.')) return;
		if ((id == 2 && a[x - 1][y - 1] != '.')) return;
		if ((id == 3 && a[x + 1][y - 1] != '.')) return;
	}

	a[x][y] = 'A';
	
	for (int i = 0; i <= 7; i++)
	{
		int now_x = x + d2[i][0], now_y = y + d2[i][1];
		if (chk(now_x, now_y)) if (a[now_x][now_y] == '.') f (now_x, now_y);
	}
}

int C (int x, int y)
{
	int ret = 0;
	int now_x = x,now_y = y, lst = 3;
	
	do
	{
		for (int i = -1; i <= 1; i++)
		{
			int now = (lst + i + 4) % 4;
			int _x = now_x + d1[now][0], _y = now_y + d1[now][1];
			if (a[_x][_y] != '.') continue;
			now_x = _x, now_y = _y;
			lst = now;
			break;
		}
		
		ret++;
		
	}while (now_x != x || now_y != y);
	
	return ret;
}

int main ()
{
	n = read(), m = read();
	
	for (int i = 1; i <= n; i++)
	{
		for (int j = 1; j <= m; j++)
		{
			char ch = getchar();
			while (ch != '.' && ch != 'A' && ch != 'x') ch = getchar();
			a[i][j] = ch;	
		}
	}
	
	for (int i = 1; i <= n; i++)
	{
		for (int j = 1; j <= m; j++)
		{
			if (a[i][j] == '.') f (i, j);
		}
	}

	for (int i = 1; i <= n; i++)
	{
		for (int j = 1; j <= m; j++)
		{
			if (a[i][j] == 'A')
			{
				printf("%d\n", C (i - 1, j));
				return 0;
			}
		}
	}
}
```

时间复杂度为 $\mathcal{O}(H\times W)$。
