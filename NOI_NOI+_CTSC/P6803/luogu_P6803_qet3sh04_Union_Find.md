首先思考给定星门的情况下怎么判断输赢。如果没有星门，那么就是简单的树上问题，直接树形 dp 即可。

接下来我们称一个点出发向子树走先手必胜的点为**必胜点**，先手必败的点为**必败点**。

## $D = 1$

如果一个星门连向了一个**必胜点**，那么这个星门就没有用。如果一个星门从**必胜点**出发，那么这个星门也没有用。只有星门两端都是**必败点**，那么这个星门才有用。

发现实际上星门连向哪里不重要，我们只在乎哪些位置被星门改变后会使得先手必胜或必败。现在我们要考虑的是有哪些**必败点**变成**必胜点**之后先手的**状态**会变化。我们称这些点为根节点的**关键点**。

接下来我们设几个变量。

$s_u$ 表示 $u$ **儿子**中必败点数量。\
$dp_u$ 表示 $u$ **子树**中 $u$ 的**关键点**数量。\
$Sv_u$ 表示 $u$ **儿子**中**必败点**的 $dp$ 和。\
$S_u$ 表示 $u$ **儿子**的 $dp$ 和。

我们先转移出 $s_u,Sv_u,S_u$，然后考虑计算 $dp_u$。

1.$s_u = 0$，此时 $dp_u = S_u + 1$，因为没有儿子是**必败点**，那么只要改变任意一个儿子，或者改变自己，都可以使 $u$ 的状态改变。\
2.$s_u = 1$，此时 $dp_u = Sv_u$，也就是 $u$ 唯一的那一个**必败点**儿子的 $dp$，因为只有这个儿子变化，$u$ 就没有**必败点**儿子，状态变化。\
3.$s_u \ge 2$，此时 $dp_u = 0$，因为没有办法只改变一个儿子来改变 $u$。

但是仅仅这样是不行的，发现我们还要知道哪些点作为星门的终点可以使得起点从**必败点**变成**必胜点**，也就是以哪些点为根时，这个点是**必败点**。我们称这种点为**必败根**。现在我们要换根 dp。

假设根从 $u \to v$，那么直接 $s_u \gets s_u - [s_v = 0],s_v \gets s_v + [s_u = 0]$，然后判断是否是**必败根**直接判断 $s_u = 0$ 即可。我们设 $g_u$ 表示 $u$ 是否是**必败根**，是**必败根**为 $1$，反之为 $0$。

最后的答案，我们可以发现根节点变化的方案数就是 $dp_1 \times \sum[g_u = 0]$。如果根节点是**必败点**，方案数就是 $dp_1 \times \sum[g_u = 0]$，反之就是 $n^2 - dp_1 \times \sum[g_u = 0]$，因为总方案数是 $n^2$。

## $D \le 10^5$

现在 $D$ 变成了 $10^5$，我们就要再考虑一下了。我们考虑一个 $dp$，设 $f_i$ 表示我们考虑了最后 $i$ 层，当前层先手必胜的方案数。

此时我们要考虑的就不只是有多少个根节点的**关键点**了，而是对每一个点都要求其**关键点**数量。这其实还是一个换根 dp，类似于上面的 $D=1$ 时，不再赘述。

现在考虑怎么求解。设以 $u$ 为根时其**关键点**数量为 $r_u$，那么枚举这一层的根节点，即上一层星门的终点。

$$f_i = \sum_{u=1}^n [g_u = 0]r_{u}f_{i-1}+[g_u=1]((n^2)^{i-1}-r_uf_{i-1})\\
=(f_{i-1}\times\sum_{u=1}^n[g_u=0]r_u-[g_u=1]r_u)+((n^2)^{i-1}\sum_{u=1}^n[g_u=1])$$

如果看不懂第一个式子可以参考 $D=1$ 时的最终答案，我们的目的是令这个点成为**必败根**。

