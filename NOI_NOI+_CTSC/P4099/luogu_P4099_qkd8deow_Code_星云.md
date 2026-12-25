题目简意：有一颗树状 DAG，求其拓扑序数量。

先无视限制方向做，此时图为一棵树。又由于拓扑序是一个序列，因此我们设置状态 $f_{u,i}$ 表示在 $u$ 的子树中，$u$ 在该子树的拓扑序上的位置为 $i$。

然后考虑用其子树做刷表法。设起一个子节点的状态为 $f_{v,k}$，那么该子节点的贡献为 $f_{u,i}\  \times f_{v,k} \ \times V$，目标状态为 $f_{u,i+j}$，$V$ 表示转移时的组合贡献。（$j$ 后文提及）

此时添加对限制方向的考虑。若 $u$ 在 $v$ 的前面，且令 $j$ 表示在 $v$ 子树中选了 $j$ 个点在新拓扑序上放在 $u$ 的前面。那么此时的组合贡献 $V = C_{i + j -1} ^ {j}\times C_{size_u+size_v-i-j}^{size_v-j}$，意义即为在新拓扑序 $u$ 的前面（有 $i + j - 1$ 个数）选 $j$ 个放 $v$ 中的那些点，在 $u$ 的后面意义同理。
此时 $i,j$ 都需要枚举，且 $j$ 的范围是 $(0,k - 1)$，而由于

$\sum_{i = 1}^{size_u}\sum_{k = 1}^{size_v}\sum_{j = 0}^{k-1}$ 

$= \sum_{i = 1}^{size_u}\sum_{k = 1}^{size_v}\sum_{j = 0}^{size_v-1}[j<k]$ 

$= \sum_{i = 1}^{size_u}\sum_{j = 0}^{size_v-1}\sum_{k = 1}^{size_v}[k>j]$

$= \sum_{i = 1}^{size_u}\sum_{j = 0}^{size_v-1}pre_{size_v}-pre_{j}$

因此 $k$ 可以通过前缀和处理，总复杂度 $O(n^2)$。然后 $v$ 在 $u$ 后面的情况同理，只是 $j$ 的范围变到了 $(k,size_v)$，也可以这样处理。

```cpp
#include<cstdio>
#include<cstring>
#include<iostream>
#include<cmath>
#include<algorithm>
using namespace std;
#define int long long

int t;
const int N = 2005;
const int mod = 1e9 + 7;
struct edges{
	int to, next, w;
};
edges edge[2 * N];
int n, size[N], f[N][N], cnt = 0, head[N], g[N];

namespace math{
	int C[N][N];
	void init(){
		C[0][0] = 1;
		for(int i = 1; i <= N - 5; i ++){
		    C[i][0] = 1;
		    for(int j = 1; j <= i; j ++)
		        C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % mod;
		}
	}
};
using namespace math;

void dfs(int u, int fa){
	size[u] = 1; f[u][1] = 1;
	for(int i = head[u]; ~ i; i = edge[i].next){
		int v = edge[i].to, w = edge[i].w;
		if(v == fa) continue;
		dfs(v, u);
		for(int i = 1; i <= size[u]; i ++){
			g[i] = f[u][i];
			f[u][i] = 0;
		}
		if(w){
			for(int i = 1; i <= size[u]; i ++)
			  for(int j = 0; j < size[v]; j ++)
			    f[u][i + j] = (f[u][i + j] + C[i + j - 1][j] * C[size[u] + size[v] - i - j][size[v] - j] % mod * g[i] % mod * (f[v][size[v]] - f[v][j] + mod) % mod) % mod;
		}else{
			for(int i = 1; i <= size[u]; i ++)
			  for(int j = 1; j <= size[v]; j ++)
			    f[u][i + j] = (f[u][i + j] + C[i + j - 1][j] * C[size[u] + size[v] - i - j][size[v] - j] % mod * g[i] % mod * f[v][j] % mod) % mod;
		}
		size[u] += size[v];
	}
	for(int i = 1; i <= size[u]; i ++) f[u][i] = (f[u][i - 1] + f[u][i]) % mod;
}
void add_edge(int u, int v, int w){
	edge[++ cnt].to = v;
	edge[cnt].next = head[u];
	edge[cnt].w = w;
	head[u] = cnt;
}
void work(){
	memset(head, -1, sizeof head);
	scanf("%lld", &n);
	for(int i = 1; i < n; i ++){
		int u, v; char c; 
		cin >> u >> c >> v; 
		u ++; v ++;
		add_edge(u, v, c == '<');
		add_edge(v, u, c == '>');
	}
	dfs(1, 0);
	printf("%lld\n", f[1][n]);
	memset(f, 0, sizeof f);
	memset(size, 0, sizeof size);
	cnt = 0;
}
signed main(){
	init();
	scanf("%lld", &t);
	while(t --) work();
	return 0;
}
```
