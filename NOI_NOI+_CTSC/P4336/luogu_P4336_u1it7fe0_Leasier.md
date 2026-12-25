Update on 2026.10.19：感谢 [Patric1980](/user/1611277) 提供的 [Hack 数据](https://www.luogu.com.cn/ticket/ACCJ984540)，之前数组开小了。

------

直接让生成树上每条边分别由不同的建筑公司建造较为困难，考虑容斥。

欲求的恰有 $0$ 个建筑公司没有参与边的贡献的方案数，设 $f_i$ 表示至少有 $i$ 个建筑公司没有参与边的贡献的方案数，容斥可见答案为

$$
\sum_{i = 0}^{n - 1} (-1)^i f_i
$$

对于 $f_i$，我们只需枚举满足 $|S| = n - i - 1$ 的子集 $S \subset \{1, \cdots, n\}$，并通过矩阵树定理计算出只包含 $S$ 集合中的建筑公司的边的方案数，然后将方案数求和便可得到 $f_i$。

时间复杂度为 $O(2^n n^3)$。

代码：
```cpp
#include <iostream>
#include <cstring>

using namespace std;

typedef struct Matrix_tag {
	int n;
	int a[17][17];
	Matrix_tag(){
		memset(a, 0, sizeof(a));
	}
} Matrix;

const int mod = 1e9 + 7;
int m[17], u[17][137], v[17][137], val[65536];

int quick_pow(int x, int p){
	int ans = 1;
	while (p){
		if (p & 1) ans = 1ll * ans * x % mod;
		x = 1ll * x * x % mod;
		p >>= 1;
	}
	return ans;
}

int det(Matrix &a){
	int ans = 1;
	for (int i = 1; i < a.n; i++){
		if (a.a[i][i] == 0){
			int t = i;
			for (int j = i + 1; j < a.n; j++){
				if (a.a[j][i] != 0){
					t = j;
					break;
				}
			}
			if (i == t) return 0;
			ans = (mod - ans) % mod;
			swap(a.a[i], a.a[t]);
		}
		int cur_inv = quick_pow(a.a[i][i], mod - 2);
		ans = 1ll * ans * a.a[i][i] % mod;
		for (int j = i + 1; j < a.n; j++){
			int t = 1ll * cur_inv * a.a[j][i] % mod;
			for (int k = i; k < a.n; k++){
				a.a[j][k] = (a.a[j][k] - 1ll * t * a.a[i][k] % mod + mod) % mod;
			}
		}
	}
	return ans;
}

int main(){
	int n, ans = 0;
	cin >> n;
	for (int i = 1; i < n; i++){
		cin >> m[i];
		for (int j = 1; j <= m[i]; j++){
			cin >> u[i][j] >> v[i][j];
			u[i][j]--;
			v[i][j]--;
		}
	}
	for (int i = 0; i < (1 << (n - 1)); i++){
		Matrix a;
		a.n = n;
		for (int j = 1; j < n; j++){
			if (i >> (j - 1) & 1){
				for (int x = 1; x <= m[j]; x++){
					a.a[u[j][x]][u[j][x]]++;
					a.a[v[j][x]][v[j][x]]++;
					a.a[u[j][x]][v[j][x]]--;
					a.a[v[j][x]][u[j][x]]--;
				}
			}
		}
		for (int j = 0; j < n; j++){
			for (int x = 0; x < n; x++){
				if (a.a[j][x] < 0) a.a[j][x] += mod;
			}
		}
		val[i] = det(a);
	}
	for (int i = 0; i < n; i++){
		int sum = 0;
		for (int j = 0; j < (1 << (n - 1)); j++){
			if (__builtin_popcount(j) == n - i - 1) sum = (sum + val[j]) % mod;
		}
		if (i % 2 == 0){
			ans = (ans + sum) % mod;
		} else {
			ans = (ans - sum + mod) % mod;
		}
	}
	cout << ans;
	return 0;
}
```
