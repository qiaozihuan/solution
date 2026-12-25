### 7pts 做法

首先，任选一个数字加 $2$ 的操作没有任何限制，所以我们的目标就变为让所有数字奇偶性相同即可，于是我们可以遍历每一个位置是奇数还是偶数，最后再乘上奇数的全排列和偶数的全排列即可，由于 $n \le 12$，分别对每一个 $n$ 求一遍即可，时间复杂度 $\mathcal{O}(n^2n!)$。

### 35pts 做法

打表找规律后，我们可以发现，形如 `1000...0001` 的结构，假设 $0$ 的个数为 $k$，那么就需要 $k+1$ 次操作才能全部变成 $0$，$0$ 变为 $1$ 同理，所以我们可以设 $f_{i,j}$ 表示剩余 $i$ 个要变的数字，剩余 $j$ 个不需要变得数字，需要的操作次数和，然后设 $g_{i,j}$ 为它的方案数，然后 DP：

- $g_{i,j}=g_{i,j-1}+ \sum^{j}_{k=0}g_{i-2,j-k}$
- $f_{i,j}=f_{i,j-1}+ \sum^{j}_{k=0}f_{i-2,j-k}+(k+1) \times g_{i-2,j-k}$

暴力时间复杂度 $\mathcal{O}(n^3)$。

:::success[参考代码（记忆化搜索写法）]
```cpp
#include<iostream>
#include<map>

using namespace std;
typedef long long ll;

const int N = 5e3 + 10, V = 5e3;
int t, p, n, jc[N], f[N][N], g[N][N], ans;
bool vis[N][N];

void dfs(int x1, int x2){
	if(vis[x1][x2]) return;
	vis[x1][x2] = 1;
	if(x1){
		for(int i = 0; i <= x2; i++){
			dfs(x1-2, x2-i);
			g[x1][x2] = (g[x1][x2] + g[x1-2][x2-i]) % p;
			f[x1][x2] = (f[x1][x2] + f[x1-2][x2-i] + (ll)(i+1) * g[x1-2][x2-i] % p) % p;
		}
	}
	if(x2){
		dfs(x1, x2-1);
		g[x1][x2] = (g[x1][x2] + g[x1][x2-1]) % p;
		f[x1][x2] = (f[x1][x2] + f[x1][x2-1]) % p;
	}
}

int main(){
	cin >> t >> p;
	jc[0] = 1;
	for(int i = 1; i <= V; i++) jc[i] = (ll)jc[i-1] * i % p;
	vis[0][0] = g[0][0] = 1;
	while(t--){
		cin >> n; ans = 0;
		int x1 = (n>>1), x2 = (n>>1)+1;
		if(x1&1) swap(x1, x2);
		dfs(x1, x2);
		ans = (ll)f[x1][x2] * jc[x1] % p * jc[x2] % p;
		cout << ans << '\n';
	}
	return 0;
}
```
:::

### 66pts 做法

~~赛时止步于此。~~

直接用前缀和优化上述式子，可以自己推一下为什么可以这样。

:::success[参考代码]
```cpp
#include<iostream>
#include<map>

using namespace std;
typedef long long ll;

const int N = 5e3 + 10, V = 5e3;
int t, p, n, jc[N], f[N][N], g[N][N], c1, c2, c3, ans;

int main(){
	cin >> t >> p;
	jc[0] = 1;
	for(int i = 1; i <= V; i++) jc[i] = (ll)jc[i-1] * i % p;
	g[0][0] = 1;
	for(int i = 0; i <= V; i++){
		c1 = c2 = c3 = 0;
		for(int j = 0; j <= V; j++){
			if(i){
				c1 = (c1 + g[i-1][j]) % p;
				c2 = (c2 + f[i-1][j]) % p;
				c3 = (c3 + c1) % p;
				g[i][j] = (g[i][j] + c1) % p;
				f[i][j] = ((ll)f[i][j] + c2 + c3) % p;
			}
			if(j){
				g[i][j] = (g[i][j] + g[i][j-1]) % p;
				f[i][j] = (f[i][j] + f[i][j-1]) % p;
			}
		}
	}
	while(t--){
		cin >> n; ans = 0;
		int x1 = (n>>1), x2 = (n>>1)+1;
		if(x1&1) swap(x1, x2);
		ans = (ll)f[x1/2][x2] * jc[x1] % p * jc[x2] % p;
		cout << ans << '\n';
	}
	return 0;
}
```
:::

### 100pts 做法

需要靠强大的观察力观察到：


- $g_{i,j}=\binom{j+2i}{2i}$
- $f_{i,j}=i \times \binom{j+2i+1}{2i+1}$

数学归纳法容易证明，于是直接输出式子即可。

:::success[参考代码]
```cpp
#include<iostream>
#include<map>

using namespace std;
typedef long long ll;

const int N = 1e7 + 10, V = 1e7;
int t, p, n, jc[N], fjc[N], c1, c2, c3, ans;

int qpow(int x, int y){
	int res = 1;
	while(y){
		if(y&1) res = (ll)res * x % p;
		y >>= 1;
		x = (ll)x * x % p;
	}
	return res;
}

int main(){
	cin >> t >> p;
	jc[0] = 1;
	for(int i = 1; i <= V; i++) jc[i] = (ll)jc[i-1] * i % p;
	fjc[V] = qpow(jc[V], p-2);
	for(int i = V-1; i >= 0; i--) fjc[i] = (ll)fjc[i+1] * (i+1) % p;
	while(t--){
		cin >> n; ans = 0;
		int x1 = (n>>1), x2 = (n>>1)+1;
		if(x1&1) swap(x1, x2); x1 /= 2;
		ans = (ll)x1 * jc[2*x1+x2+1] % p * fjc[2*x1+1] % p * fjc[x2] % p * jc[2*x1] % p * jc[x2] % p;
		cout << ans << '\n';
	}
	return 0;
}
```
:::
