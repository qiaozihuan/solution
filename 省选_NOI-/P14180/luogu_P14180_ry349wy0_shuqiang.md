先特判掉 $n \le 3$ 的情况。

考虑每次操作都归位一个数字。

先预处理每个数字所在位置，再遍历数组：
- 如果这个位置前面有大于等于两个数，就可以把前面的数字移到后面，比如 5 3 1 2 4，第一个数字为 $1$，就可以变为 1 5 3 2 4。
- 如果前面没有数字，那就不用管。
- 如果前面有 $1$ 个数字，就把这个数字和后面的数字往前移动一个位置，比如 5 1 3 2 4 第一个数字为 $1$，就可以变为 1 3 5 2 4。

然后到最后两个数字就无法处理了。

此时如果最后两个数字和目标一样，就不用管，否则由于此时长度一定大于等于 $4$，假设当前序列为 1 2 4 3，需要改成 1 2 3 4，可以这么处理：
- 将 1 2 移到 4 后面变为 4 1 2 3。
- 将 1 2 3 移到 4 前面变为 1 2 3 4。

显然最多用了 $\max\{n,m\}$ 步。

:::success[参考代码]
```cpp
#include<iostream>
#include<vector>
#include<map>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>

using namespace std;
using namespace __gnu_pbds;

const int N = 5e4 + 10;
int t, h, n, m, a[N], b[N], p[N];
map<int, int> mp; map<int, vector<int> > mp2;
tree<pair<int, int>, null_type, less<pair<int, int> >, rb_tree_tag, tree_order_statistics_node_update> tr;

struct pii{
	int l, r, k;
};
vector<pii> ans;

int main(){
	cin >> t >> h;
	while(t--){
		cin >> n >> m;
		mp.clear(); mp2.clear();
		ans.clear(); tr.clear();
		for(int i = 1; i <= n; i++){
			cin >> a[i]; mp[a[i]]++;
		}
		for(int i = 1; i <= m; i++){
			cin >> b[i]; mp[b[i]]--;
			mp2[b[i]].push_back(i);
		}
		bool fg = 0;
		for(auto i: mp){
			if(i.second != 0) fg = 1;
		}
		if(fg){
			cout << -1 << '\n';
			continue;
		}
		if(n <= 2){
			if(a[1] == b[1] && a[2] == b[2]){
				cout << 0 << '\n';
			}
			else cout << -1 << '\n';
		}
		else if(n <= 3){
			if(a[1] == b[1] && a[2] == b[2] && a[3] == b[3]){
				cout << 0 << '\n';
			}
			else if(a[1] == b[3] && a[2] == b[1] && a[3] == b[2]){
				cout << 1 << '\n';
				cout << 2 << ' ' << 3 << ' ' << 0 << '\n';
			}
			else if(a[1] == b[2] && a[2] == b[3] && a[3] == b[1]){
				cout << 1 << '\n';
				cout << 1 << ' ' << 2 << ' ' << 1 << '\n';
			}
			else cout << -1 << '\n';
		}
		else{
			for(int i = 1; i <= n; i++){
				int tp = mp2[a[i]].back();
				mp2[a[i]].pop_back();
				a[i] = tp;
			}
			for(int i = 1; i <= n; i++) p[a[i]] = i;
			for(int i = 1; i <= n; i++) tr.insert({p[i], i});
			for(int i = 1; i <= n-2; i++){
				int ps = tr.order_of_key({p[i], i});
				if(ps == 0){
					tr.erase({p[i], i});
				}
				else if(ps >= 2){
					ans.push_back({i, i+ps-1, i});
					tr.erase({p[i], i});
				}
				else{
					ans.push_back({i+1, i+2, i-1});
					tr.erase({p[i], i});
					int num1 = (*tr.begin()).second;
					tr.erase(tr.begin());
					int num2 = (*tr.begin()).second;
					tr.erase(tr.begin());
					swap(p[num1], p[num2]);
					tr.insert({p[num1], num1});
					tr.insert({p[num2], num2});
				}
			}
			if((*tr.begin()).second != n-1){
				ans.push_back({n-3, n-2, n-3});
				ans.push_back({n-2, n, n-4});
				
			}
			cout << ans.size() << '\n';
			for(auto i: ans) cout << i.l << ' ' << i.r << ' ' << i.k << '\n';
		}
	}
	return 0;
}
```
:::
