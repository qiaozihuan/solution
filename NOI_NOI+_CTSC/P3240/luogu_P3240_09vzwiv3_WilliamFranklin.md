Update: 第一个式子的 $f_{u, j}$ 已改为 $f_{u, i}$。

### - Solution

先将所有 $a = b$ 用并查集合并成一个点，然后对于每一个条 $a < b$ 的形式连边 $a \rightarrow b$。因为题目保证对于每一个 $b$ 最多有一个 $a$，所以最终的图像为一个有向树森林。为了方便，我们再建一个新点 $0$，连向所有树的根。

下面就是树形 dp 了。

想到树形 dp 第一步重点不是设状态，而是一个点当前信息与当前儿子节点的信息合并需要什么。

我们发现有一个必要的是两个关系串合并就是将两个关系串分别分成若干段，然后有序地合并。而且任意一段都是连续 $=$ 的才会发现合并时不重不漏，因为这个是最小单位。所以我们设 $f_{i, j}$ 表示将 $i$ 的子树内的关系串分为 $j$ 段（及一共有 $j - 1$ 个 $<$，且每一段内都是 $=$ 连接）的方案数。然后考虑合并。对于当前 $u$ 的信息我们设为 $f_u'$，最终合并的信息为 $f_u$，当前的儿子节点 $v$ 的信息为 $f_v$，那么转移方程为：

$$
f_{u, i} = \sum{f_{u, j}' \times f_{v, k} \times \square}
$$

问题就在于这个 $\square$ 是啥。

设 $f_u$ 的关系串为 $X$，$f_u'$ 的关系串为 $Y$，$f_v$ 的关系串为 $Z$，$Y$ 的 $j$ 个段要与 $Z$ 的 $k$ 个段合并成 $X$ 的 $i$ 个段。

考虑 $Y$ 和 $Z$ 合并只不过就是 $Y$ 一个段单独成一个新的段，$Z$ 一个段单独成一个新的段，$Y$ 和 $Z$ 各一个段拼成一个新的段。

首先因为 $X$ 与 $Y$ 的第一个段一定是 $u$ 自己，那么参与合并的就只有 $X$ 的 $i - 1$ 个段空位和 $Y$ 的 $j - 1$ 个段。然后我们会先再 $X$ 这 $i - 1$ 个段空位中选择 $j - 1$ 个位置放下 $Y$ 的这 $j - 1$ 个段，方案数为 $\binom{i - 1}{j - 1}$，然后再看 $Z$，我们肯定会从中选出 $k - (i - j)$ 个段来贴补剩下的空位的，但是我们发现直接先乘上从 $k$ 个段中选出 $k - (i - j)$ 个段的方案数是不对的，因为我们还要保证剩下的段成次序且与选出的 $k - (i - j)$ 个段成次序的与 $Y$ 中的段合并。所以我们可以先从这 $j - 1$ 个 $Y$ 的段中选出 $k - (i - j)$ 个段表示要和 $Z$ 中的某些段合并，然后我们就可以将 $Z$ 中的段按照次序放入 $X$ 中了，那么得出 $\square = \binom{i - 1}{j - 1} \times \binom{j - 1}{k - i + j}$。

最终的转移方程：

$$
f_{u, i} = \sum{f_{u, j}' \times f_{v, k} \times \binom{i - 1}{j - 1} \times \binom{j - 1}{k - i + j}}
$$

感觉比较妙的是最后 $Z$ 的合并。

时间复杂度 $O(n^4)$，可是根本跑不满，所以跑的贼快。

### - AC Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define x first
#define y second
#define mp(Tx, Ty) make_pair(Tx, Ty)
#define For(Ti, Ta, Tb) for(auto Ti = (Ta); Ti <= (Tb); Ti++)
#define Dec(Ti, Ta, Tb) for(auto Ti = (Ta); Ti >= (Tb); Ti--)
#define debug(...) fprintf(stderr, __VA_ARGS__)
#define range(Tx) begin(Tx),end(Tx)
const int N = 105, mod = 1e9 + 7;
int fa[N];
int h[N], e[N * 2], ne[N * 2], idx;
int n, m;
long long C[N][N];
long long f[N][N];
vector<pair<int, int> > G;
void add(int a, int b) {
	e[idx] = b, ne[idx] = h[a], h[a] = idx++;
}
int find(int x) {
	if (fa[x] == x) return x;
	fa[x] = find(fa[x]);
	return fa[x];
} 
void U(int x, int y) {
	fa[find(y)] = find(x);
}
int sz[N];
long long temp[N][N];
int dfs(int x) {
	if (sz[x]) {
		cout << 0 << '\n';
		exit(0);
	}
	f[x][1] = 1;
	sz[x] = 1;
	for (int i = h[x]; ~i; i = ne[i]) {
		int v = e[i];
		sz[x] += dfs(v);
		For(i, 1, sz[x]) {
			temp[x][i] = 0;
			For(j, 1, sz[x] - sz[v]) {
				For(k, i - j, sz[v]) {
					temp[x][i] = (temp[x][i] + f[x][j] * f[v][k] % mod * C[i - 1][j - 1] % mod * C[j - 1][k - i + j] % mod) % mod;
				}
			}
		}
		For(i, 1, sz[x]) f[x][i] = temp[x][i];
	}
//	cout << x << ' ' << sz[x] << ": " << '\n';
//	For(i, 1, sz[x]) {
//		cout << f[x][i] << ' ';
//	}
//	cout << '\n';
	return sz[x];
}
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	memset(h, -1, sizeof(h));
	C[0][0] = 1;
	For(i, 1, N - 1) {
		C[i][0] = 1;
		For(j, 1, i) {
			C[i][j] = (C[i - 1][j] + C[i - 1][j - 1]) % mod;
		}
	}
	cin >> n >> m;
	For(i, 1, n) fa[i] = i;
	For(i, 1, m) {
		int a, b;
		char op;
		cin >> a >> op >> b;
		if (op == '=') U(a, b);
		else G.push_back(mp(a, b));
	}
	for (auto i : G) add(find(i.x), find(i.y));
	for (auto i : G) U(find(i.x), find(i.y));
	For(i, 1, n) fa[i] = find(i);
	sort(fa + 1, fa + n + 1);
	For(i, 1, n) if (fa[i] != fa[i - 1]) add(0, fa[i]);
	dfs(0);
	long long ans = 0;
	For(i, 1, n + 1) ans = (ans + f[0][i]) % mod;
	cout << ans;
	return 0;
} 
```
