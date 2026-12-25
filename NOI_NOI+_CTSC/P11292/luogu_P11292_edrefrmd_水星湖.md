首先 $\sum cnt_i^2$ 可以转化成选出两条长度为 $l$ 的同色的链的方案数，考虑先选出来链再染色，这样设两条链并集是 $t$ 个点，对答案的贡献就是 $k^{n-t+1}$。

然后可以有一个 dp，设 $f_{i,u,v,x,y,t}$ 表示考虑到拓扑序前 $i$ 个点，两条链分别到了 $u,v$。长度分别是 $x,y$，并集大小是 $t$ 的方案数。最终答案是 $\sum f_{n,u,v,l,l,t}k^{n-t+1}$，复杂度 $O(n^3 l^3)$。发现最后一维可以在 dp 过程中把 $k$ 乘上，复杂度 $O(n^3 l^2)$。

考虑到 $u,v$ 其实是不重要的，其实只关心交的位置，但是从一个位置转移到下一个位置要求两条链不能交，这个限制不好处理，考虑对“两条链有多少个交点”容斥，设 $f_{u,x,y,t}$ 表示一个考虑到点 $u$，两条链长度分别是 $x,y$，钦定了 $t$ 个交点的方案数。设 $g_{u,v,t}$ 表示 $u\to v$，走 $t$ 条边的方案数（这个东西容易做到 $O(n^3 l)$）。转移：

$$

f_{u,x,y,t}\cdot g_{u,v,p} \cdot g_{u,v,q}\to f_{u,x+p,y+q,t+1}

$$

最后可以二项式反演得到恰好有 $t$ 个交点的方案数 $h_t$，那答案就是 $\sum k^{n-2l+t+1}h_t$。

注意到这个转移中没有项和 $p,q$ 都相关，分成两次转移，第一次先把 $f_{u,x,y,t}\cdot g_{u,v,p}$ 转移到 $F_{u,x+p,y}$，然后再把 $F_{u,x,y}\cdot g_{u,v,q}$ 转移到 $f_{v,x,y+q,t+1}$，这样复杂度是 $O(n^2 l^4+n^3l)$。

看起来 dp 不能进一步优化了，考虑有没有什么系数能提前乘进去（下面的 $h_j$ 是钦定 $j$ 个点的方案数）。

$$
\begin{aligned}

&\sum_{i=0}^l k^{n-2l+i+1}\sum_{j\ge i} (-1)^{j-i}\binom{j}{i} h_j\\
&=k^{n-2l+1}\sum_{j=0}^l h_j\sum_{i=0}^j \binom{j}{i}(-1)^{j-i}k^i\\
&=k^{n-2l+1}\sum_{j=0}^l h_j(k-1)^j

\end{aligned}
$$

这样可以每钦定一个点就乘 $(k-1)$，不需要记录钦定了几个点，时间复杂度 $O(n^3l+n^2l^3)$。

应该不太用卡常就能过，`#define int long long` 也只跑了 800ms。

::::info[code]

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 300 + 5, LEN = 22, mod = 998244353;
int n, k, L, m;
int e[N][N], st[N][LEN], ed[N][LEN], f[N][LEN][LEN], g[N][N][LEN], t[LEN][LEN];
int ind[N], ord[N];
inline void add(int &x, int y) {
	x += y;
	if(x >= mod) x -= mod;
}
int qpow(int a, int b) {
	int res = 1;
	while(b) {
		if(b & 1) res = res * a % mod;
		b >>= 1;
		a = a * a % mod;
	}
	return res;
}
void main() {

	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin >> n >> n >> k >> L >> m;
	for(int i = 1; i <= m; i++) {
		int u, v, w; cin >> u >> v >> w;
		e[u][v] = w;
		ind[v]++;
	}
	queue<int> q;
	for(int i = 1; i <= n; i++) if(!ind[i]) q.push(i);
	int cnt = 0;
	while(q.size()) {
		int u = q.front();
		ord[++cnt] = u;
		q.pop();
		for(int v = 1; v <= n; v++) 
			if(e[u][v] && !--ind[v]) 
				q.push(v);
	}
	for(int i = 1; i <= n; i++) {
		g[ord[i]][ord[i]][0] = 1;
		for(int j = 1; j < i; j++) {
			int u = ord[j], v = ord[i];
			for(int k = j; k < i; k++) if(e[ord[k]][v])
				for(int l = 1; l < L; l++) 
					add(g[u][v][l], g[u][ord[k]][l - 1] * e[ord[k]][v] % mod); 
		}
	}
	for(int i = 1; i <= n; i++) {
		ed[ord[i]][0] = 1;
		for(int j = 1; j < i; j++) {
			int u = ord[j], v = ord[i];
			for(int l = 1; l < L; l++) 
				add(ed[v][l], ed[u][l - 1] * e[u][v] % mod);
		}
	}
	for(int i = n; i >= 1; i--) {
		st[ord[i]][0] = 1;
		for(int j = i + 1; j <= n; j++) {
			int u = ord[j], v = ord[i];
			for(int l = 1; l < L; l++) 
				add(st[v][l], st[u][l - 1] * e[v][u] % mod);
		}
	}
	for(int i = 1; i <= n; i++) {
		int u = ord[i];
		for(int x = 0; x < L; x++) 
			for(int y = 0; y < L; y++) 
				add(f[u][x][y], ed[u][x] * ed[u][y] % mod * (k - 1) % mod); 
		for(int j = i + 1; j <= n; j++) {
			int v = ord[j];
			memset(t, 0, sizeof(t));
			for(int x = 0; x <= L; x++) 
				for(int y = 0; y <= L; y++) if(f[u][x][y]) {
					for(int p = 1; p + x <= L; p++) 
						add(t[x + p][y], f[u][x][y] * g[u][v][p] % mod);
				}
			for(int x = 0; x <= L; x++) 
				for(int y = 0; y <= L; y++) if(t[x][y]) {
					int tmp = t[x][y] * (k - 1) % mod;
					for(int q = 1; q + y <= L; q++) 
						add(f[v][x][y + q], tmp * g[u][v][q] % mod);
				}
		}
	}
	int ans = 0;
	for(int i = 1; i <= n; i++) {
		int u = ord[i];
		for(int x = 0; x < L; x++)
			for(int y = 0; y < L; y++)
				add(ans, f[u][x][y] * st[u][L - x - 1] % mod * st[u][L - y - 1] % mod);
	}
	int sum = 0;
	for(int i = 1; i <= n; i++)
		for(int j = 1; j <= n; j++)
			add(sum, g[i][j][L - 1]);
	add(ans, sum * sum % mod);
	cout << ans * qpow(k, (n - 2 * L + 1 + mod - 1) % (mod - 1)) % mod << '\n';
}

#undef int

}

int main(){
	z::main();
	return 0;
}
```
::::
