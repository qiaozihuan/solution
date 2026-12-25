### 思路
首先考虑什么时候加入的两条边在一个环上。考虑先按加边的顺序建一棵最小生成树，那么所有的非树边都是在一个联盟内的。考虑如何维护答案。注意到当你加入一个非树边时，其实就是将这两个节点的路径上的所有节点加入到一个联盟中。直接考虑暴力合并，我们考虑将一个联盟中深度最小的节点作为并查集中的祖先，那么每次跳深度大的那一个节点即可。由于合并的次数小于等于 $n$，因此复杂度为 $O(n\log n)$。
### 代码
```cpp
#include<bits/stdc++.h>

using namespace std;

const int N = 2e5 + 5;

int n, m, p, f[N], fa[N], dep[N], sz[N];

vector <int> b[N];

struct Node {
	int u, v;
	bool vis;
} a[N << 1];

int find(int x) {
	return f[x] == x ? f[x] : f[x] = find(f[x]);
}

void hb(int x, int y) {
	f[x] = f[y]; 
}

void dfs(int p) {// 建树
	sz[p] = 1;

	for(auto it : b[p]) {
		if(it == fa[p]) {
			continue;
		}

		fa[it] = p;
		dep[it] = dep[p] + 1;
		dfs(it);
	}
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);

	cin >> n >> m >> p;

	for(int i = 1; i <= n; i ++) {
		f[i] = i;
	}

	for(int i = 1; i <= m + p; i ++) {
		cin >> a[i].u >> a[i].v;
		int fu = find(a[i].u), fv = find(a[i].v);

		if(fu != fv) {// 按时间建生成树
			hb(fu, fv);
			b[a[i].u].push_back(a[i].v);
			b[a[i].v].push_back(a[i].u);
			a[i].vis = 1;
		}
	}

	for(int i = 1; i <= n; i ++) {
		f[i] = i;
	}

	for(int i = 1; i <= n; i ++) {
		if(!dep[i]) {
			dep[i] = 1;
			dfs(i);
		}
	}

	// for(int i = 1; i <= n; i ++) {
	// 	if(dep[i] != dep[fa[i]] + 1) {
	// 		return i;
	// 	}
	// }		

	for(int i = 1; i <= m + p; i ++) {
		if(a[i].vis) {
			if(i <= m) {
				continue;
			}

			cout << "No\n";
			continue;
		}

		int fu = find(a[i].u), fv = find(a[i].v);

		if(fu == fv) {
		}
		else {
			vector <int> v;
			v.clear();

			while(fu != fv) {// 暴力往上跳路径，记录沿途的节点

				if(dep[fu] > dep[fv]) {
					v.push_back(fu);
					fu = find(fa[fu]);
				}
				else if(dep[fv] > dep[fu]){
					v.push_back(fv);
					fv = find(fa[fv]);
				}
				else {
					v.push_back(fu);
					v.push_back(fv);
					fu = find(fa[fu]);
					fv = find(fa[fv]);
				}
			}

			// cout << i << ' ' << fu << '\n';

			for(auto it : v) {// 全部合并到 LCA 上
				// cout << it << ' ';
				f[it] = fu;
				sz[fu] += sz[it];
			}

			// cout << '\n';
		}

		if(i > m) {
			cout << sz[fu] << '\n';
		}
	}

	return 0;
}
```
