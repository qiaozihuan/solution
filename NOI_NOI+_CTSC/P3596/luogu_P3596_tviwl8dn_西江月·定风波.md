[书接上回](https://www.luogu.com.cn/article/1r52dwnm)。

闲话：挑战在题解里藏自己盒子。你发现了吗？

上面这道题就是本题最小直径的部分。

那考虑最大直径怎么求。

首先如果断直径上边的话可以把两边直径拼一起，有可能更长。那么长度就是两边直径长度之和……吗？因为加一条边，需加一。

然后如果不是直径上边有可能吗？有的。那么这个时候就要把子树直径和原树直径拼起来。原树直径不变，要最大化子树直径，那意味着必定有一个端点在直径上最优。

在上面那题基础上加一些东西就可以过了。

:::info[本题代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

int n, r1, r2, dis = 0, dep[500005], ddep[500005], res = INT_MAX, rres;
int mf[500005], smf[500005], fmi[500005], fsmi[500005], f[500005], fid[500005];
int mg[500005], smg[500005], gmi[500005], gsmi[500005], g[500005], gid[500005];
int fa[500005][20], faa[500005][20];
//mf 最长链 smf 次长链 fmi 最长链另一端 fsmi 次长链另一端 f 最大直径 fid 最大直径最深端点
//mg 最长链 smg 次长链 gmi 最长链另一端 gsmi 次长链另一端 g 最大直径 gid 最大直径最深端点
//fa faa 2^k 级祖先 
pair<int, int> p1, p2, p3, p4;
bool bel[500005]; 
vector<int> G[500005], vec;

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
			if (f[v] > f[u]){
				f[u] = f[v];
				fid[u] = fid[v];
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
			if (g[v] > g[u]){//笑点解析：处理 f 和 g 不写这一个 if 可过 
				g[u] = g[v];
				gid[u] = gid[v];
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
		if (l1 + l2 - 1 > rres){
			rres = l1 + l2 - 1;
			p3 = make_pair(u, v);
			p4 = make_pair(fid[u], gid[v]);
		}
	}
	
	for (int i = 0; i < vec.size(); i++){
		int u = vec[i];
		for (auto v : G[u]){
			if (bel[v])
				continue;
			if (f[v] + vec.size() - 1 > rres){
				rres = f[v] + vec.size() - 1;
				p3 = make_pair(u, v);
				p4 = make_pair(fid[v], vec[0]);
			}
		}
	}
	
	cout << res << " " << p1.first << " " << p1.second << " " << p2.first << " " << p2.second << "\n";
	cout << rres << " " << p3.first << " " << p3.second << " " << p4.first << " " << p4.second << "\n";
	return 0;
}
```
:::
