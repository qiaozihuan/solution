前言：这道题目细节真的多，而且给的一个重要条件不太容易被看到，非常容易把题目看错，我最后一小时左右才开，看错几次题目就来不及写了。如果今年第二题放这种出题人就【数据删除】了。

考虑枚举 $b_{1}$，容易发现如果 $b_{1}$ 被删掉，其子树内部的点肯定不会被删第二次，因为题目条件是其他子树深度的交集为 $b_{1}$，所以其他的子树要包含 $b_{1}$ 的每个深度，$b_{1}$ 的子树肯定不满足这个条件，于是就有这个结论。

然后你可以发现其他的子树深度都要包含 $b_{1}$ 所在的子树，则对于 $i \ge 2$ 有 $d_{b_{i}} \le d_{b_{1}}$，我推到这时卡了一下，原因是我没看到一个重要条件：$d_{b_{i}} \le d_{b_{i}+1}$，所以 $b$ 数组满足 $d$ 单调不降，所以 $d_{b_{1}}$ 肯定是最小的，前面那个性质又能推出 $d_{b_{1}}$ 是最大的，所以所有 $b_{i}$ 所在深度都相同。

预处理出 $d_{i}$ 和 $t_{i}$ 表示 $i$ 子树内的最大深度，对于每种深度的点分开考虑，可以把相同深度的点存在一个可以维护的容器里面，内部按照 $t$ 值排序，容易发现相同的 $t_{i}$ 贡献相同，求出一个的贡献后乘上个数即可。假设当前枚举的深度为 $x$，枚举到的点子树内最大深度为 $y$。

- 若当前的 $y$ 是 $x$ 里面最大的 $y$，因为要覆盖到最大深度所以只能在一样大的 $y$ 里面选择，设有 $a$ 个 $y$，贡献为 $A_{a}^{k}$ 种方案。

- 否则继续分讨，我们要覆盖所有深度，同时还不能出现一种不在 $b_{1}$ 子树内的深度被其他子树覆盖，于是可以钦定选择一个 $t_{i}$ 与 $y$ 相同的 $i$ 并设为必选，其余任意选，但注意这里很容易算重，因为只有第一个数的位置固定，我们考虑用所有情况减去不合法情况，设有 $a$ 个最大深度大于 $y$ 的和 $b$ 个最大深度大于等于 $y$ 的，贡献为 $(b-a)(A_{b}^{k-1}-A_{a}^{k-1})$ 种方案。

- 然而不一定要钦定必选的，可能选完之后剩的最后一个包含根节点的子树最大深度恰好为 $y$，只有 $a=k-1$ 是这种情况，否则可以归类为前面的，贡献为 $(b-a)A_{k-1}^{k-1}$ 种方案。

吐槽一下，细节真多。

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N = 1e6 + 5;
const int KMod = 998244353;
int n, k, x, dep[N], maxn[N], jc[N], inv[N], ans, minn, last;
vector<int> G[N];
vector<int> vec[N];
struct node{
	int a, b;
};
vector<node> tmp[N];
bool cmp (int x, int y){
	if (maxn[x] != maxn[y]) return maxn[x] < maxn[y];
	return x < y;
}
int qpow(int a, int b, int p){
	int res = 1;
	while(b){
		if(b & 1) res = res * a % p;
		a = a * a % p;
		b >>= 1;
	}
	return res;
}
void dfs (int x, int fa){
	dep[x] = dep[fa] + 1;
	maxn[x] = dep[x];
	minn = max(minn, dep[x]);
	for (int i = 0; i < G[x].size(); ++ i){
		int nxt = G[x][i];
		if (nxt == fa) continue;
		dfs(nxt, x);
		maxn[x] = max(maxn[x], maxn[nxt]);
	}
}
int solve (int a, int b){
	if (! b || ! a || a < b) return 0;
	return jc[a] % KMod * inv[a - b] % KMod;
}
signed main(){
//	freopen("divide4.in", "r", stdin);
//	freopen("divide.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> k;
	for (int i = 2; i <= n; ++ i){
		cin >> x;
		G[x].push_back(i);
	} 
	dfs(1, 0);
	jc[0] = inv[0] = 1;
	for (int i = 1; i <= n; ++ i){
		jc[i] = jc[i - 1] * i % KMod;
		inv[i] = qpow(jc[i], KMod - 2, KMod);
	}
	for (int i = 1; i <= n; ++ i) vec[dep[i]].push_back(i);
	for (int i = 1; i <= minn; ++ i){
		sort(vec[i].begin(), vec[i].end(), cmp);
	}
	for (int i = 2; i <= minn; ++ i){
		last = 0;
		for (int j = vec[i].size() - 1; j >= 0; -- j){
			if ((j > 0 && maxn[vec[i][j]] > maxn[vec[i][j - 1]]) || (! j)){
				if (! last){
					if (vec[i].size() - j > k){
						int pos = solve(vec[i].size() - j, k); 
						ans = (ans + pos) % KMod;
					}
					last = j;
					continue;
				}
				if (last - j >= 2 && vec[i].size() - j >= k + 1){
					int pos = (last - j) % KMod * (solve(vec[i].size() - j - 1, k - 1) - solve(vec[i].size() - last, k - 1) + KMod) % KMod;
					ans = (ans + pos) % KMod;
				} 
				if (vec[i].size() - last == k - 1 && last - j >= 2){
					int pos = (last - j) * jc[k - 1] % KMod;
					ans = (ans + pos) % KMod;
				} 
				last = j;
			}
		}
	} 
	cout << ans % KMod << '\n'; 
	return 0;
}

```
