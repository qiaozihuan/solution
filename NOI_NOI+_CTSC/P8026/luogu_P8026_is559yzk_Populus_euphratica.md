只用考虑连通性问题，自然而然就想到了并查集，但是还需要考虑如何判断是否在 $d$ 张图里面都联通。

可以考虑对于每个点建立一个哈希，哈希表示在第 $i$ 张图中，这个点的在并查集里面的父亲是谁。

如果两个点在 $d$ 张图中都是联通的，那么这两个点的哈希值就应该相同。

是否相同用一个 $map$ 就可以维护，具体维护可以见代码，还需要考虑的是并查集的合并问题。

路径压缩显然不行，这会导致我们的哈希错误，那么考虑启发式合并，将并查集以启发式合并的方法合并。

这里并不卡哈希，带权和哈希也可通过。

时间复杂度为 $O(nd \log n)$。

```
#include<bits/stdc++.h>
#define int unsigned long long
using namespace std;
int d, n, m;
int ans;
const int Maxn = 210, Maxm = 5010, mod = 998244353;
vector<int> son[Maxn][Maxm];
int fa[Maxn][Maxm];
int Hash[Maxm], sum[Maxm];
unordered_map<int, int> mp;
void add(int x){
	int s = mp[x];
	// cout << x << " " << s << '\n';
	ans += 2 * s + 1;
	mp[x]++;
}
void del(int x){
	int s = mp[x];
	ans -= 2 * s - 1;
	mp[x]--;
}
signed main(){
	mt19937_64 rng(std :: random_device{}());
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> d >> n >> m;
	for(int i = 1 ; i <= d ; i++) Hash[i] = rng() % mod;
	for(int i = 1 ; i <= d ; i++){
		for(int j = 1 ; j <= n ; j++){
			fa[i][j] = j;
			son[i][j].push_back(j);
			sum[j] += j * Hash[i];
		}
	}
	for(int i = 1 ; i <= n ; i++) add(sum[i]);
	while(m--){
		int x, y, k;
		cin >> x >> y >> k;
		x = fa[k][x], y = fa[k][y];
		if(x == y){
			cout << ans << '\n';
			continue;
		}
		if(son[k][x].size() < son[k][y].size()) swap(x, y);
		for(auto to : son[k][y]){
			del(sum[to]);
			sum[to] += (x - y) * Hash[k];
			son[k][x].push_back(to);
			fa[k][to] = x;
			add(sum[to]);
		}
		son[k][y].clear();
		cout << ans << '\n';
	}
	return 0;
}
```
