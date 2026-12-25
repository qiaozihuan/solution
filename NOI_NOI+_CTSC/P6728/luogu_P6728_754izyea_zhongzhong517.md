模拟赛 T2，场上差一点切掉的紫题。

首先看到题目就能很快发现只需要把字典序前 $k$ 的子序列直接枚举出来就行了。于是，我们得到一个错误的做法，跑一遍 DFS，每一层后面按数从小到大接上后面的数，当没数可选或已经选完 $k$ 个的时候结束。

大样例一测，立马发现问题。
```
15 14952 31 10007
1 1 3 2 3 1 2 2 2 1 3 2 3 2 1
```
这组大样例中，`1 1` 这个子序列出现了 $10$ 次，可是原来的解法只能算 $4$ 次，这是因为重复节点需要一起更新。所以又得到一个版本，把所有相同的子序列绑进一个 vector，然后枚举每个数，能加进去就加，放在一起转移（这就是我赛场代码，还以为能过），然后就能成功收获 88pts，MLE。

我们会发现有很多无用的点，什么都加不进去。这些点可以使用倍增法直接跳过去，不知道为什么就过了。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int n, k, b, m, cnt, tot, lg[1000005], lsh[1000005], a[1000005], w[1000005], st[1000005][25];
vector<int> num[1000005];
void dfs(vector<int> v, int h){
	if(cnt > k) return;
	for(int i = 1; i <= tot; i++){
		for(int j = lg[tot]; j >= 0; j--){
			if(i + (1 << j) - 1 <= tot && st[i][j] <= v[0]) i += (1 << j);
		}
		if(i > tot) break;
		int pos = upper_bound(num[i].begin(), num[i].end(), v[0]) - num[i].begin();
		vector<int> tmp;
		for(int nxt = pos; nxt < num[i].size(); nxt++){
			for(auto j : v){
				if(num[i][nxt] <= j) break;
				w[++cnt] = (h * b + lsh[i]) % m;
				if(cnt > k) return;
				tmp.push_back(num[i][nxt]);
			}
		}
		if(!tmp.empty()) dfs(tmp, w[cnt]);
	}
}
signed main(){
	cin.tie(0) -> sync_with_stdio(0);
	cin >> n >> k >> b >> m;
	for(int i = 1; i <= n; i++){
		cin >> a[i];
		lsh[i] = a[i];
	}
	sort(lsh + 1, lsh + n + 1);
	tot = unique(lsh + 1, lsh + n + 1) - (lsh + 1);
	for(int i = 2; i <= tot; i++) lg[i] = lg[i / 2] + 1;
	for(int i = 1; i <= n; i++){
		a[i] = lower_bound(lsh + 1, lsh + tot + 1, a[i]) - lsh;
		num[a[i]].push_back(i);
		st[a[i]][0] = i;
	}
	for(int len = 1; len <= lg[tot]; len++){
		for(int i = 1; i + (1 << len) - 1 <= tot; i++){
			st[i][len] = max(st[i][len - 1], st[i + (1 << len - 1)][len - 1]);
		}
	}
	vector<int> v;
	v.push_back(0);
	dfs(v, 0);
	for(int i = 1; i <= k; i++) cout << w[i] << "\n";
	return 0;
}
```
