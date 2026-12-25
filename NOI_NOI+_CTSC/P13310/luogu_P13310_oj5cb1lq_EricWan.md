看见“平方”，再看见“乘积”，让人不禁联想到典典典 [AT_agc013_e](https://www.luogu.com.cn/problem/AT_agc013_e)，于是我考场上兴奋过度读错题了，以为要算所有平方的乘积。

实际上这题算的是每一种颜色的平方的和的乘积，先用乘法分配律把和的乘积拆成乘积的和，我们可以把题目转化为：选择红蓝连通块各一个，每一个连通块内选两个点放不同的球，总方案数的和。

于是可以设计出 DP：（下面的是 DP 状态维度代表的含义）

1. 节点编号，代表计算完子树的答案了（范围 $[1,n]$）；
2. 节点颜色，方便判断是否与父亲是同一个连通块（范围 $\{\color{red}r\color{black},\color{blue}b\color{black}\}$）；
3. 当前节点所在连通块放的球的个数（范围 $\{0,1,2\}$，为了方便，在这一维为 $1$ 时不区分到底是哪一个球）；
4. 是否已经选完了红色连通块（范围 $\{0,1\}$）
5. 是否已经选完了蓝色连通块（范围 $\{0,1\}$）

转移的时候考虑：

1. 孩子不提供有效连通块，和自己不同颜色；
2. 孩子提供有效连通块，和自己不同颜色；
3. 孩子和自己同色。

这三大类转移即可。具体的转移方程太多太多了，可以看代码。

代码是比较长的，随后还会面临若干“卡空间”的问题，原因是栈空间爆炸，自己显式开一个栈模拟 DFS 过程即可。

从设计状态到实现没有思维难度，但是码量大，空间卡得紧，是一个非常麻烦的题。

放代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define mod 998244353
#define M (long long)
int n, dfn[2000005];
char c[2000005];
vector<int> e[2000005], son[2000005];
// 原题 <=> 找一个红色连通块放一个 a 一个 b，找一个蓝色连通块放一个 c 一个 d
int dp[2000005][2][3][2][2];
long long new_dp[2][3][2][2];
void dfs() {
	vector<pair<int, vector<int>::iterator> > sta{{0, e[0].end()}, {1, e[1].begin()}};
	while (sta.size() > 1) {
		if (sta.back().second == e[sta.back().first].end()) {
			dfn[++dfn[0]] = sta.back().first;
			sta.pop_back();
		} else if (*sta.back().second == sta.rbegin()[1].first) {
			++sta.back().second;
		} else {
			son[sta.back().first].push_back(*sta.back().second);
			sta.push_back({*sta.back().second, e[*sta.back().second].begin()});
			sta.rbegin()[1].second++;
		}
	}
}
signed main() {
	cin >> n;
	for (int i = 1, u, v; i < n; i++) {
		cin >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	cin >> c + 1;
	dfs();
	for (int di = 1; di <= n; di++) {
		int id = dfn[di];
		dp[id][0][0][0][0] = dp[id][1][0][0][0] = 1;
		dp[id][0][1][0][0] = dp[id][1][1][0][0] = 1;
		dp[id][0][2][0][0] = dp[id][1][2][0][0] = 1;
		if (c[id] == 'r')
			dp[id][1][0][0][0] = dp[id][1][1][0][0] = dp[id][1][2][0][0] = 0;
		if (c[id] == 'b')
			dp[id][0][0][0][0] = dp[id][0][1][0][0] = dp[id][0][2][0][0] = 0;
		for (int i : son[id]) {
			memset(new_dp, 0, sizeof(new_dp));
			// 是否闭合孩子连通块由自己决定
			for (int C = 0; C <= 1; C++) { // 自己颜色
				int O = 1 - C;
				for (int b = 0; b <= 2; b++) {
					// 变颜色而无用的儿子
					new_dp[C][b][0][0] += M dp[i][O][0][0][0] * dp[id][C][b][0][0];
					new_dp[C][b][0][1] += M dp[i][O][0][0][0] * dp[id][C][b][0][1]
										+ M dp[i][O][0][0][1] * dp[id][C][b][0][0];
					new_dp[C][b][1][0] += M dp[i][O][0][0][0] * dp[id][C][b][1][0]
										+ M dp[i][O][0][1][0] * dp[id][C][b][0][0];
					new_dp[C][b][1][1] += M dp[i][O][0][0][0] * dp[id][C][b][1][1]
										+ M dp[i][O][0][0][1] * dp[id][C][b][1][0]
										+ M dp[i][O][0][1][0] * dp[id][C][b][0][1]
										+ M dp[i][O][0][1][1] * dp[id][C][b][0][0];
					for (int a = 0; a <= b; a++) { // 不变颜色
						new_dp[C][b][0][0] += M dp[i][C][a][0][0] * dp[id][C][b - a][0][0];
						new_dp[C][b][0][1] += M dp[i][C][a][0][0] * dp[id][C][b - a][0][1]
											+ M dp[i][C][a][0][1] * dp[id][C][b - a][0][0];
						new_dp[C][b][1][0] += M dp[i][C][a][0][0] * dp[id][C][b - a][1][0]
											+ M dp[i][C][a][1][0] * dp[id][C][b - a][0][0];
						new_dp[C][b][1][1] += M dp[i][C][a][0][0] * dp[id][C][b - a][1][1]
											+ M dp[i][C][a][0][1] * dp[id][C][b - a][1][0]
											+ M dp[i][C][a][1][0] * dp[id][C][b - a][0][1]
											+ M dp[i][C][a][1][1] * dp[id][C][b - a][0][0];
					}
				}
				// 不变颜色的时候，1+1=2 产生双倍贡献，这里补一倍
				new_dp[C][2][0][0] += M dp[i][C][1][0][0] * dp[id][C][1][0][0];
				new_dp[C][2][0][1] += M dp[i][C][1][0][0] * dp[id][C][1][0][1]
									+ M dp[i][C][1][0][1] * dp[id][C][1][0][0];
				new_dp[C][2][1][0] += M dp[i][C][1][0][0] * dp[id][C][1][1][0]
									+ M dp[i][C][1][1][0] * dp[id][C][1][0][0];
				new_dp[C][2][1][1] += M dp[i][C][1][0][0] * dp[id][C][1][1][1]
									+ M dp[i][C][1][0][1] * dp[id][C][1][1][0]
									+ M dp[i][C][1][1][0] * dp[id][C][1][0][1]
									+ M dp[i][C][1][1][1] * dp[id][C][1][0][0];
			}
			for (int b = 0; b <= 2; b++) { // 闭合孩子连通块，且孩子连通块有用
				new_dp[0][b][0][1] += M dp[i][1][2][0][0] * dp[id][0][b][0][0];
				new_dp[0][b][1][1] += M dp[i][1][2][1][0] * dp[id][0][b][0][0];
				new_dp[0][b][1][1] += M dp[i][1][2][0][0] * dp[id][0][b][1][0];
				new_dp[1][b][1][0] += M dp[i][0][2][0][0] * dp[id][1][b][0][0];
				new_dp[1][b][1][1] += M dp[i][0][2][0][1] * dp[id][1][b][0][0];
				new_dp[1][b][1][1] += M dp[i][0][2][0][0] * dp[id][1][b][0][1];
			}
			for (int c = 0; c <= 1; c++)
				for (int b = 0; b <= 2; b++)
					for (int rb = 0; rb <= 1; rb++)
						for (int bb = 0; bb <= 1; bb++)
							dp[id][c][b][rb][bb] = new_dp[c][b][rb][bb] % mod;
		}
	}
	cout << (M dp[1][1][2][1][0] + dp[1][1][0][1][1] + dp[1][0][2][0][1] + dp[1][0][0][1][1]) % mod << endl;
	return 0;
}
```
