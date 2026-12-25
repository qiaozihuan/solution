### 题目大意

在一棵包含 $n$ 个节点、边权和为 $sum = \sum w$ 的树上，有 $q$ 次独立询问。每次询问给定起点 $s$、钥匙位置 $k$ 和陷阱位置 $t$。
要求从 $s$ 出发**遍历树上的所有节点**，且在到达 $k$ 拿到钥匙之前**不能经过** $t$。求遍历完所有节点所需的最小总边权花费。若无法完成则输出 `impossible`。

---
#### 1. 全源预处理

以树上的每个节点 $s$（$1 \le s \le n$）作为根节点分别执行一次 DFS：

* 计算任意两点间的距离 $dis_{u,v}$。
* 记录以 $s$ 为根时，节点 $u$ 的 DFS 序进入时间戳 $st_{s,u}$ 和离开时间戳 $ed_{s,u}$。

#### 2. 无解判定（`impossible`）

无法完成遍历的**充要条件**是：以 $s$ 为根时，$k$ 在 $t$ 的子树内，所以我们只需判定是否满足：
$$st_{s,t} \le st_{s,k} \le ed_{s,t}$$
若成立则直接输出 `impossible`。

#### 3. 终点枚举与代价计算

假设遍历完所有节点后，最终停留在节点 $i$（$1 \le i \le n$）：
1. **无限制基础代价**：若无陷阱限制，从 $s$ 出发遍历整棵树并停在 $i$，除了 $s \to i$ 简单路径上的边只需要经过 $1$ 次外，其余所有分支上的边都需要折返，即经过 $2$ 次。因此基础代价为：
$$2sum - dis[s][i]$$
2. **限制产生的额外代价**：为了保证先到达 $k$ 再经过 $t$ 最后再到 $i$，因为要最后到 $i$ 且有限制，所以有额外代价，即：
$$ \Delta = max(0, 2 \times dis_{s,lca(i,t)} - 2 \times dis_{s,lca(i,t,k)})$$
可化简为：
$$\Delta = \max\left(0, dis_{i,t} - dis_{s,t} + dis_{s,k} - dis_{i,k}\right)$$
3. **求解答案**：枚举所有可能的终点 $i \in [1, n]$，取花费的最小值：

$$\text{ans} = \min_{1 \le i \le n} \left\{ 2E - dis_{s,i} + \max\left(0, dis_{i,t} - dis_{s,t} + dis_{s,k} - dis_{i,k}\right) \right\}$$

---

### C++ 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 2005
#define intl int
#define For(i,a,b) for(intl i=a;i<=b;i++)
#define deo(i,a,b) for(intl i=a;i>=b;i--)
intl read() {
	intl x=0,k=1;char ch=getchar();
	while(!isdigit(ch)) {if(ch == '-') k=-1;ch=getchar();}
	while(isdigit(ch)) {x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return x*k;
}
intl n, q, st[N][N], ed[N][N], idx;
long long dis[N][N], sum;
vector<pair<intl,long long>> g[N];
void dfs(intl u,intl fath, intl s) {
	st[s][u] = ++idx;
	for(auto [v, w]:g[u]) {
		if(v == fath) continue;
		dis[s][v] = dis[s][u] + w, dfs(v, u, s);
	}
	ed[s][u] = idx;
}
int main() {
	n = read(), q = read();
	For(i,2,n) {
		intl u = read(), v = read(), w = read();sum += w;
		g[u].push_back({v,w}), g[v].push_back({u,w});
	}
	For(i,1,n) idx = 0, dfs(i,0,i);
	while(q --) {
		intl s = read(), k = read(), t = read();
		long long  ans = 2e18;
		if(st[s][t] <= st[s][k] && st[s][k] <= ed[s][t]) {puts("impossible");continue;}
		For(i,1,n) ans = min(ans, 2*sum - dis[s][i] + max(0ll, dis[t][i] - dis[s][t] + dis[s][k] - dis[k][i]));
		printf("%lld\n", ans);
	}
	return 0;
}
```
### 复杂度分析
* **时间复杂度**：$O(n^2 + qn)$。
* **空间复杂度**：$O(n^2)$。
