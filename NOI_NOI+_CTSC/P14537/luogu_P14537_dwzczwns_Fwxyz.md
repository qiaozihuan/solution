### 解题思路
首先，对于一个点，其实就是查询它对应的第 0 层的矩阵最后的塔尖。

于是我们考虑判断是否能为 1。考虑倒推，发现能变成 1 只有这一种情况：

```
100??
0100?
00100
?0010
??001

100?
0100
0010
?001

100
010
001

10
01

1
```
容易发现，只有中间的对角线与上下的 4 条对角线颜色都不相同才能使得最终变成 1，否则就是 0。两条对角线都要判。

同时你会发现中间为 0，两条对角线为 1 是不能继续倒推的。

### 具体实现
用的二维前缀和，码丑勿喷。
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5001;
int T = 1, n, q, h, x, y, s[2][2][N][N];// s[i][j][k][l] 表示第 i 种颜色 左上 / 左下 的出现次数。
bool a[N][N], b[N][N];
string ss;
int lu (int col, int x, int y, int xx, int yy)
	{return s[col][0][xx][yy] - s[col][0][x - 1][y - 1];}
int ru (int col, int x, int y, int xx, int yy)
	{return s[col][1][xx][y] - s[col][1][x - 1][yy + 1];}
bool checkld (int col, int h, int x, int y)
	{return ru (col, x, y, x + h, y + h) == h + 1 && ru ((! col), x, y, x + h - 1, y + h - 1) == h && ru ((! col), x + 1, y + 1, x + h, y + h) == h && ru ((! col), x, y, x + h - 2, y + h - 2) == h - 1 && ru ((! col), x + 2, y + 2, x + h, y + h) == h - 1;}
bool checkrd (int col, int h, int x, int y)
	{return lu (col, x, y, x + h, y + h) == h + 1 && lu ((! col), x, y + 1, x + h - 1, y + h) == h && lu ((! col), x + 1, y, x + h, y + h - 1) == h && lu ((! col), x, y + 2, x + h - 2, y + h) == h - 1 && lu ((! col), x + 2, y, x + h, y + h - 2) == h - 1;}
void init(int n, vector <string> M)
{
	for (int i = 1; i <= n; ++ i)
	{
        ss = ' ' + M[i - 1];
		for (int j = 1; j <= n; ++ j)
			a[i][j] = ss[j] - 48,
			s[a[i][j]][0][i][j] = s[a[i][j]][1][i][j] = 1;
	}
	for (int i = 1; i <= n; ++ i)
		for (int j = 1; j <= n; ++ j)
			s[0][0][i][j] += s[0][0][i - 1][j - 1],
			s[1][0][i][j] += s[1][0][i - 1][j - 1],
			s[0][1][i][j] += s[0][1][i - 1][j + 1],
			s[1][1][i][j] += s[1][1][i - 1][j + 1];
}
bool query (int h, int x, int y)
{
		++ x;
		++ y;
		if (h == 1)
			return (a[x][y] != a[x + 1][y] && a[x][y] != a[x][y + 1] && a[x][y] == a[x + 1][y + 1]);
		if (checkrd (1, h, x, y) || checkld (1, h, x, y) || checkrd (0, h, x, y) || checkld (0, h, x, y))
            return 1;
	return 0;
}
```
