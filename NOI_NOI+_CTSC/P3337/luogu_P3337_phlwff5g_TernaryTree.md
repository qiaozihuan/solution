很显然，我们可以设第 $i$ 个位置建 $x_i$ 个塔，于是把这个题目转化为一个线性规划模型：

$$
\begin{aligned}
\min &\sum_{i=1}^n C_ix_i \\
D_i\le&\sum_{i=L_j}^{R_j}x_i\quad (1\le j\le m)
\end{aligned}
$$

一个求 $\min$ 的东西，我们自然而然想到去对偶这个线性规划，于是得到：

$$
\begin{aligned}
\max &\sum_{i=1}^m D_iy_i \\
C_i\ge&\sum_{L_j\le i\le R_j}y_j\quad (1\le i\le n)
\end{aligned}
$$

这东西是一个线性规划板子，可以直接使用单纯形法去解决掉。

关于单纯形法的介绍可上网查找相关教程，或查阅 2016 年国集论文学习。

另外单纯形法跑的快不快很大程度上取决于写的好不好。经常有一些等价的代码跑起来速度差距很大。我卡了一天的 70pts 90pts 最终重构代码终于通过了此题。 

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

typedef double db;
const int maxn = 1e3 + 10;
const int maxm = 1e4 + 10;
const db eps = 1e-6;
const db inf = 1e9;

struct Simplex {
	int n, m;
	db f[maxn][maxm];
	
	void init(int _n, int _m) {
		n = _n;
		m = _m;
	}
	
	void pivot(int r, int c) {
		// 将第 r 个基变量换进，把第 c 个非基变量换出
		db k = -f[r][c];
		f[r][c] = -1;
		for (int i = 0; i <= n; i++) f[r][i] /= k;
		for (int j = 0; j <= m; j++) {
			if (j == r || fabs(f[j][c]) < eps) continue;
			k = f[j][c];
			f[j][c] = 0;
			for (int p = 0; p <= n; p++) f[j][p] += f[r][p] * k;
		}
	}
	
	bool simplex() {
		int c = -1, r = -1;
		for (int i = 1; i <= n; i++) {
			if (f[0][i] > eps && (c == -1 || f[0][i] > f[0][c])) c = i;
		}
		if (c == -1) return 1;
		for (int j = 1; j <= m; j++) {
			if (f[j][c] < -eps) {
				if (r == -1) r = j;
				else if (f[j][0] / (-f[j][c]) < f[r][0] / (-f[r][c])) r = j;
			}
		}
		pivot(r, c);
		return simplex();
	}
};

int n, m;
Simplex S;

signed main() {
	cin >> n >> m;
	S.init(m, n);
	for (int i = 1; i <= n; i++) cin >> S.f[i][0];
	for (int i = 1; i <= m; i++) {
		int l, r;
		cin >> l >> r >> S.f[0][i];
		for (int j = l; j <= r; j++) S.f[j][i] = -1;
	}
	S.simplex();
	cout << (int) S.f[0][0] << endl;
	return 0;
}

```
