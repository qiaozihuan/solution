# [传送门](https://www.luogu.com.cn/problem/P16145)

# 思路

线段树合并是困难的，因此考虑怎么不用线段树合并。

对于每个点 $i$，我们使用一个可重集 $S_i$ 维护这个点一些信息。

具体的，$S_i$ 中从小到大排列后的第 $j$ 个数表示在 $i$ 的子树内选 $j$ 个点时这些点权值最大值最小是多少。

对于每个点 $i$，首先显然可以将它儿子的集合全部合并到 $i$ 的集合内。然后我们找集合内第一个大于等于 $v_i$ 的数，将其替换为 $v_i$。

最终的答案就是 $S_1$ 的大小。

# 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
int n;
int a[1000005];
vector<int> v[1000005];
multiset<int> s[1000005];
void dfs(int x){
	for(auto y:v[x]){
		dfs(y);
		if(s[x].size()<s[y].size()){
			swap(s[x],s[y]);
		}
		for(auto z:s[y]){
			s[x].insert(z);
		}
		s[y].clear();
	}
	auto it = s[x].lower_bound(a[x]);
	if(it!=s[x].end()){
		s[x].erase(it);
	}
	s[x].insert(a[x]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for(int i=1;i<=n;i++){
		int x;
		cin >> a[i] >> x;
		if(x){
			v[x].push_back(i);
		}
	}
	dfs(1);
	cout << s[1].size();
	return 0;
}
```
