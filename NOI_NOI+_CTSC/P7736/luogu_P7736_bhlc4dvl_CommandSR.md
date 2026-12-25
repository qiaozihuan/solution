## 题意

[link](https://www.luogu.com.cn/problem/P7736)

## 题解

前置知识：LGV 引理。

令 $dotn_i$ 为第 $i$ 层点的个数，将第一层的 $dotn_1$ 个点作为起点集合，第 $n$ 层的 $dotn_n$ 个点作为终点集合，考虑预处理出它们两两之间的路径个数，然后跑 LGV 引理的板子。

设 $dp_{i, j, k}$ 为第 $i$ 层的点 $j$ 到第 $n$ 层的点 $k$ 的路径数。

初始状态 $dp_{n,i,j} = [i = j]$，其中 $i, j \in S_n$。

转移方程 $dp_{i,u,k} \leftarrow dp_{i,u,k} + dp_{i+1,v,k}$。其中存在一条边 $u \rightarrow v$，$u \in S_i$。

最后令 $A_{i,j} = dp_{1,i,j}$，根据 LGV 引理，对矩阵 $A$ 行列式求值即可。

## Code

```cpp
// Problem: P7736
#include <bits/stdc++.h>
#define ll long long
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 205, mod = 998244353;
int n, dotn[N], dotm[N], f[N][N][N], a[N][N];
vector<int> G[N][N];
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
void RUF() {
	n = rd();
	F(i, 1, n) dotn[i] = rd();
	F(i, 1, n-1) dotm[i] = rd();
	F(i, 1, n) F(j, 1, dotn[i]) G[i][j].clear();
	memset(f, 0, sizeof f), memset(a, 0, sizeof a);
	F(i, 1, n-1) {
		F(j, 1, dotm[i]) {
			int u = rd(), v = rd();
			G[i][u].push_back(v);
		}
	}
	F(i, 1, dotn[n]) F(j, 1, dotn[n]) f[n][i][j] = (i == j);
	D(i, n-1, 1) {
		F(j, 1, dotn[i]) {
			for (int v : G[i][j]) {
				F(k, 1, dotn[n]) {
					f[i][j][k] = (f[i][j][k] + f[i+1][v][k]) % mod;
				}
			}
		}
	}
	F(i, 1, dotn[1]) F(j, 1, dotn[n]) a[i][j] = f[1][i][j];
	cout << Solve(dotn[1]) << '\n';
}
int main() {
	int T = rd(); while (T--) RUF();
	return 0;
}
```
