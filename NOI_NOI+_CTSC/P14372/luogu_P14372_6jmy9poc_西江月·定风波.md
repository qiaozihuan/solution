被这个题恶心到了。常数大就好欺负是不是？用 STL 就活该被折磨一下午是不是？

可以发现，$Y$ 的和并不大，考虑根号分治。

如果 ban 掉了 $\ge \sqrt{N}$ 个点，这样的询问不会超过 $\sqrt{N}$ 次，可以暴力跑拓扑排序算。

如果 ban 了不到 $\sqrt{N}$ 个点，那么前 $\sqrt{N}$ 大一定会出现至少一个。而前 $\sqrt{N}$ 大的预处理一定是 $\sqrt{N}$ 的。拓扑的时候可以直接归并。

然后拓扑的时候如果用 `set+map`，且常数比较大，就死透了。甚至 `vector+gp_hash_table` 都卡不过去。。。必须开个全局数组去重打标记。

查询的时候拿个 `set` 存 `ban` 掉的也会慢，但是影响没有特别大。

然后阈值不要直接取 $\sqrt{N}$，调块长，靠评测机波动卡一卡或许就能过了。

代码特别丑。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
using namespace std;
using namespace __gnu_pbds;
int n, m, q, B = 233, ind[100005], oud[100005], f[100005];
bool us[100005];
vector<int> G[100005], iG[100005];
set<int> ban;
vector< pair<int, int> > vec[100005];
queue<int> Q;
bool exi[100005];
void The_Chariot(){
	for (int i = 1; i <= n; i++){
		vec[i].emplace_back(make_pair(0, i));
		if (!ind[i])
			Q.push(i);
	}
	while (!Q.empty()){
		int u = Q.front();
		Q.pop();
		//mp[u].clear();
		for (auto v : G[u]){
			static vector< pair<int, int> > tmp, ttmp;
			tmp.clear();
			ttmp.clear();
			for (auto awa : vec[u]){
				tmp.emplace_back(make_pair(awa.first + 1, awa.second));
			//	cerr << u << " " << awa.second << " " << awa.first << "\n";
			///	if (mp[v][awa.second] < awa.first + 1){
			//		mp[v][awa.second] = awa.first + 1;
				//	while (mp[v].size() > B){
					//	auto qwq = make_pair((*S[v].begin()).second, (*S[v].begin()).first);
					//	mp[v].erase(qwq.first);
					//	S[v].erase(S[v].begin());
				//	}
			//	}
			}
		//	for (auto awa : mp[v])
		//		tmp.emplace_back(make_pair(awa.second, awa.first));
		//	reverse(tmp.begin(), tmp.end());
			int pos = 0, ppos = 0;
		//	sort(tmp.begin(), tmp.end());
			//cerr << tmp.size() << "\n";
			for (int i = 1; ttmp.size() < B; i++){
				if (pos >= tmp.size() && ppos >= vec[v].size())
					break;
				else if (pos >= tmp.size()){
					if (!exi[vec[v][ppos].second])
						ttmp.emplace_back(vec[v][ppos]);
					exi[vec[v][ppos].second] = 1;
					ppos++;
				}else if (ppos >= vec[v].size()){
					if (!exi[tmp[pos].second])
						ttmp.emplace_back(tmp[pos]);
					exi[tmp[pos].second] = 1;
					pos++;
				}else if (tmp[pos] > vec[v][ppos]){
					if (!exi[tmp[pos].second])
						ttmp.emplace_back(tmp[pos]);
					exi[tmp[pos].second] = 1;
					pos++;
				}else{
					if (!exi[vec[v][ppos].second])
						ttmp.emplace_back(vec[v][ppos]);
					exi[vec[v][ppos].second] = 1;
					ppos++;
				}
			}
			vec[v] = ttmp;
			for (auto aaa : vec[v])
				exi[aaa.second] = 0;
		//	cout << v << "\n";
		//	for (auto uu : vec[v])
		//		cout << "(" << uu.first << ", " << uu.second << ") ";
		//	cout << "\n";
			//mp[v].clear();
			ind[v]--;
			if (!ind[v])
				Q.push(v);
		}
	}
}
void itopo(int tar){
	for (int i = 1; i <= n; i++){
		ind[i] = oud[i];
		f[i] = 0;
		us[i] = 0;
	}
	us[tar] = 1;
	for (int i = 1; i <= n; i++){
		if (!ind[i])
			Q.push(i);
	}
	while (!Q.empty()){
		int u = Q.front();
		Q.pop();
		for (auto v : iG[u]){
			if (us[u])
				f[v] = max(f[v], f[u] + 1);
			us[v] |= us[u];
			ind[v]--;
			if (!ind[v])
				Q.push(v);
		}
	}
}
int main(){
//	freopen("awa(2).in", "r", stdin);
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> m >> q;
	for (int i = 1; i <= m; i++){
		int u, v;
		cin >> u >> v;
		G[u].emplace_back(v);
		iG[v].emplace_back(u);
		ind[v]++;
		oud[u]++;
	}
	The_Chariot();
	while (q--){
		int s, awa;
		ban.clear();
		cin >> s >> awa;
		if (awa > B){
			for (int i = 1; i <= awa; i++){
				int x;
				cin >> x;
				ban.insert(x);
			}
			itopo(s);
			int ans = -1;
			for (int i = 1; i <= n; i++){
				if (ban.find(i) == ban.end() && us[i])
					ans = max(ans, f[i]);
			}
			cout << ans << "\n";
		//	if (ans == -1)
		//		cout << ">>>>" << 1000 - q << "\n";
		}else{
			for (int i = 1; i <= awa; i++){
				int x;
				cin >> x;
				ban.insert(x);
			}
			int ans = -1;
			for (auto u : vec[s]){
				if (ban.find(u.second) == ban.end())
					ans = max(ans, u.first);
			}
			cout << ans << "\n";
		}
	}
	return 0;
}
```
