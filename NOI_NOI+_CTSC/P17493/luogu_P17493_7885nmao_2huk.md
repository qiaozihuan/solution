严肃学习题解。

我们定义事件 $Q(x)$ 表示将 $a_i \le x$ 的视为 $0$，$a_i > x$ 的视为 $1$ 后，整个序列递增。显然一旦某个时刻 $Q(x)$ 成立了就不可能再打乱回去，因此设 $T_x$ 表示 $Q(x)$ 第一次成立的时刻，答案就是 $\max T_x$。

先枚举第一次操作的位置，那么之后的任意时刻，$Q(x)$ 对应的序列要么是 00011111 要么是 0001100011。对第二种情况，设 $u_x,v_x$ 分别为中间的 $1$ 和 $0$ 的个数。显然 $x \to x+1$ 时，要么 $u$ 加一 $v$ 不变，要么 $v$ 减一 $u$ 不变。即 $u_1\ge u_2 \ge \dots \ge u_n$，$v_1 \le v_2 \le \dots \le v_n$。当某个时刻 $u_x=0$ 或 $v_x=0$ 时，就代表 $x$ 已经排成了递增序列，此时统计 $T_x$ 即可。

考虑 min-max 容斥。设 $F(S)=E(\min_{x\in S}T_x)$，答案就是 $\sum (-1)^{|S|+1}F(S)$。

考虑当 $|S| \ge 3$，随便取出一个 $S$ 中的非最小/最大值的数 $i \in S$。我们惊人的发现 $F(S)=F(S / \{v\})$。也就是说，乘上容斥系数后，这两项会直接抵消。因此只需要计算 $|S|=1$ 和 $S=\{i,i+1\}$ 的项即可。

为什么？考虑取出 $S$ 中的三个数 $i<j<k$。首先有 $u_i \ge u_j \ge u_k$，$v_i \le v_j \le v_k$。考虑每次一次操作后，$u,v$ 的值都是不升的，且这两条偏序关系永远成立。等到 $u_j=0$ 或 $v_j=0$ 时，$u_k,v_i$ 必有一个是 $0$，因此 $T_j \ge \min(T_i,T_k)$。因此算 $\min T_x$ 时无需考虑 $j$ 的存在与否。

考虑怎么算单点的以及相邻两项的 $F$。对于单点，我们其实只需要关注 $u,v$ 的值，预处理 $dp_{u,v}$ 表示期望几次能变为 $0$。而对于相邻两项，它们的 $u,v$ 一定有一个相同，另一个较小的那个肯定更容易完成，调用它的 $dp$ 即可。

$dp$ 的递推：

$$
dp_{i,j} = 1 + \frac 1ndp_{i,j} + \frac 1n \sum_{i'<i} dp_{i',j} + \frac 1n\sum_{j'<j}dp_{i,j'} \\
dp_{i,j} = \frac{n + \sum_{i'<i} dp_{i',j} + \sum_{j'<j}dp_{i,j'}}{n-1}
$$

复杂度 $\mathcal O(n^2)$。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 10100, P = 998244353;

int n, a[N], b[N], u[N], v[N], pos[N], f[49985011], sum[N];
bool st[N];

int fpm(int a, int b) {
	int res = 1;
	while (b) {
		if (b & 1) res = 1ll * res * a % P;
		b >>= 1, a = 1ll * a * a % P;
	}
	return res;
}

int id(int x, int y) {
	return (x - 1) * (n - 1 + n - (x - 1)) / 2 + y;
}

int solve() {
	cin >> n;
	for (int i = 1; i <= n; ++ i ) {
		cin >> a[i];
		b[i] = a[i];
		sum[i] = 0;
	}
	
	if (is_sorted(a + 1, a + n + 1)) return 0;
	
	for (int i = 0; i <= id(n - 1, 1); ++ i ) f[i] = 0;
	
	int inv = fpm(n - 1, P - 2);
	for (int i = 1; i <= n; ++ i ) {
		int s = 0;
		for (int j = 1; i + j <= n; ++ j ) {
			const int c = f[id(i, j)] = (1ll * n + s + sum[j]) * inv % P;
			s += c; if (s >= P) s -= P;
			sum[j] += c; if (sum[j] >= P) sum[j] -= P;
		}
	}
	
	for (int i = 1; i <= n; ++ i ) st[i] = 0;
	int res = n;
	for (int i = 1; i <= n; ++ i ) {
		st[a[i]] = 1;
		
		int u = i, v = 0, lu = 0, lv = 0;
		for (int j = 1; j <= n; ++ j ) {
			if (st[j]) u -- ;
			else v ++ ;
			
			if (u && v) res += f[id(u, v)];
			if (lu && lv && u && v) res -= f[id(min(u, lu), min(v, lv))];
			
			if (res < 0) res += P;
			if (res >= P) res -= P;
			lu = u, lv = v;
		}
	}
	return 1ll * res * fpm(n, P - 2) % P;
}

signed main() {
	// freopen("sort.in", "r", stdin);
	// freopen("sort.out", "w", stdout);
	int T;
	cin >> T;
	while (T -- ) cout << solve() << '\n';
	return 0;
}
```
:::
