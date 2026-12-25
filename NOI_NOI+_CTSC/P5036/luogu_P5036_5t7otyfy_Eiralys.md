一道很水的紫题，很久之前就想写掉了喵。
# 题意
简单来讲，就是让我们求满足要求的联通块个数的最大值。
## 思路
看到题意后不难联想到最小生成树，鉴于 kruskal 较另外两种算法在这题中更容易实现，我们使用 kruskal 解决。
- 对于边数，我们不难发现这其实类似埃氏筛的过程，所以总边数应为 $\sum_{i = 1}^{n} \left\lfloor \frac{n}{i} \right\rfloor \approx n \log n$ ， 所以 `sort` 一下的时间复杂度为 $O(\text 能过)$ 。
- 对于排序，要使联通块个数最大，我们就要令每条边连接的节点颜色尽量不同，因而在连边的时候我们设边权为节点颜色是否不同，排序时异色优先，剩下的照着题意即可。
### Code
```cpp
#include <bits/stdc++.h>

constexpr int N = 5e5 + 5, M = 1e7 + 5;
int c[N], fa[N];
struct Node{
	int u, v, w;
} a[M];
int find(int x){
	return fa[x] == x ? x : fa[x] = find(fa[x]);
}
signed main(){
	std::ios::sync_with_stdio(0), std::cin.tie(0), std::cout.tie(0);
    int n;
	std::cin >> n;
	for(int i = 1; i <= n; ++i) std::cin >> c[i], fa[i] = i;
    int cnt = 0;
	for(int i = 1; i <= n; ++i) for(int j = i * 2; j <= n; j += i) a[++cnt] = {i, j, c[i] == c[j]};
	std::sort(a + 1, a + cnt + 1, [](const Node &x, const Node &y){
        return x.w == y.w ? x.u + x.v == y.u + y.v ? std::min(x.u, x.v) < std::min(y.u, y.v) : x.u + x.v < y.u + y.v : x.w < y.w;
    });
    int tot = 0;
	for(int i = 1; i <= cnt; ++i){
		int u = find(a[i].u), v = find(a[i].v);
		if(u != v){
			fa[u] = v;
			++tot;
			std::cout << a[i].u << ' ' << a[i].v << '\n';
			if(tot == n - 1) break;
		}
	}
	return 0;
}
```
