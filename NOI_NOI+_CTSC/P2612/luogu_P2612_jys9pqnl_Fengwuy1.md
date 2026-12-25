神人题。

题意题目已经说的很清楚了，这里不做赘述。

先看一下此题的弱化版：
[弱化版](https://www.luogu.com.cn/problem/P9197)

对于弱化版，我们利用一个经典 trick **连续段 dp** 来解决。

简而言之，连续段 dp 是一种维护**块数**的 dp。

我们把 $(i,a_i)$ 在坐标系上描一下：

![](https://cdn.luogu.com.cn/upload/image_hosting/fi05afqa.png)

发现就是相邻的点的纵坐标的距离。
我们考虑**从大到小**加入 $a_i$，并考虑用一条类似扫描线的东西（图中红色线）去扫。

![](https://cdn.luogu.com.cn/upload/image_hosting/j92qxe58.png)

如图，我们发现向下扫的时候，一般地，绝对值和的贡献会增加 $2\times(a_i-a_{i+1})\times T$，其中 $T$ 为它有多少段，图中就有 $2$ 段。特殊地，如果有那么一个点是开头或者结尾（图中绿色部分）。那么就要减 $1$ 个 $a_i-a_{i+1}$ 的贡献。

所以我们可以定义 $f_{i,j,k,p,q}$，表示，前 $i$ 个值，形成 $j$ 个段，绝对值的和为 $k$，是否有开头或结尾。

然后状态转移如下：
:::info[状态转移]
```cpp
//新建段
int w = a[i + 1] - a[i];
upd(f[i + 1][j + 1][k + 2 * j * w][0][0], f[i][j][k][0][0] * (j + 1));
upd(f[i + 1][j + 1][k + (2 * j - 1) * w][1][0], f[i][j][k][1][0]*j);
upd(f[i + 1][j + 1][k + (2 * j - 1) * w][0][1], f[i][j][k][0][1]*j);
upd(f[i + 1][j + 1][k + (2 * j - 2) * w][1][1], f[i][j][k][1][1] * (j - 1));
//段增加
upd(f[i + 1][j][k + 2 * j*w][0][0], f[i][j][k][0][0] * 2 * j);
upd(f[i + 1][j][k + (2 * j - 1)*w][1][0], f[i][j][k][1][0] * (2 * j - 1));
upd(f[i + 1][j][k + (2 * j - 1)*w][0][1], f[i][j][k][0][1] * (2 * j - 1));
upd(f[i + 1][j][k + (2 * j - 2)*w][1][1], f[i][j][k][1][1] * (2 * j - 2));
//合并段
upd(f[i + 1][j - 1][k + 2 * j*w][0][0], f[i][j][k][0][0] * (j - 1));
upd(f[i + 1][j - 1][k + (2 * j - 1)*w][0][1], f[i][j][k][0][1] * (j - 1));
upd(f[i + 1][j - 1][k + (2 * j - 1)*w][1][0], f[i][j][k][1][0] * (j - 1));
upd(f[i + 1][j - 1][k + (2 * j - 2)*w][1][1], f[i][j][k][1][1] * (j - 1));
//新建开头结尾段
upd(f[i + 1][j + 1][k + 2 * j*w][1][0], f[i][j][k][0][0]);
upd(f[i + 1][j + 1][k + (2 * j - 1)*w][1][1], f[i][j][k][0][1]);
upd(f[i + 1][j + 1][k + 2 * j*w][0][1], f[i][j][k][0][0]);
upd(f[i + 1][j + 1][k + (2 * j - 1)*w][1][1], f[i][j][k][1][0]);
//开头段结尾段增加
upd(f[i + 1][j][k + 2 * j*w][1][0], f[i][j][k][0][0] );
upd(f[i + 1][j][k + (2 * j - 1)*w][1][1], f[i][j][k][0][1] );
upd(f[i + 1][j][k + 2 * j*w][0][1], f[i][j][k][0][0] );
upd(f[i + 1][j][k + (2 * j - 1)*w][1][1], f[i][j][k][1][0]);
```
:::
然后答案
$$
ans=\sum_{i=0}^{l} f_{n,1,i,1,1}
$$
::::info[弱化版代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 105;
const int M = 4000;
const int mod = 1e9+7;
int f[N][N][M][2][2];
int n, l, a[N];
void upd(int &x, int y) {
	x = (x % mod + y % mod) % mod;
}
int ans;
signed main() {
	ios::sync_with_stdio(0);
	cin >> n >> l;
	for (int i = 1; i <= n; i++)
		cin >> a[i];
	if (n == 1) {
		cout << 1 << endl;
		return 0;
	}
	f[1][1][0][0][0] = f[1][1][0][0][1] = f[1][1][0][1][0] = f[1][1][0][1][1] = 1;
	sort(a + 1, a + n + 1);
	for (int i = 1; i < n; i++) {
		for (int j = 1; j <= i; j++) {
			for (int k = 0; k <= l; k++) {
				int w = a[i + 1] - a[i];
				upd(f[i + 1][j + 1][k + 2 * j * w][0][0], f[i][j][k][0][0] * (j + 1));
				upd(f[i + 1][j + 1][k + (2 * j - 1) * w][1][0], f[i][j][k][1][0]*j);
				upd(f[i + 1][j + 1][k + (2 * j - 1) * w][0][1], f[i][j][k][0][1]*j);
				upd(f[i + 1][j + 1][k + (2 * j - 2) * w][1][1], f[i][j][k][1][1] * (j - 1));

				upd(f[i + 1][j][k + 2 * j*w][0][0], f[i][j][k][0][0] * 2 * j);
				upd(f[i + 1][j][k + (2 * j - 1)*w][1][0], f[i][j][k][1][0] * (2 * j - 1));
				upd(f[i + 1][j][k + (2 * j - 1)*w][0][1], f[i][j][k][0][1] * (2 * j - 1));
				upd(f[i + 1][j][k + (2 * j - 2)*w][1][1], f[i][j][k][1][1] * (2 * j - 2));

				upd(f[i + 1][j - 1][k + 2 * j*w][0][0], f[i][j][k][0][0] * (j - 1));
				upd(f[i + 1][j - 1][k + (2 * j - 1)*w][0][1], f[i][j][k][0][1] * (j - 1));
				upd(f[i + 1][j - 1][k + (2 * j - 1)*w][1][0], f[i][j][k][1][0] * (j - 1));
				upd(f[i + 1][j - 1][k + (2 * j - 2)*w][1][1], f[i][j][k][1][1] * (j - 1));

				upd(f[i + 1][j + 1][k + 2 * j*w][1][0], f[i][j][k][0][0]);
				upd(f[i + 1][j + 1][k + (2 * j - 1)*w][1][1], f[i][j][k][0][1]);
				upd(f[i + 1][j + 1][k + 2 * j*w][0][1], f[i][j][k][0][0]);
				upd(f[i + 1][j + 1][k + (2 * j - 1)*w][1][1], f[i][j][k][1][0]);

				upd(f[i + 1][j][k + 2 * j*w][1][0], f[i][j][k][0][0] );
				upd(f[i + 1][j][k + (2 * j - 1)*w][1][1], f[i][j][k][0][1] );
				upd(f[i + 1][j][k + 2 * j*w][0][1], f[i][j][k][0][0] );
				upd(f[i + 1][j][k + (2 * j - 1)*w][1][1], f[i][j][k][1][0]);
			}
		}
	}
	for (int i = 0; i <= l; i++) {
		upd(ans, f[n][1][i][1][1]);
	}
	cout << ans << "\n";
	return 0;
}
```
::::

对于此题，基本上差不多，只不过 $a_i$ 是一个排列，然后求的是**概率**。处理一下 $k$ 位，直接把上个题的取模直接改为除以 $i+1$ 就能过了。
:::info[代码1]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 105;
const int M = 5000;
const int mod = 1e9+7;
double f[N][N][M][2][2];
int n, l, a[N];
int k;
void upd(double &x, double y, double t) {
	x = x + (y / t);
}
double ans;
signed main() {
	ios::sync_with_stdio(0);
	cin >> n >> l >> k;
	for (int i = 1; i <= n; i++)
		a[i] = i;
	f[1][1][0][0][0] = f[1][1][0][0][1] = f[1][1][0][1][0] = f[1][1][0][1][1] = 1;
	sort(a + 1, a + n + 1);
	for (int i = 1; i < n; i++) {
		for (int j = 1; j <= i; j++) {
			for (int k = 0; k <= i * i; k++) {
				int w = a[i + 1] - a[i];
				upd(f[i + 1][j + 1][k + 2 * j * w][0][0], f[i][j][k][0][0] * (j + 1), i + 1);
				upd(f[i + 1][j + 1][k + (2 * j - 1) * w][1][0], f[i][j][k][1][0]*j, i + 1);
				upd(f[i + 1][j + 1][k + (2 * j - 1) * w][0][1], f[i][j][k][0][1]*j, i + 1);
				upd(f[i + 1][j + 1][k + (2 * j - 2) * w][1][1], f[i][j][k][1][1] * (j - 1), i + 1);

				upd(f[i + 1][j][k + 2 * j*w][0][0], f[i][j][k][0][0] * 2 * j, i + 1);
				upd(f[i + 1][j][k + (2 * j - 1)*w][1][0], f[i][j][k][1][0] * (2 * j - 1), i + 1);
				upd(f[i + 1][j][k + (2 * j - 1)*w][0][1], f[i][j][k][0][1] * (2 * j - 1), i + 1);
				upd(f[i + 1][j][k + (2 * j - 2)*w][1][1], f[i][j][k][1][1] * (2 * j - 2), i + 1);

				upd(f[i + 1][j - 1][k + 2 * j*w][0][0], f[i][j][k][0][0] * (j - 1), i + 1);
				upd(f[i + 1][j - 1][k + (2 * j - 1)*w][0][1], f[i][j][k][0][1] * (j - 1), i + 1);
				upd(f[i + 1][j - 1][k + (2 * j - 1)*w][1][0], f[i][j][k][1][0] * (j - 1), i + 1);
				upd(f[i + 1][j - 1][k + (2 * j - 2)*w][1][1], f[i][j][k][1][1] * (j - 1), i + 1);

				upd(f[i + 1][j + 1][k + 2 * j*w][1][0], f[i][j][k][0][0], i + 1);
				upd(f[i + 1][j + 1][k + (2 * j - 1)*w][1][1], f[i][j][k][0][1], i + 1);
				upd(f[i + 1][j + 1][k + 2 * j*w][0][1], f[i][j][k][0][0], i + 1);
				upd(f[i + 1][j + 1][k + (2 * j - 1)*w][1][1], f[i][j][k][1][0], i + 1);

				upd(f[i + 1][j][k + 2 * j*w][1][0], f[i][j][k][0][0], i + 1);
				upd(f[i + 1][j][k + (2 * j - 1)*w][1][1], f[i][j][k][0][1], i + 1);
				upd(f[i + 1][j][k + 2 * j*w][0][1], f[i][j][k][0][0], i + 1);
				upd(f[i + 1][j][k + (2 * j - 1)*w][1][1], f[i][j][k][1][0], i + 1);
			}
		}
	}
	for (int i = l; i <= n * n; i++) {
		ans += f[n][1][i][1][1];
	}
	if (ans + 1e-14 >= 1) {
		cout << "1.";
		for (int i = 1; i <= k; i++)
			cout << "0";
		return 0;
	}
	cout << "0.";
	ans *= 10;
	for (int i = 1 ; i <= k ; ++i) {
		cout << (int)(ans + (k == i) * 0.5);
		ans = (ans - (int)ans) * 10;
	}
	return 0;
}
```
::::
![](https://cdn.luogu.com.cn/upload/image_hosting/5wd8dmfb.png)

吗？

我们发现这样做空间太大会炸。

注意到，我们的转移只由上一层转来。

所以开一个 $ g $ 数组滚动一下。
::::info[代码2]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 105;
const int M = N*N;
const int mod = 1e9+7;
double f[N][M][2][2], g[N][M][2][2];
int n, l, a[N];
int k;
void upd(double &x, double y, double t) {
	x = x + (y / t);
}
double ans;
signed main() {
	ios::sync_with_stdio(0);
	cin >> n >> l >> k;
	for (int i = 1; i <= n; i++)
		a[i] = i;
	f[1][0][0][0] = f[1][0][0][1] = f[1][0][1][0] = f[1][0][1][1] = 1;
	sort(a + 1, a + n + 1);
	for (int i = 1; i < n; i++) {
		for (int j = 1; j <= i; j++) {
			for (int k = 0; k <= i * i; k++) {
				g[j][k][1][0] = f[j][k][1][0];
				g[j][k][1][1] = f[j][k][1][1];
				g[j][k][0][1] = f[j][k][0][1];
				g[j][k][0][0] = f[j][k][0][0];
				f[j][k][1][0] = f[j][k][0][0] = f[j][k][0][1] = f[j][k][1][1] = 0.0;
			}
		}
		for (int j = 1; j <= i; j++) {
			for (int k = 0; k <= i * i; k++) {
				int w = a[i + 1] - a[i];
				upd(f[j + 1][k + 2 * j * w][0][0], g[j][k][0][0] * (j + 1), i + 1);
				upd(f[j + 1][k + (2 * j - 1) * w][1][0], g[j][k][1][0]*j, i + 1);
				upd(f[j + 1][k + (2 * j - 1) * w][0][1], g[j][k][0][1]*j, i + 1);
				upd(f[j + 1][k + (2 * j - 2) * w][1][1], g[j][k][1][1] * (j - 1), i + 1);

				upd(f[j][k + 2 * j*w][0][0], g[j][k][0][0] * 2 * j, i + 1);
				upd(f[j][k + (2 * j - 1)*w][1][0], g[j][k][1][0] * (2 * j - 1), i + 1);
				upd(f[j][k + (2 * j - 1)*w][0][1], g[j][k][0][1] * (2 * j - 1), i + 1);
				upd(f[j][k + (2 * j - 2)*w][1][1], g[j][k][1][1] * (2 * j - 2), i + 1);

				upd(f[j - 1][k + 2 * j*w][0][0], g[j][k][0][0] * (j - 1), i + 1);
				upd(f[j - 1][k + (2 * j - 1)*w][0][1], g[j][k][0][1] * (j - 1), i + 1);
				upd(f[j - 1][k + (2 * j - 1)*w][1][0], g[j][k][1][0] * (j - 1), i + 1);
				upd(f[j - 1][k + (2 * j - 2)*w][1][1], g[j][k][1][1] * (j - 1), i + 1);

				upd(f[j + 1][k + 2 * j*w][1][0], g[j][k][0][0], i + 1);
				upd(f[j + 1][k + (2 * j - 1)*w][1][1], g[j][k][0][1], i + 1);
				upd(f[j + 1][k + 2 * j*w][0][1], g[j][k][0][0], i + 1);
				upd(f[j + 1][k + (2 * j - 1)*w][1][1], g[j][k][1][0], i + 1);

				upd(f[j][k + 2 * j*w][1][0], g[j][k][0][0], i + 1);
				upd(f[j][k + (2 * j - 1)*w][1][1], g[j][k][0][1], i + 1);
				upd(f[j][k + 2 * j*w][0][1], g[j][k][0][0], i + 1);
				upd(f[j][k + (2 * j - 1)*w][1][1], g[j][k][1][0], i + 1);
			}
		}
	}
	for (int i = l; i <= n * n; i++) {
		ans += f[1][i][1][1];
	}
	if (ans + 1e-14 >= 1) {
		cout << "1.";
		for (int i = 1; i <= k; i++)
			cout << "0";
		return 0;
	}
	cout << "0.";
	ans *= 10;
	for (int i = 1 ; i <= k ; ++i) {
		cout << (int)(ans + (k == i) * 0.5);
		ans = (ans - (int)ans) * 10;
	}
	return 0;
}
```
::::
![](https://cdn.luogu.com.cn/upload/image_hosting/uocnlva7.png)

好的~~没过~~，我们现在到了这个题最反人类的一点。这个题卡精度。
由于不想写高精度，我们使用 $float128$ 这个类型，但是它太慢了。

我们考虑对 $k$ 分治，具体而言：

当 $k \le 8$ 时，跑 $double$。

当 $k>8$ 时，跑 $float128$。

::::success[简化后的 AC 代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 110;
const int M = N*N;
int n, l, k;
void upd(double &x, double y, double t) {
	x = x + (y / t);
}
void upd2(__float128 &x, __float128 y, __float128 t) {
	x = x + (y / t);
}
double f[N][M][2][2], g[N][M][2][2], ans;
void f1() {
	f[1][0][0][0] = f[1][0][0][1] = f[1][0][1][0] = f[1][0][1][1] = 1;
	for (int i = 1; i < n; i++) {
		for (int j = 1; j <= i; j++) {
			for (int k = 0; k <= i * i; k++) {
				g[j][k][1][0] = f[j][k][1][0];
				g[j][k][1][1] = f[j][k][1][1];
				g[j][k][0][1] = f[j][k][0][1];
				g[j][k][0][0] = f[j][k][0][0];
				f[j][k][1][0] = f[j][k][0][0] = f[j][k][0][1] = f[j][k][1][1] = 0.0;
			}
		}
		for (int j = 1; j <= i; j++) {
			for (int k = 0; k <= i * i; k++) {
				upd(f[j + 1][k + 2 * j][0][0], g[j][k][0][0] * (j + 1), i + 1);
				upd(f[j + 1][k + (2 * j - 1)][1][0], g[j][k][1][0]*j, i + 1);
				upd(f[j + 1][k + (2 * j - 1)][0][1], g[j][k][0][1]*j, i + 1);
				upd(f[j + 1][k + (2 * j - 2)][1][1], g[j][k][1][1] * (j - 1), i + 1);

				upd(f[j][k + 2 * j][0][0], g[j][k][0][0] * 2 * j, i + 1);
				upd(f[j][k + (2 * j - 1)][1][0], g[j][k][1][0] * (2 * j - 1), i + 1);
				upd(f[j][k + (2 * j - 1)][0][1], g[j][k][0][1] * (2 * j - 1), i + 1);
				upd(f[j][k + (2 * j - 2)][1][1], g[j][k][1][1] * (2 * j - 2), i + 1);

				upd(f[j - 1][k + 2 * j][0][0], g[j][k][0][0] * (j - 1), i + 1);
				upd(f[j - 1][k + (2 * j - 1)][0][1], g[j][k][0][1] * (j - 1), i + 1);
				upd(f[j - 1][k + (2 * j - 1)][1][0], g[j][k][1][0] * (j - 1), i + 1);
				upd(f[j - 1][k + (2 * j - 2)][1][1], g[j][k][1][1] * (j - 1), i + 1);

				upd(f[j + 1][k + 2 * j][1][0], g[j][k][0][0], i + 1);
				upd(f[j + 1][k + (2 * j - 1)][1][1], g[j][k][0][1], i + 1);
				upd(f[j + 1][k + 2 * j][0][1], g[j][k][0][0], i + 1);
				upd(f[j + 1][k + (2 * j - 1)][1][1], g[j][k][1][0], i + 1);

				upd(f[j][k + 2 * j][1][0], g[j][k][0][0], i + 1);
				upd(f[j][k + (2 * j - 1)][1][1], g[j][k][0][1], i + 1);
				upd(f[j][k + 2 * j][0][1], g[j][k][0][0], i + 1);
				upd(f[j][k + (2 * j - 1)][1][1], g[j][k][1][0], i + 1);
			}
		}
	}
	for (int i = l; i <= n * n; i++) {
		ans += f[1][i][1][1];
	}
	if (ans + 1e-14 >= 1) {
		cout << "1." ;
		for (int i = 1; i <= k; i++) {
			cout << "0";
		}
		cout << "\n";
		return ;
	}
	cout << "0.";
	ans *= 10;
	for (int i = 1 ; i <= k ; ++i) {
		cout << (int)(ans + (k == i) * 0.5);
		ans = (ans - (int)ans) * 10;
	}
}
__float128 f2[N][M][2][2], g2[N][M][2][2], ans2;
void g1() { /*请输入文本*/

	f2[1][0][0][0] = f2[1][0][0][1] = f2[1][0][1][0] = f2[1][0][1][1] = 1;
	for (int i = 1; i < n; i++) {
		for (int j = 1; j <= i; j++) {
			for (int k = 0; k <= i * i; k++) {
				g2[j][k][1][0] = f2[j][k][1][0];
				g2[j][k][1][1] = f2[j][k][1][1];
				g2[j][k][0][1] = f2[j][k][0][1];
				g2[j][k][0][0] = f2[j][k][0][0];
				f2[j][k][1][0] = f2[j][k][0][0] = f2[j][k][0][1] = f2[j][k][1][1] = 0.0;
			}
		}
		for (int j = 1; j <= i; j++) {
			for (int k = 0; k <= i * i; k++) {
				upd2(f2[j + 1][k + 2 * j][0][0], g2[j][k][0][0] * (j + 1), i + 1);
				upd2(f2[j + 1][k + (2 * j - 1)][1][0], g2[j][k][1][0]*j, i + 1);
				upd2(f2[j + 1][k + (2 * j - 1)][0][1], g2[j][k][0][1]*j, i + 1);
				upd2(f2[j + 1][k + (2 * j - 2)][1][1], g2[j][k][1][1] * (j - 1), i + 1);

				upd2(f2[j][k + 2 * j][0][0], g2[j][k][0][0] * 2 * j, i + 1);
				upd2(f2[j][k + (2 * j - 1)][1][0], g2[j][k][1][0] * (2 * j - 1), i + 1);
				upd2(f2[j][k + (2 * j - 1)][0][1], g2[j][k][0][1] * (2 * j - 1), i + 1);
				upd2(f2[j][k + (2 * j - 2)][1][1], g2[j][k][1][1] * (2 * j - 2), i + 1);

				upd2(f2[j - 1][k + 2 * j][0][0], g2[j][k][0][0] * (j - 1), i + 1);
				upd2(f2[j - 1][k + (2 * j - 1)][0][1], g2[j][k][0][1] * (j - 1), i + 1);
				upd2(f2[j - 1][k + (2 * j - 1)][1][0], g2[j][k][1][0] * (j - 1), i + 1);
				upd2(f2[j - 1][k + (2 * j - 2)][1][1], g2[j][k][1][1] * (j - 1), i + 1);

				upd2(f2[j + 1][k + 2 * j][1][0], g2[j][k][0][0], i + 1);
				upd2(f2[j + 1][k + (2 * j - 1)][1][1], g2[j][k][0][1], i + 1);
				upd2(f2[j + 1][k + 2 * j][0][1], g2[j][k][0][0], i + 1);
				upd2(f2[j + 1][k + (2 * j - 1)][1][1], g2[j][k][1][0], i + 1);

				upd2(f2[j][k + 2 * j][1][0], g2[j][k][0][0], i + 1);
				upd2(f2[j][k + (2 * j - 1)][1][1], g2[j][k][0][1], i + 1);
				upd2(f2[j][k + 2 * j][0][1], g2[j][k][0][0], i + 1);
				upd2(f2[j][k + (2 * j - 1)][1][1], g2[j][k][1][0], i + 1);
			}
		}
	}
	for (int i = l; i <= n * n; i++) {
		ans2 += f2[1][i][1][1];
	}
	if (ans2 + 1e-14 >= 1) {
		cout << "1." ;
		for (int i = 1; i <= k; i++) {
			cout << "0";
		}
		cout << "\n";
		return ;
	}
	cout << "0.";
	ans2 *= 10;
	for (int i = 1 ; i <= k ; ++i) {
		cout << (int)(ans2 + (k == i) * 0.5);
		ans2 = (ans2 - (int)ans2) * 10;
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(0);
	cin >> n >> l >> k;
	if (k <= 8)f1();
	else g1();
	return 0;
}
```
::::
