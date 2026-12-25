## 思路

首先删直径上边一定不劣。因为如果不删直径上边一定不会把最终直径变短。

容易发现切边策略和树的结构关系非常大，那么考虑枚举切哪条边。

分析切开之后怎么办，很明显只和两边直径有关。假设两边直径上的点数分别为 $d_1,d_2$。

+ 首先，答案不会小于 $\max\{d_1,d_2\}$。
+ 连起来之后可能更长。但是可以发现连接两直径的中点是最优的。这时的长度为 $\lfloor\dfrac{d_1}{2}\rfloor+\lfloor\dfrac{d_2}{2}\rfloor+1$。

那么在这三个中取最大值即可。

## 实现

然后来讲实现！虽然我的实现非常复杂（

### Part 1 找直径

找到端点可以两个 dfs，然后我们需要把整条直径上的点求出来。这怎么做呢？我们只需要从一个端点出发搜另一个端点即可。

:::info[本部分代码]
```cpp
void dfs(int u, int fa){
	if (dep[u] > dis){
		dis = dep[u];
		r2 = u;
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		dep[v] = dep[u] + 1;
		dfs(v, u);
	}
}

bool dfs2(int u, int fa){
	if (u == r2){
		vec.emplace_back(u);
		return 1;
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (dfs2(v, u)){
			vec.emplace_back(u);
			return 1;
		}
	}
	return 0;
}
```
:::

### Part 2 求答案

接下来我们需要求出断一条边分出来两个子树中的直径。我们可以对直径的两个端点出发各跑一遍。为什么要这样呢？这是为了处理断边。直径需要大量的求 $\max$，因此断边是极不好做的。

:::info[本部分代码]
```cpp
//mf 最长链 smf 次长链 fmi 最长链另一端 fsmi 次长链另一端 f 最大直径 fid 最大直径最深端点
//mg 最长链 smg 次长链 gmi 最长链另一端 gsmi 次长链另一端 g 最大直径 gid 最大直径最深端点
//fa faa 2^k 级祖先
//bel 是否在直径上
void dfs3(int u, int fa){
	if (bel[u]){
		if (mf[fa] > mf[u]){
			fsmi[u] = fmi[u];
			smf[u] = mf[u];
			fmi[u] = fmi[fa];
			mf[u] = mf[fa];
		}else if (mf[fa] > smf[u]){
			fsmi[u] = fmi[fa];
			smf[u] = mf[fa];
		}
		if (f[fa] > f[u]){
			f[u] = f[fa];
			fid[u] = fid[fa];
		}
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (!bel[v]){
			dfs3(v, u);
			if (mf[v] > mf[u]){
				fsmi[u] = fmi[u];
				smf[u] = mf[u];
				fmi[u] = fmi[v];
				mf[u] = mf[v];
			}else if (mf[v] > smf[u]){
				fsmi[u] = fmi[v];
				smf[u] = mf[v];
			}
		}
	}
	if (!mf[u])
		fmi[u] = u;
	mf[u]++;
	smf[u]++;
	if (mf[u] + smf[u] - 1 > f[u]){
		f[u] = mf[u] + smf[u] - 1;
		fid[u] = fmi[u];
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (bel[v])
			dfs3(v, u);
	}
}

void dfs4(int u, int fa){
	if (bel[u]){
		if (mg[fa] > mg[u]){
			gsmi[u] = gmi[u];
			smg[u] = mg[u];
			gmi[u] = gmi[fa];
			mg[u] = mg[fa];
		}else if (mg[fa] > smg[u]){
			gsmi[u] = gmi[fa];
			smg[u] = mg[fa];
		}
		if (g[fa] > g[u]){
			g[u] = g[fa];
			gid[u] = gid[fa];
		}
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (!bel[v]){
			dfs4(v, u);
			if (mg[v] > mg[u]){
				gsmi[u] = gmi[u];
				smg[u] = mg[u];
				gmi[u] = gmi[v];
				mg[u] = mg[v];
			}else if (mg[v] > smg[u]){
				gsmi[u] = gmi[v];
				smg[u] = mg[v];
			}
		}
	}
	if (!mg[u])
		gmi[u] = u;
	mg[u]++;
	smg[u]++;
	if (mg[u] + smg[u] - 1 > g[u]){
		g[u] = mg[u] + smg[u] - 1;
		gid[u] = gmi[u];
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (bel[v])
			dfs4(v, u);
	}
}
```
:::

