### subtask 3,4,5,6
先做 $type=1$，这个可能比较 OI。

我们考虑增量法，每次加一个新点，往前面连边。设 $f_{i,j}$ 表示前 $i$ 个点内部连 $j$ 条边的方案数，现在加入第 $i+1$ 个点。枚举这个点往前连了 $k$ 条边，那么显然有 $k\le a_{i+1}$。还有一个限制来自前面的点，设 $S_i=\sum\limits_{j=1}^ia_i$，即前 $i$ 个点的度数之和。连 $j$ 条边，现在的度数为 $S_i-2j$，于是我们有转移：
$$f_{i+1,j+k}=\sum f_{i,j},k\le a_{i+1},k\le S_i-2j$$
为什么系数是 $1$？因为如果要合法，第 $i+1$ 个点的连边一定是从内往外的，合法且唯一。复杂度是树背包合并的 $O(m^2)$。
### subtask 1,2
我觉得这个可能更难。

我们设 $f_{n,m}$ 就表示要求的答案，考虑枚举第 $1$ 个点的连边情况。
* 不连边，从 $f_{n-1,m}$ 转移
* 连边，枚举 $1$ 的最后一条边连向 $i$ ，显然会把序列拆分成两个互不连边的部分，从 $\sum\limits_{i=2}^n\sum\limits_{j=0}^{m-1}f_{i,j}f_{n+1-i,m-j-1}$ 转移。注意两部分都可以与 $i$ 连边。

整理一下：
$$f_{n,m}=f_{n-1,m}+\sum\limits_{i=2}^n\sum\limits_{j=0}^{m-1}f_{i,j}f_{n+1-i,m-j-1}$$
观察 $i$ 的下标范围，尝试把她也挪到 $0$。设 $F(n,m)=f_{n+2,m}$，有:
$$F_{n,m}=F_{n-1,m}+\sum\limits_{i=0}^n\sum\limits_{j=0}^{m-1}F_{i,j}F_{n-i-1,m-j-1}$$
看起来好看多了，我们把 $i$ 的上界再改一下，有：
$$F_{n,m}=F_{n-1,m}+F_{n,m-1}+\sum\limits_{i=0}^{n-1}\sum\limits_{j=0}^{m-1}F_{i,j}F_{n-i-1,m-j-1}$$
~太美丽了！~
所求为 $F_{n-2,m}$。

两个维度的转移长得都很卡特兰数，见多识广的人已经用那罗延三角秒掉了！如果你没见过，不妨当结论来记：
$$F(n,m)=\frac{\binom{n+m+1}{n}\binom{n+m}{n}}{n+1}$$
于是答案为：
$$F(n-2,m)=\frac{\binom{n+m-1}{n-2}\binom{n+m-2}{n-2}}{n-1}$$
但我没见过，所以我来证明一下。
::::info[证明]
设 $T_{n,m}=F_{n-m,m-1}$，$T$ 的定义域 $n\ge 1,1\le m\le n$。那么有：
$$T_{n,m}=T_{n-1,m-1}+T_{n-1,m}+\sum\limits_{i=1}^{n-2}\sum\limits_{j=0}^mT_{i,j}T_{n-i-1,m-j}$$
$T_{n,m}$ 的组合意义是 $n$ 个括号组成的合法括号序列中，有恰好 $m$ 个 $()$ 子串的方案数。考虑第一个左括号的匹配情况：第一项的意义是匹配的右括号相邻，第二项是匹配的右括号在最后，第三项是在中间，然后递归子问题。

我们想想怎么快速求得 $T_{n,m}$，将其转化为格路计数。为统一表述，我们成“右下”走法为谷点，“下右”走法为峰点，如图：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/ck0og2d3.webp)

我们希望每次向右或向下走一格，从 $(0,0)$ 走到 $(n,n)$，不越过红线，使得有恰好 $m$ 个峰点。为了方便，我们不妨从 $(-1,0)$ 开始先往下走一步。
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/cqw3l4bc.webp)

由于蓝线和红线直接没有整点，我们可以转化为不越过蓝线。这样有什么好处呢？我们随便取一个不合法的情况：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/n6z2gzam.webp)

取谷点中，离蓝线最远的点，在这个图中是绿紫交界点。由于蓝线诡异的斜率，这个距离最远的整点是唯一的。现在我们这样操作一下：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/fd342hl4.webp)

你惊奇的发现这样就合法了。进一步地，如果一个自由路中存在 $m-1$ 个谷点，那么她就能生成 $m$ 个不同路径，且这些路径中有且仅有一种是合法的。

注意到谷点的个数加一等于峰点的个数，那么我们只要解出恰好 $m$ 个峰点的自由路有几个，除以 $m$ 就是答案了！

这步计数不难。我们枚举 $m$ 个峰点的 $x,y$ 坐标。对于 $x$ 坐标，最后一个峰点的是确定的，其他点可放 $[0,n)$，方案数 $\binom{n}{m-1}$；对于 $y$ 坐标，第一个峰点的是确定的，其他点可放 $[1,n)$，方案数 $\binom{n-1}{m-1}$。于是我们有式子：
$$T(n,m)=\frac{\binom{n}{m-1}\binom{n-1}{m-1}}{m}$$
带入 $$F(n,m)=T(n+m+1,m+1)$$ 就证完了。
::::
贴代码。
::::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 8010, mod = 1e9 + 7;
int n, m, type, f[N][N], a[N], S[N], jc[N], inv[N], jcinv[N];
int C(int n, int k) { return jc[n] * jcinv[n - k] % mod * jcinv[k] % mod; }
int T(int n, int k) { return C(n, k - 1) * C(n - 1, k - 1) % mod * inv[k] % mod;}
int solve1(int n, int m) {
	return T(n + m - 1, n - 1);
}
void add(int &x, int y) { x += y, (x >= mod) && (x -= mod);}
int solve2(int n, int m) {
	for(int i = 1; i <= n; i++) cin >> a[i], S[i] = S[i - 1] + a[i];
	f[0][0] = 1;
	for(int i = 0; i < n; i++)
		for(int j = 0; j * 2 <= S[i]; j++)
			for(int k = 0 ;k <= a[i + 1] && k <= S[i] - 2 * j; k++)
				add(f[i + 1][j + k], f[i][j]);
	return f[n][m];
}
signed main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	inv[1] = 1; for(int i = 2; i < N; i++) inv[i] = (mod - mod / i) * inv[mod % i] % mod;
	jc[0] = 1, jcinv[0] = 1;
	for(int i = 1; i < N; i++) jc[i] = jc[i - 1] * i % mod, jcinv[i] = jcinv[i - 1] * inv[i] % mod;
	cin >> n >> m >> type;
	if(!type) cout << solve1(n, m);
	else cout << solve2(n, m);
	return 0;
}
```
::::
~这么精美的图解，给个赞不过分吧？~
