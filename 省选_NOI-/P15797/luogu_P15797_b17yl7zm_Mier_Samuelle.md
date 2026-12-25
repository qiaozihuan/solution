对于所有 $m$，求出最大连通块大小 $\le m$ 的方案数 $\text{ans}_m$，则答案为 $\sum i \cdot (\text{ans}_{i}-\text{ans}_{i-1})$。

观察一下连通块大小是怎么变的。

- 若当前列填第 $0$ 行，则有以下几种情况：

$$\begin{bmatrix} 1 & 0 \\ \red{\bm0} & 1 \\ \red{\bm0} & \red{\bm0} \end{bmatrix} \rightarrow \begin{bmatrix} 1 & 0 & 1 \\ \green{\bm0} & 1 & \green{\bm0} \\ \green{\bm0} & \green{\bm0} & \green{\bm0} \end{bmatrix}$$

$$\begin{bmatrix} \red{\bm0} & \red{\bm0} \\ \red{\bm0} & 1 \\ 1 & 0 \end{bmatrix} \rightarrow \begin{bmatrix} 0 & 0 & 1 \\ 0 & 1 & \green{\bm0} \\ 1 & \green{\bm0} & \green{\bm0} \end{bmatrix}$$

$$\begin{bmatrix} \red{\bm0} \\ \red{\bm0} \\ 1 \end{bmatrix} \rightarrow \begin{bmatrix} \green{\bm0} & 1 \\ \green{\bm0} & \green{\bm0} \\ 1 & \green{\bm0} \end{bmatrix}$$

- 若当前列填第 $1$ 行，则有以下几种情况：

$$\begin{bmatrix} \red{\bm0} \\ \red{\bm0} \\ 1 \end{bmatrix} \rightarrow \begin{bmatrix} \green{\bm0} & \green{\bm0} \\ \green{\bm0} & 1 \\ 1 & 0 \end{bmatrix}$$

$$\begin{bmatrix} 1 \\ \red{\bm0} \\ \red{\bm0} \end{bmatrix} \rightarrow \begin{bmatrix} 1 & 0 \\ \green{\bm0} & 1 \\ \green{\bm0} & \green{\bm0} \end{bmatrix}$$

- 若当前列填第 $2$ 行，则与填第 $0$ 行对称。

不难发现，转移只与前两列的状态相关。进一步地，只需 $?0,?2,01,21$ 四种状态，就能完成转移。

综上，定义 $f_{i,j,0/1/2/3}$ 表示填到第 $i$ 列，连通块大小为 $j$，且前两行状态为 $0/1/2/3$ 的方案数。根据上面列出的几种情况转移即可。复杂度 $O(n^3)$。

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN = 310;
const int MOD = 998244353;
int n;
int f[2 * MAXN][4], g[2 * MAXN][4], ans[2 * MAXN]; //?0, ?2, 01, 21
bool h[MAXN][3];
char a[3][MAXN];
int calc(int m){
	memset(f, 0, sizeof(f));
	f[2][0] = h[1][0];
	f[2][1] = h[1][2];
	f[1][2] = h[1][1];
	for (int i = 2; i <= n; i++){
		for (int j = 1; j <= 2 * n; j++){
			for (int k = 0; k <= 3; k++){
				g[j][k] = f[j][k];
				f[j][k] = 0;
			}
		}
		for (int j = 1; j <= 2 * i && j <= m; j++){
			if (h[i][0]){
				if (j >= 2){
					f[j][0] = (f[j][0] + g[j - 2][1]) % MOD;
				}
				f[j][0] = (f[j][0] + g[j - 2][2]) % MOD;
				f[3][0] = (f[3][0] + g[j][3]) % MOD;
			}
			if (h[i][1]){
				f[j][2] = (f[j][2] + g[j - 1][0]) % MOD;
				f[j][3] = (f[j][3] + g[j - 1][1]) % MOD;
			}
			if (h[i][2]){
				if (j >= 2){
					f[j][1] = (f[j][1] + g[j - 2][0]) % MOD;
				}
				f[3][1] = (f[3][1] + g[j][2]) % MOD;
				f[j][1] = (f[j][1] + g[j - 2][3]) % MOD;
			}
		}
	}
	int res = 0;
	for (int i = 1; i <= m; i++){
		for (int j = 0; j <= 3; j++){
			res = (res + f[i][j]) % MOD;
		}
	}
	return res;
}
void solve(){
	cin >> n;
	for (int i = 0; i <= 2; i++){
		for (int j = 1; j <= n; j++){
			cin >> a[i][j];
		}
	}
	memset(h, false, sizeof(h));
	for (int i = 1; i <= n; i++){
		if (a[0][i] != '0' && a[1][i] != '1' && a[2][i] != '1'){
			h[i][0] = true;
		}
		if (a[0][i] != '1' && a[1][i] != '0' && a[2][i] != '1'){
			h[i][1] = true;
		}
		if (a[0][i] != '1' && a[1][i] != '1' && a[2][i] != '0'){
			h[i][2] = true;
		}
	}
	for (int i = 1; i <= 2 * n; i++){
		ans[i] = calc(i);
	}
	int tot = 0;
	for (int i = 2 * n; i >= 1; i--){
		tot = (tot + (ans[i] - ans[i - 1] + MOD) % MOD * i % MOD) % MOD;
	}
	cout << tot << "\n";
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int c, t;
	cin >> c >> t;
	while (t--){
		solve();
	}
	return 0;
}
```

:::