### Part 3 连边

连边需要求树上 $k$ 级祖先。从两子树中直径较深的端点出发求即可。

直径较深的端点已经有了，只要整棵树直径的两端点为根跑出祖先信息，倍增即可。多一个 $\log$ 可以过。

:::info[本部分代码]
```cpp
void dfs5(int u, int fat){
	for (auto v : G[u]){
		if (v == fat)
			continue;
		fa[v][0] = u;
		dfs5(v, u);
	}
}

void dfs6(int u, int fat){
	for (auto v : G[u]){
		if (v == fat)
			continue;
		faa[v][0] = u;
		ddep[v] = ddep[u] + 1;
		dfs6(v, u);
	}
}

void ini(){
	for (int i = 1; i <= 18; i++)
		for (int j = 1; j <= n; j++)
			fa[j][i] = fa[fa[j][i - 1]][i - 1];
	for (int i = 1; i <= 18; i++)
		for (int j = 1; j <= n; j++)
			faa[j][i] = faa[faa[j][i - 1]][i - 1];
}

int kanc(int u, int k){
	for (int i = 18; ~i; i--){
		if (k >= (1 << i)){
			u = fa[u][i];
			k -= (1 << i); 
		}
	}
	return u;
}

int kanc2(int u, int k){
	for (int i = 18; ~i; i--){
		if (k >= (1 << i)){
			u = faa[u][i];
			k -= (1 << i); 
		}
	}
	return u;
}
```
:::

### 完整代码

