**考察：分治、哈希。**

首先，$O(nq)$ 的算法是平凡的。

考虑我们多计算了什么东西。

我们发现，对于固定的点 $u$，$1$ 到 $u$ 的路径组成的风景序列是唯一的。也就是说，枚举 $q$ 个询问是没有必要的，可以匹配的路径在知道 $len$ 的条件下可以直接算出。

进一步思考，我们可以按照 $len$ 分类。对于所有 $len$ 相同的一组询问，直接 dfs 跑暴力算法。巧妙之处在于，我们提前钦定了一些信息，使得匹配的过程变为了单次哈希。

而卡满的询问又因为 $\sum m \le 10^6$，不超过根号级别。

时间复杂度 $O(\sum n\sqrt q)$。

::::success[代码]
```cpp line-numbers
#include <ext/pb_ds/assoc_container.hpp>
#include<bits/stdc++.h>
#define endl '\n'
#define MSOD

using namespace std;
using namespace __gnu_pbds;
using ll = long long;
using ull = unsigned long long;

const int N = 1e5 + 5;
const ull P = 212370440130137957;

int n, q, gt, top;
int a[N], f[N], g[N], stk[N], f1[N], g1[N], id[N], dep[N], dfn[N * 2], ans[N];
ull pw[N] = {1}, hsh[N], H[N];
vector<int> T[N], Q[N];
gp_hash_table<ull, int> mp;
void init(int u, int d) {
	H[u] = H[d] * P + a[u], dep[u] = dep[d] + 1;
	dfn[++ gt] = u;
	for(auto v : T[u]) {
		if(v != d) init(v, u);
	}
	dfn[++ gt] = u;
	return;
}
void TEST() {
	cin>>n>>q;
	top = gt = 0;
	fill(ans + 1, ans + q + 1, 0);
	fill(hsh + 1, hsh + q + 1, 0);
	fill(H + 1, H + n + 1, 0);
	for(int i = 1 ; i <= n ; i ++) T[i].clear(), Q[i].clear();
	for(int i = 1 ; i <= n ; i ++) cin>>a[i], pw[i] = pw[i - 1] * P;
	for(int i = 1 ; i < n ; i ++) {
		int u, v;
		cin>>u>>v;
		T[u].push_back(v);
		T[v].push_back(u);
	}
	init(1, 0);
	for(int i = 1 ; i <= q ; i ++) {
		int m;
		cin>>m;
		for(int j = 1 ; j <= m ; j ++) {
			int x;
			cin>>x;
			hsh[i] = hsh[i] * P + x; 
		} 
		if(m <= n) Q[m].push_back(i);
	}
	for(int i = 1 ; i <= n ; i ++) {
		if(!Q[i].empty()) {
			mp.clear();
			for(auto j : Q[i]) mp[hsh[j]] = j;
			for(int j = 1 ; j <= gt ; j ++) {
				if(stk[top] == dfn[j]) {
					if(f1[top] != -1) f[id[top]] = f1[top], g[id[top]] = g1[top];
					top --;
				} else {
					stk[++ top] = dfn[j];
					f1[top] = g1[top] = -1;
					if(dep[dfn[j]] >= i) {
						ull cr = H[dfn[j]] - H[stk[top - i]] * pw[i];
						id[top] = mp[cr];
						if(id[top] && dep[dfn[j]] - dep[g[id[top]]] >= i) {
							f1[top] = f[id[top]], g1[top] = g[id[top]];
							g[id[top]] = dfn[j], f[id[top]] ++;
							ans[id[top]] = max(ans[id[top]], f[id[top]]);
						}
					}
				}
			}
		}
	}
	mp.clear();
	for(int i = 1 ; i <= n ; i ++) {
		for(auto j : Q[i]) mp[hsh[j]] = max(mp[hsh[j]], ans[j]);
	}
	for(int i = 1 ; i <= q ; i ++) cout<<mp[hsh[i]]<<endl;
	return;
} 

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
::::
