## 题意

[link](https://www.luogu.com.cn/problem/P4111)

## 前置知识

矩阵树定理 (Kirchhoff's Theorem) 指出：

> 对于任意连通无向图 $G$，其生成树的数目等于其拉普拉斯矩阵的任意一个$n-1$阶主子式的行列式值。

数学表达式：
$$
t(G) = \det(L^{(i)})
$$
其中：
- $L$ 是图 $G$ 的拉普拉斯矩阵
- $L^{(i)}$ 表示删除第 $i$ 行第 $i$ 列后的子矩阵
- $t(G)$ 表示 $G$ 的生成树数量

## 题解

对相邻的能到达的所有点连边建图，题目要求的任意两个房间都有唯一通路的方案数实际上就是生成树个数，因此根据矩阵树定理，删掉第一行第一列然后求一遍拉普拉斯矩阵的值即为答案。

## Code

```cpp
// Problem: P4111
#include <bits/stdc++.h>
#define ll long long
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
const int N = 24, mod = 1e9;
int n, m, id[N][N], tot, a[N*N][N*N];
char maze[N][N];
int Solve(int n) {
	int res = 1, p = 1;
	F(i, 1, n) {
		F(j, i + 1, n) {
			while (a[i][i]) {
				int d = a[j][i] / a[i][i];
				F(k, i, n) a[j][k] = (a[j][k] - 1ll * d * a[i][k] % mod + mod) % mod;
				swap(a[i], a[j]), p = -p;
			}
			swap(a[i], a[j]), p = -p;
		}
	}
	F(i, 1, n) res = 1ll * res * a[i][i] % mod;
	return (res * p + mod) % mod;
}
void AE(int x, int y, int xx, int yy) {
	if (xx < 1 || xx > n || yy < 1 || yy > m) return;
	if (maze[x][y] == '*' || maze[xx][yy] == '*') return;
	int u = id[x][y], v = id[xx][yy];
	if (u == 1) u = tot;
	else if (u == tot) u = 1;
	if (v == 1) v = tot;
	else if (v == tot) v = 1;
	a[v][v] = (a[v][v] + 1) % mod;
	a[u][v] = (a[u][v] - 1 + mod) % mod;
}
int main() {
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> m;
	F(i, 1, n) F(j, 1, m) {
		cin >> maze[i][j];
		if (maze[i][j] == '.') id[i][j] = ++tot;
	}
	F(i, 1, n) F(j, 1, m) {
		AE(i, j, i-1, j);
		AE(i, j, i+1, j);
		AE(i, j, i, j-1);
		AE(i, j, i, j+1);
	}
	cout << Solve(tot-1) <<'\n';
	return 0;
}
```
