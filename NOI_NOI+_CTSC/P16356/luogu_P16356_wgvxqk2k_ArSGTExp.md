感谢这个题向我普及奇奇怪怪的结论。

首先如果不用结论的话需要写一个无敌巨大 ds，嘴巴了一下感觉很赤石。鉴于这个题是闭嘴中学老哥前几天写的所以我进行了一个闭嘴。（免责声明：作者不属于闭嘴中学，对上述文段不负任何责任。）

闭嘴了之后发现闭嘴中学老哥基本上都只写了 <1kb 于是看 sol 发现了这个神秘结论：$\forall x, y, z \in \mathbb{N}^+, 2y > x \rightarrow (x \bmod z)  \leq (x \bmod y) + (y \bmod z)$。证明结论成立可以讨论一下 $y$ 和 $x$ 的大小关系简单得到，不再赘述。

如果上述结论成立，则存在 $n \log V$ 的做法。暴力的做法是 dp，由于你把序列 $v$ 从任何一个地方断开都不会影响后半截的答案，所以可以设 $dp_{p}$ 表示 $p$ 位置为当前序列片段第一个点时的最大答案，那么转移就是枚举下一个点 $p'$ 然后 $dp_p \leftarrow dp_{p'} + a_p \bmod a_{p'}$。根据刚才的结论，我们可以做如下剪枝：当出现 $2a_{p'} > a_p$ 的时候，我们可以确定若 $p'$ 子树内的点在方案中则其本身也一定在 $dp_p$ 的方案中（因为结论指出如果 $y$ 满足条件则 $\forall z$ 插入 $y$ 都更优），于是转移完直接返回即可，不考虑其子树中的点。

这个为什么是 $n \log V$ 的：考虑对于一个点，它会转移到多少个点，假如有 $x_1, x_2$ 可以被它转移其中 $x_1$ 是 $x_2$ 的祖先，那么一定有 $2a_{x_2} \leq a_{x_1}$，所以祖先链上最多有 $\log V$ 个点可以被它转移到，每个点转移 $\log_V$ 次所以是 $n \log V$ 的。

```cpp
#include <iostream>
#include <vector>
#define int long long
using namespace std;
int dp[300010], dep[300010];
int n, L, a[300010];
vector<int> G[300010];
void DP(int p, int fa, int rt) {
	if(dep[p] > dep[rt] + L) return;
	dp[rt] = max(dp[rt], dp[p] + a[rt] % a[p]);
	if(a[p] * 2 > a[rt]) return;
	for(int i = 0; i < G[p].size(); i++) {
		if(G[p][i] == fa) continue;
		DP(G[p][i], p, rt);
	}
}
void dfs(int p, int fa) {
	dep[p] = dep[fa] + 1;
	for(int i = 0; i < G[p].size(); i++) {
		if(G[p][i] == fa) continue;
		dfs(G[p][i], p);
		DP(G[p][i], p, p);
	}
}
signed main() {
	cin >> n >> L;
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 1; i < n; i++) {
		int u, v;
		cin >> u >> v;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	dfs(1, 0);
	cout << dp[1];
	return 0;
}
```
