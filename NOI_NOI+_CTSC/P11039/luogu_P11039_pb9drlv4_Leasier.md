~~我不玩音游，这题背景不是我写的。~~

---

转化题意，可知：

- $S$ 中点在**有根树** $T, T'$ 中形成的虚树完全一致。

首先 $O(n)$ 求出虚树大小，下面就用 $m$ 表示了。现在问题转化为：

- 在一棵大小为 $m$ 的**有根树** $B$ 上插入 $n - m$ 个点。
- 每一个新加入的点可以插在边上，也可以挂在其他点之下。
- 对新的**有根树** $T'$ 计数。

不妨先来考虑 $B, T'$ 的根相同的情况。

~~此题最大的难点可能在于：不要到这里就开始考虑 poly。~~

考虑逐个击破：

- 先考虑“插在边上”的情况，枚举有 $i \in [0, n - m]$ 个点插在边上，选出它们的方案数为 $C_{n - m}^i$，插入它们的方案数为 $(m - 1)^{\overline i}$。
- 现在我们还剩 $n - m - i$ 个孤立点，当点数非零，运用 [与 Prüfer 序相关的结论](https://oi-wiki.org/graph/prufer/#%E5%9B%BE%E8%BF%9E%E9%80%9A%E6%96%B9%E6%A1%88%E6%95%B0) 可知方案数为 $(m + i) n^{n - m - i - 1}$。

把上面三项相乘后相加即可。

对于 $B, T'$ 的根不同的情况，在剩下的 $n - m$ 个点里随便挑一个钦定为根，认为它在 $B$ 中在同上计算即可。

答案不难 $O(n)$ 计算，则时间复杂度为 $O(n)$。

代码：
```cpp
#include <stdio.h>

typedef struct {
	int nxt;
	int end;
} Edge;

const int mod = 998244353;
int m, cnt = 0;
int head[1000007], power[1000007], inv[1000007];
bool mark[1000007], vis[1000007];
Edge edge[1000007];

inline void init(int n, int m){
	power[0] = 1;
	for (register int i = 1; i <= m; i++){
		power[i] = 1ll * power[i - 1] * n % mod;
	}
	inv[0] = inv[1] = 1;
    for (register int i = 2; i <= n; i++){
	    inv[i] = mod - 1ll * (mod / i) * inv[mod % i] % mod;
	}
}

inline int read(){
	int ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = ans * 10 + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}

inline void add_edge(int start, int end){
	cnt++;
	edge[cnt].nxt = head[start];
	head[start] = cnt;
	edge[cnt].end = end;
}

void dfs(int u){
	vis[u] = mark[u];
	for (register int i = head[u]; i != 0; i = edge[i].nxt){
		int x = edge[i].end;
		dfs(x);
		vis[u] |= vis[x];
	}
	if (!mark[u]){
		int cnt = 0;
		for (register int i = head[u]; i != 0; i = edge[i].nxt){
			if (vis[edge[i].end]) cnt++;
		}
		if (cnt >= 2){
			mark[u] = true;
			m++;
		}
	}
}

inline void add(int &x, int y){
	if ((x += y) >= mod) x -= mod;
}

inline int solve(int n, int m){
	int k = n - m, comb = 1, up = 1, ans = 0;
	for (register int i = 0; i <= k; i++){
		int x = 1ll * comb * up % mod;
		if (i < k) x = 1ll * x * power[k - i - 1] % mod * (m + i) % mod;
		add(ans, x);
		comb = 1ll * comb * (k - i) % mod * inv[i + 1] % mod;
		up = 1ll * up * (m + i - 1) % mod;
	}
	return ans;
}

int main(){
	int n = read(), ans;
	m = read();
	for (register int i = 2; i <= n; i++){
		int p = read();
		add_edge(p, i);
	}
	for (register int i = 1; i <= m; i++){
		int u = read();
		mark[u] = true;
	}
	dfs(1);
	init(n, n - m - 1);
	ans = solve(n, m);
	if (m < n) add(ans, 1ll * (n - m) * solve(n, m + 1) % mod);
	printf("%d", ans);
	return 0;
}
```