发现这个式子中 $\sum_{u=1}^n[g_u=0]r_u-[g_u=1]r_u$ 和 $\sum_{u=1}^n[g_u=1]$ 可以预处理，所以时间复杂度为 $O(n+D)$。

## $D \le 10^{18}$

都做到上面这一步了，这里就不是难事了，直接套一个矩阵快速幂即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define il inline
#define N 100005
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
const int P = 1e9 + 7;
il int ksm(int x, int r){
	int ans = 1;
	for (; r; x = 1ll * x * x % P, r >>= 1) if (r & 1) ans = 1ll * ans * x % P;
	return ans;
}
int n, d;
int s[N], dp[N]; // s：儿子中必败点个数。dp：子树中可以使 u 的状态变化的点的个数 
int Sv[N], S[N]; // Sv：儿子中必败点的 dp 和。S：儿子 dp 和 
int g[N], r[N]; // g：以该点为根时是否为必胜点。r：以该点为根时可以使 u 的状态变化的点的个数 
vector <int> e[N];
void dfs1(int u, int fa){
	for (int v : e[u]) if (v != fa) dfs1(v, u), s[u] += !s[v], Sv[u] += (s[v] ? 0 : dp[v]), S[u] += dp[v];
	if (!s[u]) dp[u] = S[u] + 1;
	else if (s[u] == 1) dp[u] = Sv[u];
	else dp[u] = 0;
}
il void rotate(int u, int v){
	if (!s[u]) dp[u] -= dp[v];
	else if (s[u] == 1 && !s[v]) dp[u] = S[u] - dp[v] + 1;
	else if (s[u] == 2 && !s[v]) dp[u] = Sv[u] - dp[v];
	
	Sv[u] -= (s[v] ? 0 : dp[v]), S[u] -= dp[v];
	s[u] -= !s[v], s[v] += !s[u];
	Sv[v] += (s[u] ? 0 : dp[u]), S[v] += dp[u];
	
	if (!s[v]) dp[v] += dp[u];
	else if (s[v] == 1 && !s[u]) dp[v] = dp[u];
	else if (s[v] >= 2) dp[v] = 0;
}
void dfs2(int u, int fa){
	g[u] = !s[u], r[u] = dp[u];
	for (int v : e[u]) if (v != fa) rotate(u, v), dfs2(v, u), rotate(v, u);
}
struct Mat{
	int a[2][2];
	il Mat(){ a[0][0] = a[0][1] = a[1][0] = a[1][1] = 0; }
	il int* operator [](const int &x){ return a[x]; }
}F, A;
il Mat operator *(Mat a, Mat b){
	Mat c;
	for (int k = 0; k < 2; k++) for (int i = 0; i < 2; i++) for (int j = 0; j < 2; j++) c[i][j] = (c[i][j] + 1ll * a[i][k] * b[k][j] % P) % P;
	return c;
}
il Mat ksm(Mat x, int r){
	Mat ans; ans[0][0] = ans[1][1] = 1;
	for (; r; x = x * x, r >>= 1) if (r & 1) ans = ans * x;
	return ans;
}
signed main(){
	n = rd(), d = rd();
	for (int i = 1, u, v; i < n; i++) u = rd(), v = rd(), e[u].push_back(v), e[v].push_back(u);
	dfs1(1, 0), dfs2(1, 0);
	int s1 = 0, s2 = 0;
	for (int i = 1; i <= n; i++) s1 = (s1 + 1ll * (g[i] ? P - 1 : 1) * r[i] % P) % P, s2 += g[i];
	F[0][0] = s2, F[0][1] = 1ll * n * n % P;
	A[0][0] = s1, A[0][1] = 0, A[1][0] = s2, A[1][1] = 1ll * n * n % P;
	F = F * ksm(A, d - 1);
	if (!g[1]) printf ("%d\n", (ksm(1ll * n * n % P, d) - 1ll * r[1] * F[0][0] % P + P) % P);
	else printf ("%d\n", 1ll * r[1] * F[0][0] % P);
	return 0;
}

```
