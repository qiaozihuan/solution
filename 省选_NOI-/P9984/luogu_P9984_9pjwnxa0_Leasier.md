注意到题给过程实际上就是 **Prim**。

但 Prim 不太方便我们讨论，考虑更为常见的 **Kruskal**。

Kruskal 的过程即按边权从小到大加边，每次合并两个联通块。

考虑建出重构树，设编号为 $i$ 的边 $(u, v)$ 导致了当前的合并：

- 对于 $u$ 所在联通块内的点，其序列在原有基础上加上 $i$，再加上 $v$ 在其联通块内的序列。
- 对于 $v$ 所在联通块内的点，其序列在原有基础上加上 $i$，再加上 $u$ 在其联通块内的序列。

所谓“序列拼接”操作，其本质是给所求的 hash 值乘 $k$ 加 $b$。这样的标记具有结合律，且是容易合并的。

于是我们在并查集的**边**上打标记，路径压缩时合并标记即可，这样我们也可以做到动态查询 $u, v$ 原有序列的 hash 值。

时间复杂度为 $O(n \log n)$。

代码：
```cpp
#include <stdio.h>

typedef long long ll;

typedef struct Info_tag {
	ll k;
	ll b;
	Info_tag(){}
	Info_tag(ll k_, ll b_){
		k = k_;
		b = b_;
	}
} Info;

const int mod = 1e9 + 7;
int root[400007];
Info info[400007];

Info operator +(const Info a, const Info b){
	return Info(a.k * b.k % mod, (a.b * b.k % mod + b.b) % mod);
}

void operator +=(Info &a, const Info b){
	a = a + b;
}

inline void init(int n, int m){
	for (int i = 1; i <= n; i++){
		root[i] = i;
		info[i] = Info(1, 0);
	}
}

int get_root(int x){
	if (root[x] == x) return x;
	int ans = get_root(root[x]);
	info[x] += info[root[x]];
	return root[x] = ans;
}

int main(){
	int n, m, id;
	scanf("%d %d", &n, &m);
	id = n;
	init(n * 2 - 1, n - 1);
	for (int i = 1; i <= m; i++){
		int u, v, root_u, root_v;
		scanf("%d %d", &u, &v);
		root_u = get_root(u);
		root_v = get_root(v);
		if (root_u != root_v){
			Info cur(10, i), p = info[v], q = info[u];
			root[root_u] = root[root_v] = ++id;
			info[root_u] = cur + p;
			info[root_v] = cur + q;
		}
	}
	for (int i = 1; i <= n; i++){
		get_root(i);
		printf("%lld\n", info[i].b);
	}
	return 0;
}
```