:::info[展开阅读完整代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

int n, r1, r2, dis = 0, dep[300005], ddep[300005], res = INT_MAX;
int mf[300005], smf[300005], fmi[300005], fsmi[300005], f[300005], fid[300005];
int mg[300005], smg[300005], gmi[300005], gsmi[300005], g[300005], gid[300005];
int fa[300005][20], faa[300005][20];
//mf 最长链 smf 次长链 fmi 最长链另一端 fsmi 次长链另一端 f 最大直径 fid 最大直径最深端点
//mg 最长链 smg 次长链 gmi 最长链另一端 gsmi 次长链另一端 g 最大直径 gid 最大直径最深端点
//fa faa 2^k 级祖先 
pair<int, int> p1, p2;
bool bel[300005]; 
vector<int> G[300005], vec;

void dfs(int u, int fa){
	if (dep[u] > dis){
		dis = dep[u];
		r2 = u;
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		dep[v] = dep[u] + 1;
		dfs(v, u);
	}
}

bool dfs2(int u, int fa){
	if (u == r2){
		vec.emplace_back(u);
		return 1;
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (dfs2(v, u)){
			vec.emplace_back(u);
			return 1;
		}
	}
	return 0;
}

void dfs3(int u, int fa){
	if (bel[u]){
		if (mf[fa] > mf[u]){
			fsmi[u] = fmi[u];
			smf[u] = mf[u];
			fmi[u] = fmi[fa];
			mf[u] = mf[fa];
		}else if (mf[fa] > smf[u]){
			fsmi[u] = fmi[fa];
			smf[u] = mf[fa];
		}
		if (f[fa] > f[u]){
			f[u] = f[fa];
			fid[u] = fid[fa];
		}
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (!bel[v]){
			dfs3(v, u);
			if (mf[v] > mf[u]){
				fsmi[u] = fmi[u];
				smf[u] = mf[u];
				fmi[u] = fmi[v];
				mf[u] = mf[v];
			}else if (mf[v] > smf[u]){
				fsmi[u] = fmi[v];
				smf[u] = mf[v];
			}
		}
	}
	if (!mf[u])
		fmi[u] = u;
	mf[u]++;
	smf[u]++;
	if (mf[u] + smf[u] - 1 > f[u]){
		f[u] = mf[u] + smf[u] - 1;
		fid[u] = fmi[u];
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (bel[v])
			dfs3(v, u);
	}
}

void dfs4(int u, int fa){
	if (bel[u]){
		if (mg[fa] > mg[u]){
			gsmi[u] = gmi[u];
			smg[u] = mg[u];
			gmi[u] = gmi[fa];
			mg[u] = mg[fa];
		}else if (mg[fa] > smg[u]){
			gsmi[u] = gmi[fa];
			smg[u] = mg[fa];
		}
		if (g[fa] > g[u]){
			g[u] = g[fa];
			gid[u] = gid[fa];
		}
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (!bel[v]){
			dfs4(v, u);
			if (mg[v] > mg[u]){
				gsmi[u] = gmi[u];
				smg[u] = mg[u];
				gmi[u] = gmi[v];
				mg[u] = mg[v];
			}else if (mg[v] > smg[u]){
				gsmi[u] = gmi[v];
				smg[u] = mg[v];
			}
		}
	}
	if (!mg[u])
		gmi[u] = u;
	mg[u]++;
	smg[u]++;
	if (mg[u] + smg[u] - 1 > g[u]){
		g[u] = mg[u] + smg[u] - 1;
		gid[u] = gmi[u];
	}
	for (auto v : G[u]){
		if (v == fa)
			continue;
		if (bel[v])
			dfs4(v, u);
	}
}

void dfs5(int u, int fat){
	for (auto v : G[u]){
		if (v == fat)
			continue;
		fa[v][0] = u;
		dfs5(v, u);
	}
}

void dfs6(int u, int fat){
	for (auto v : G[u]){
		if (v == fat)
			continue;
		faa[v][0] = u;
		ddep[v] = ddep[u] + 1;
		dfs6(v, u);
	}
}

void ini(){
	for (int i = 1; i <= 18; i++)
		for (int j = 1; j <= n; j++)
			fa[j][i] = fa[fa[j][i - 1]][i - 1];
	for (int i = 1; i <= 18; i++)
		for (int j = 1; j <= n; j++)
			faa[j][i] = faa[faa[j][i - 1]][i - 1];
}

int kanc(int u, int k){
	for (int i = 18; ~i; i--){
		if (k >= (1 << i)){
			u = fa[u][i];
			k -= (1 << i); 
		}
	}
	return u;
}

int kanc2(int u, int k){
	for (int i = 18; ~i; i--){
		if (k >= (1 << i)){
			u = faa[u][i];
			k -= (1 << i); 
		}
	}
	return u;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n;
	for (int i = 1; i < n; i++){
		int u, v;
		cin >> u >> v;
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	
	//找直径 
	dep[1] = 0;
	dfs(1, 0);
	r1 = r2;
	dis = 0;
	dep[r1] = 0;
	dfs(r1, 0);
	
	dfs2(r1, 0);//如何提取？ 
	reverse(vec.begin(), vec.end());
	for (auto u : vec)
		bel[u] = 1;
	
	dfs3(r1, 0);
	dfs4(r2, 0);
	
	dfs5(r1, 0);
	dfs6(r2, 0);
	ini();
	
	for (int i = 0; i + 1 < vec.size(); i++){
		int u = vec[i], v = vec[i + 1];
		int l1 = f[u], l2 = g[v];
		int nw = max(l1 / 2 + l2 / 2 + 1, max(l1 - 1, l2 - 1));
		if (nw < res){
			res = nw;
			p1 = make_pair(u, v);
			p2 = make_pair(kanc2(fid[u], l1 / 2), kanc(gid[v], l2 / 2));
		}
	}
	
	cout << res << "\n" << p1.first << " " << p1.second << "\n" << p2.first << " " << p2.second;
	return 0;
}
```
:::
