感觉和 [CF2150E2](https://codeforces.com/contest/2150/problem/E2) 差不多，只不过这题是有一个出现了两次。
#### 思路
很显然的进行分治，考虑每次将序列分成两半，长度为 $l,r$。

对于左区间查询当前所有值，将存在的元素个数即作 $a$。

-  $a\lt l$，即左区间有重复元素，递归左区间。
-  此时 $a=l$，查询左区间内的元素是否在右区间内出现过，若有直接返回。
-  否则递归右区间。

如果是每次二分区间，则会发现答案比上限 $260$ 多那么几次，考虑怎么优化。

和 [P10786](https://www.luogu.com.cn/problem/P10786) 一样，用 DP 计算最优交互，就不列出来了。

~~感觉其实随机的话，重复元素不在同一区间的概率挺大的。~~

::::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
int dp[105], g[105];

bool chiedi(vector<int> s, int x);
int dfs(int l, int r, vector<int> vec){
	if(r - l == 1) return vec[0];
	int mid = l + g[r - l + 1] - 1;
	vector<int> ask;
	for( int i = l; i <= mid; i++ ) ask.emplace_back(i);
	vector<int> x, y;
	for( auto i : vec ){
		if(chiedi(ask, i)) x.emplace_back(i);
		else y.emplace_back(i);
	}
	if(x.size() < mid - l + 1) return dfs(l, mid, x);
	ask.clear();
	for( int i = mid + 1; i <= r; i++ ) ask.emplace_back(i); 
	for( auto i : x ){
		if(chiedi(ask, i)) return i;
	}
	return dfs(mid + 1, r, y);
}
int delibera(int n){
	vector<int> vec;
	for( int i = 0; i < n; i++ ) vec.emplace_back(i);
	memset(dp, 0x3f, sizeof(dp));
	dp[2] = dp[1] = 0;
	for( int i = 3; i <= n + 1; i++ ){
		for( int j = 1; j < i; j++ ){
			int x = max(dp[j] + i - 1, dp[i - j] + i - 1 + j);
			dp[i] = min(dp[i], x);
			if(dp[i] == x) g[i] = j;
		}
	}
	return dfs(0, n, vec);
}
```

::::
