## 分析

定义状态函数 $f_{u,x}$ 为 $u$ 子树，与 $fa_u$ 联通的点的数量为 $x$ 的方案数，满足 $0 \le x \le k$。

初始化 $f_{u,1} = 1$。转移即为 $f_{u,x+y}\gets f'_{u,x}\times f_{v,y}[x+y\le k+1]$。最后 $f_{u,0} =f_{u,k}+f_{u,k+1}$。

注意到 $u$ 子树必定划分成了 $O(\frac{siz_u}{k})$ 个部分，那么 $f_{u,x}>0$ 的 $x$ 只有 $O(\min(k,\frac{siz_u}{k}))$ 种。

可能复杂度是 $O(n\sqrt{n})$ 的。


## 代码

```cpp
const int N = 1e5 + 10, mod = 998244353;
int n, k;
vector<int> e[N];
unordered_map<int, int> f[N], g;

il void dfs(int u, int fa){
	unordered_map<int, int> ().swap(f[u]);
	f[u][1] = 1;
	for(auto v: e[u]) if(v != fa){
		dfs(v, u);
		unordered_map<int, int> g;
		for(auto [x, v1]: f[v]) for(auto [y, v2]: f[u]){
			if(x == k || x == k + 1) g[y] = 1ll * (g[y] + 1ll * v1 * v2) % mod;
			if(x + y <= k + 1) g[x + y] = 1ll * (g[x + y] + 1ll * v1 * v2) % mod;
		}
		f[u].swap(g);
		unordered_map<int,int>().swap(f[v]);
	}
	return ;
}

il void solve(){ 
	n = rd, k = rd;
	U(i, 1, n) e[i].clear();
	UU(i, 1, n){
		int u = rd, v = rd;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1, 0);
	cout << (1ll * f[1][k] + f[1][k + 1]) % mod << "\n";
	return ;
}
```
