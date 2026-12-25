较为经典的想法。

首先显然要 $val_x \gets val_x + 1$，然后求的就是 $\prod \sum_{x \in s_i} val_x$。

感觉乘法很困难，于是考虑转化成组合数问题。问题变成 $x$ 点上有 $val_x$ 个球，你要在每一条重链上选一个球，问方案数之和。这个东西就不受树的结构影响了。

现在思考第二个问题，就是怎么选这个球。经典做法，就是设 $f_{i,j,k}$ 表示前 $i$ 个点，有 $j$ 条重链已经选好球了，有 $k$ 条重链还没选好球的方案数之和。现在加入一个点 $i$，有如下三种情况。

1. 加在一条选好球的重链上。
2. 加在一条没选好球的重链上。
3. 新开一条重链，即会有比 $i$ 更大的点会接在 $fa_i$ 上形成重链。

此时可以 dp。但是还有一个问题，就是我要确保不会出现一个点所有儿子都不是重儿子的情况（就是所有儿子都选择方案 3）。所以我们在加入一个点之后，这个点所在的重链选择之后是否会再加入新点，如果不加入，那么把它从状态中删除，最后的答案就是 $f_{n,0,0}$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 505
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
const int P = 998244353;
int n, a[N], f[N][N], g[N][N];
il void add(int &x, int y){ x = (x + y < P ? x + y : x + y - P); }
signed main(){
	n = rd();
	for (int i = 1; i <= n; i++) a[i] = rd() + 1;
	f[0][1] = 1, f[1][0] = a[1];
	for (int i = 2; i <= n; i++){
		for (int j = 0; j < i; j++) for (int k = 0; j + k < i; k++) g[j][k] = f[j][k], f[j][k] = 0;
		for (int j = 0; j < i; j++) for (int k = 0; j + k < i; k++){
			add(f[j][k + 1], 1ll * g[j][k] * (j + k) % P);
			add(f[j + 1][k], 1ll * g[j][k] * (j + k) % P * a[i] % P);
			add(f[j][k], 1ll * g[j][k] * (j + k) % P * a[i] % P);
			add(f[j][k], 1ll * g[j][k] * (j + k) % P);
			if (j) add(f[j - 1][k], 1ll * g[j][k] * j % P);
			if (k) add(f[j + 1][k - 1], 1ll * g[j][k] * k % P * a[i] % P), add(f[j][k - 1], 1ll * g[j][k] * k % P * a[i] % P);
		}
	}
	printf ("%d\n", f[0][0]);
	return 0;
}

```
