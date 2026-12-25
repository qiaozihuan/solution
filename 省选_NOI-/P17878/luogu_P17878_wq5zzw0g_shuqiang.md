好题。但 NOIP 模拟建议放 T1。

看到中位数直接考虑二分，然后将问题转化为可以 dp 的结构。

令答案为 $k$，则该答案可以达到当且仅当存在一种断边方式，使得和 $\ge k$ 的连通块大于和 $< k$ 的连通块，分别计两种有 $a,b$ 个。

为什么呢？如果存在这样的方案，那么如果连通块是奇数个那么直接满足题意，如果是偶数个，那么如果 $a>b$，则一定满足 $a \ge b+2$：
- 若 $b>0$，让一个 $\ge k$ 的连通块和 $< k$ 的连通块合并即可。
- 若 $b=0$ 且 $a=n \ge 4$，合并两个 $\ge k$ 的块，即使合出 $< k$ 的块，仍满足题意。
- 若 $b=0$ 且 $a=2$：
    - 当 $k < 0$ 时，因为 $n \ge 3$，所以其中至少一个好块有 $\ge 2$ 个节点，原块的和 $<2k<k$，与 $\ge k$ 矛盾。
    - 当 $k \ge 0$ 时，合并两个块即可。

剩下的就是套路了，记 $\ge k$ 连通块贡献为 $1$，$< k$ 的连通块为 $-1$，则两者的差为 $2$，最大贡献会在子树的最大/次大值取到，我们令：
- $f_{i,0/1}$ 表示 $u$ 子树的最大/次大贡献。
- $g_{i,0/1}$ 表示 $u$ 子树达到最大/次大贡献后被分走的最小权值。
- $F_i$ 表示 $u$ 子树被全部分走的贡献。

注意，前两个 dp 数组记录的贡献是不包含 $u$ 的，最后的 $F_i$ 才把 $u$ 计算上。

则 $k$ 合法当且仅当 $F_1 > 0$，令 $V = \max |w_i|$，时间复杂度 $\mathcal{O}(\sum n \log (nV))$，有点卡常，可以适量将一些循环改为一行一行写。

:::success[参考代码]
```cpp
#include<iostream>
#include<vector>

using namespace std;
typedef long long ll;

const int N = 1e5 + 10;
int c, t, n, u, v, f[N][2], f2[N], tmpf[6];
ll w[N], s[N], g[N][2], ans, l, r, tmpg[6];
vector<int> G[N];

void gets(int u, int f){
	s[u] = w[u];
	for(int v: G[u]){
		if(v == f) continue;
		gets(v, u);
		s[u] += s[v];
	}
}

inline void insertf(int u, int nf, ll ng){
	if(nf > f[u][0] || (nf == f[u][0] && ng <= g[u][0])){
		swap(nf, f[u][0]); swap(ng, g[u][0]);
	}
	if(nf == f[u][0]) return;
	if(nf > f[u][1] || (nf == f[u][1] && ng <= g[u][1])){
		swap(nf, f[u][1]); swap(ng, g[u][1]);
	}
}

void dfs(int u, int fa, ll & lim){
	f[u][0] = g[u][0] = 0; f[u][1] = f2[u] = -1e9;
	for(int v: G[u]){
		if(v == fa) continue;
		dfs(v, u, lim);
		tmpf[0] = f[u][0] + f[v][0]; tmpg[0] = g[u][0] + g[v][0];
		tmpf[1] = f[u][1] + f[v][0]; tmpg[1] = g[u][1] + g[v][0];
		tmpf[2] = f[u][0] + f[v][1]; tmpg[2] = g[u][0] + g[v][1];
		tmpf[3] = f[u][1] + f[v][1]; tmpg[3] = g[u][1] + g[v][1];
		tmpf[4] = f[u][0] + f2[v]; tmpg[4] = g[u][0] + s[v];
		tmpf[5] = f[u][1] + f2[v]; tmpg[5] = g[u][1] + s[v];
		for(int i = 0; i < 6; i++) insertf(u, tmpf[i], tmpg[i]);
	}
	for(int i = 0; i < 2; i++){
		f2[u] = max(f2[u], f[u][i] + (s[u]-g[u][i] >= lim ? 1 : -1));
	}
	f2[u] = max(f2[u], (s[u] >= lim ? 1 : -1));
}

bool check(ll x){
	dfs(1, 0, x);
	return (f2[1] > 0);
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> c >> t;
	while(t--){
		cin >> n; ans = l = r = 0;
		for(int i = 1; i <= n; i++){
			cin >> w[i];
			ans += w[i];
			if(w[i] > 0) r += w[i];
			else l += w[i];
		}
		for(int i = 1; i < n; i++){
			cin >> u >> v;
			G[u].push_back(v);
			G[v].push_back(u);
		}
		gets(1, 0);
		while(l <= r){
			ll mid = (l + r) / 2;
			if(check(mid)) {ans = mid; l = mid+1;}
			else r = mid-1;
		}
		cout << ans << '\n';
		for(int i = 1; i <= n; i++) G[i].clear();
	}
	return 0;
}

```
:::
