## P6551 [COCI 2010/2011 #2] CRNI
发现自己代码和 dalao 们比短一点，必须展示。

题目要我们求不重叠的大小大于一的黑色矩形个数。首先我们要定义一种计数方法，使得统计能**不重不漏**，这也是计数类问题的关键所在。

我们用左上角坐标和右上角坐标 [$(x_0,y_0)$,$(x_1,y_1)$] 表示矩形，让我们枚举矩形的右下角 $(x,y)$，然后统计与 [$(1,1)$,$(x,y)$] 不重叠的矩形个数，再将以 $(x,y)$ 为右下角的矩形个数与其相乘，就是该点的贡献，这样的好处是每个矩形对都是合法的，即不重叠。

不过，这个计数方法并不能做到**不重不漏**，看看这个例子：

```
3
BBC
BBC
CCB
```
当我们枚举到 $(2,3)$ 时，[$(3,1)$,$(3,1)$] 被计入答案；枚举到 $(3,2)$ 时，[$(1,3)$,$(2,3)$] 被计入答案，但这实际上是一种答案。

把玩一下我们会发现，对于上述做法，两个矩形     [$(x_0,y_0)$,$(x_1,y_1)$]，[$(x_0',y_0')$,$(x_1',y_1')$] 会被重复计数，当且仅当 $x_0'<x_1, y_1'<y_0$ 时成立。我们统计出这些矩形对然后在答案中减去即可。如何统计？我们枚举矩阵右下角 $(x,y)$，减去 [$(x+1,y-1)$,$(n,y-1)$] 内的矩形数即可。

---

接下来，我们的问题简化成了统计以某个点为边界的矩阵个数，接下来以统计右下角在 $(x,y)$ 上的矩形个数。给个题中的图吧。

![样例](https://cdn.luogu.com.cn/upload/image_hosting/h7lgmovq.png)

假设我们要统计左图以 $(4,4)$ 为右下角的矩形个数。模拟一下：

1. 对于第四行，我们可以取 1,2,3 这三个为左上角纵坐标，这一行的贡献为 3。
2. 对于第三行，我们可以取 3,4 这三个为左上角纵坐标，这一行的贡献为 2。
3. 对于第二行，我们可以取 3,4 这三个为左上角纵坐标，虽然 2 也是黑色，但它被第三行“卡住了”，导致没法把左边界拓展到第 2 列，这一行的贡献为 2。
4. 同理第一行贡献为 2。

我们发现，如果枚举的右下角为 $(i,j)$，左上角的横坐标被固定为 $x$，那么这一行的贡献为从 $i$ 行到第 $x$ 行“最短”的一行的程度，即在 $i$ 行到第 $x$ 行中从 $j$ 出发最多能沿着黑色走向左的距离（在上面那个例子中，从第 4 列出发，每一行能走的距离分别是 4、3、2、4）。至此我们有了一个 $O(N^3)$ 做法：预处理出 $(i,j)$ 的拓展距离 $dis_{i,j}$，暴力统计 $\sum_{k=i}^1 \min(dis_{i,j},dis_{i-1,j}......,dis_{k,j})$ 得到以 $(i,j)$ 为右下角的矩形个数 $cnt_{i,j}$。

换个角度：不算从第 $i$ 行到第 $j$ 行被哪行卡，而算第 $p$ 行卡了哪些行，注意到对于第 $x$ 列，只有第 $p$ 行到上面某一行时，其间所有距离都比 $p_{j,x}$ 大时，第 $p$ 行才能卡住那一行。换句话说，对于第 $x$ 列 $p$ 行，我们要找一个最小的值 $q$ 满足：对于任意的 $k \in (q,p]$，都满足 $dis_{p,x} > dis_{k,x}$。
那么 $(q,p]$ 的贡献为 $dis_{p,x} \times (p - q)$ ，$cnt_{p,x} = dis_{p,x} \times (p - q) + cnt_{q,x}$ 。而对于如何求 $q$，可以使用单调栈或树状数组。

求出所有的 $cnt_{i,j}$ 后，我们再求出前缀和 $sum_{i,j}$ （后面要用）。

---

现在我们求出了 $cnt_{i,j}$ ，回到计数上：对于求点 $(i,j)$ 的贡献， $cnt_{i,j}$ 已求出，那我们就要求与 [$(1,1)$,$(x,y)$] 不重叠的矩形个数。

将输入的 $N \times N$ 矩形旋转 180 度，这样我们要求的就是 $sum_{n,n-j} + sum_{n-i,n} - sum_{n-i,n-j}$ 当然，这里的 $sum$ 数组是基于旋转 180 度的矩形计算的。

去重同理，对于点 $(i,j)$，算出基于水平翻转的 $cnt_{i,n-j}$ 和基于上下翻转的 $sum_{n-i,n-j}$。

### 代码：
求 $q$ 使用的是树状数组，时间复杂度 $O(N^2 \log_2n)$。
```cpp
#include <bits/stdc++.h>
#define lowbit(x) (x & (-x));
using namespace std;
const int maxn = 1e3 + 10, mod = 1e4 + 7;
int cnt[4][maxn][maxn], p[4][maxn][maxn], sum[4][maxn][maxn], las[maxn], n;
bool num[4][maxn][maxn];
inline void update(int x, int val) {
	while (x <= n) {
		las[x] = val; // val 值单调,所以不用取 max
		x += lowbit(x);
	}
}
inline int query(int x) {
	int res = 0;
	while (x) {
		res = max(las[x], res);
		x -= lowbit(x);
	}
	return max(res, las[0]);
}
void solve(int x) {
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++) if (num[x][i][j]) {
			if (num[x][i][j - 1]) p[x][i][j] = p[x][i][j - 1] + 1; // 向左拓展:上一个是黑则直接继承
			else p[x][i][j] = 1;// 否则最多只能到自己
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= n; j++) las[j] = 0; 
		for (int j = 1; j <= n; j++) 
			if (num[x][j][i]) {
				int l = p[x][j][i], nex = query(l);
				cnt[x][j][i] = (l * (j - nex) % mod + cnt[x][nex][i]) % mod; //统计一下矩形个数
				update(l, j);
			} else las[0] = j;
	}
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++) {
			int deta = cnt[x][i][j] - num[x][i][j]; //记得把单个黑格去掉 
			sum[x][i][j] = (sum[x][i][j - 1] + sum[x][i - 1][j] - sum[x][i - 1][j - 1] + deta) % mod;
		}//二维前缀和
}
int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++) {
			char c;
			scanf(" %c", &c);
			num[0][i][j] = c == 'C';	
		}
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= n; j++) {
			num[1][i][j] = num[0][i][j];
			num[2][i][j] = num[0][n - i + 1][j];
			num[3][i][j] = num[0][n - i + 1][j]; 
		}
		reverse(&num[1][i][1], &num[1][i][n] + 1);
		reverse(&num[3][i][1], &num[3][i][n] + 1);
	}//把 4 种矩阵处理一下
	for (int x = 0; x < 4; x++) solve(x);
	int ans = 0;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++) {
			int deta = cnt[0][i][j] - num[0][i][j], uni = cnt[1][i][n - j + 1] - num[1][i][n - j + 1];
			(ans += deta * (sum[3][n - i][n] + sum[3][n][n - j] - sum[3][n - i][n - j]) % mod + mod - (uni * sum[2][n - i][j - 1]) % mod) %= mod; 
		}
	printf("%d", ans);
	return 0;
}
```
