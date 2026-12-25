从小数据考虑，考虑第四个点的合法范围如下图阴影部分，其中红点为前三个点。

![](https://cdn.luogu.com.cn/upload/image_hosting/dz9sso3p.png)

如果选择了中间部分，我们发先第五个点的合法范围不会发生变化；如果选择了小三角形外的部分，那么第五个点的合法范围就会变化为下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/5pw7e92n.png)



观察上面两张图，我们发现如果要知道下一个点的合法范围的话，不需要知道当前已选的所有点，只需要知道**最外面围成三角形的三个点**的坐标就可以了，这个三角形会在每次选了一个当前没被包含的点时扩张。

考虑将外围三角形设在 DP 状态里，通过转移来扩张。设 $f_{i,j,k}$ 为当前外围的三个点为 $i,j,k$，有多少种合法的选**当前没有被包围的点**的顺序。至于已经被包围的点的方案数，每一次扩张时就乘上将所有**新包含**的点插入到未来的任意时刻的方案数即可。枚举下一次扩张的合法点转移。

取答案就枚举 $x,y,z$ 作为 $p_1,p_2,p_3$，贡献即为 $f_{x,y,z}$ 乘上被一开始就包含的点在后面随意插入的方案数。

实现上，DP 顺序不好确定，可以记忆化搜索。判断一个点是否被包含等价于判断三个分出来的三角形面积相加是否等于原三角形的面积。同时扩张的点是否合法也可以用包含来判。

转移和实现细节可能说得不太清楚，可以结合代码理解。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
ll n;
const ll P = 1e9 + 7, N = 40 + 5;
ll px[N], py[N];
ll f[N][N][N];
ll g[N][N][N];
ll gtc[N][N];
ll fct[N];
ll mj(ll k1, ll k2, ll k3) {//求面积
	return abs(px[k1] * py[k2] + px[k2] * py[k3] + px[k3] * py[k1] - py[k1] * px[k2] - py[k2] * px[k3] - py[k3] * px[k1]);
}
bool bh(ll x, ll y, ll z, ll w) {//是否被包含
	return mj(x, y, w) + mj(x, z, w) + mj(y, z, w) == mj(x, y, z);
}
void dp(ll x, ll y, ll z) {
	f[x][y][z] = 0;
	ll tr = 0;
	for (ll i = 1; i <= n; i ++) {
		if (i == x || i == y || i == z) continue;
		if (!bh(x, y, z, i)) {
			tr ++;
			if (bh(x, y, i, z)) {
				ll m1 = min(x, min(y, i)), m3 = max(x, max(y, i));
				ll m2 = x + y + i - m1 - m3;
				if (f[m1][m2][m3] == -1) dp(m1, m2, m3);
				(f[x][y][z] += f[m1][m2][m3] * gtc[n - 4 - g[x][y][z]][g[m1][m2][m3] - g[x][y][z] - 1] % P * fct[g[m1][m2][m3] - g[x][y][z] - 1] % P) %= P;
			}
			if (bh(x, z, i, y)) {
				ll m1 = min(x, min(z, i)), m3 = max(x, max(z, i));
				ll m2 = x + z + i - m1 - m3;
				if (f[m1][m2][m3] == -1) dp(m1, m2, m3);
				(f[x][y][z] += f[m1][m2][m3] * gtc[n - 4 - g[x][y][z]][g[m1][m2][m3] - g[x][y][z] - 1] % P * fct[g[m1][m2][m3] - g[x][y][z] - 1] % P) %= P;
			}
			if (bh(y, z, i, x)) {
				ll m1 = min(y, min(z, i)), m3 = max(y, max(z, i));
				ll m2 = y + z + i - m1 - m3;
				if (f[m1][m2][m3] == -1) dp(m1, m2, m3);
				(f[x][y][z] += f[m1][m2][m3] * gtc[n - 4 - g[x][y][z]][g[m1][m2][m3] - g[x][y][z] - 1] % P * fct[g[m1][m2][m3] - g[x][y][z] - 1] % P) %= P;
			}
		}
	}
	if (tr == 0) f[x][y][z] = 1;
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	fct[0] = 1;
	for (ll i = 1; i <= n; i ++) fct[i] = fct[i - 1] * i % P;
	gtc[0][0] = 1;
	for (ll i = 1; i <= n; i ++) {
		gtc[i][0] = 1;
		for (ll j = 1; j <= i; j ++) gtc[i][j] = (gtc[i - 1][j] + gtc[i - 1][j - 1]) % P;
	}
	for (ll i = 1; i <= n; i ++) cin >> px[i] >> py[i];
	memset(f, -1, sizeof(f));
	ll ans = 0;
	for (ll i = 1; i <= n; i ++) {
		for (ll j = i + 1; j <= n; j ++) {
			for (ll k = j + 1; k <= n; k ++) {
				for (ll w = 1; w <= n; w ++) {
					if (w == i || w == j || w == k) continue;
					g[i][j][k] += bh(i, j, k, w);
				}
			}}}
	for (ll i = 1; i <= n; i ++) {
		for (ll j = i + 1; j <= n; j ++) {
			for (ll k = j + 1; k <= n; k ++) {
				if (f[i][j][k] == -1) {
					dp(i, j, k);
				}
				(ans += f[i][j][k] * 6 % P * gtc[n - 3][g[i][j][k]] % P * fct[g[i][j][k]] % P) %= P;
			}
		}
	}
	cout << ans << "\n";
	return 0;
}
```
