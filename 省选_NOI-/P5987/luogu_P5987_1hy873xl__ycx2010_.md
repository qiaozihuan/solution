### 思路

首先容易发现横纵都是相互独立的，于是问题变为给定 $n$ 个线段 $(l,r)$，每个线段可以不变或者变为补集 $(0,l) \cup (r,M)$。

对坐标离散化，然后枚举所有不包含节点的小段，由于每一条线段要么在当前状态下包含此小段，要么在补集状态下包含，所以所有线段的状态一定是固定的。

两个不同的小段能相加，当且仅当它们的线段的状态一致，所以我们要采用哈希，设当前端为 $s$，被一条线段 $l$ 包含表示为 $s\in l$，则其哈希值为 $hash(s)=\bigoplus_{i=1}^n [s \in l_i] val_i$（其中 $val_i$ 为随机生成的值）。

然后用 map 维护相同哈希值的小段的权值和。

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int N = 1000010;
int n, X, Y;
ll change[N];
vector<pair<int, int>> EX, EY;

int solve(vector<pair<int, int>> E, int m) {
	memset(change, 0, sizeof change);
	vector<int> v;
	for (auto i : E) v.push_back(i.first), v.push_back(i.second);
	v.push_back(0), v.push_back(m);
	sort(v.begin(), v.end());
	v.erase(unique(v.begin(), v.end()), v.end());
	unordered_map<ll, int> ma, ma2;
	for (int i = 0; i < v.size(); i ++ ) ma[v[i]] = i;
	for (auto &i : E) {
		ll val = 1ll * rand() * rand() * rand() * rand();
		i.first = ma[i.first], i.second = ma[i.second];
		change[i.second] ^= val;
		change[i.first] ^= val;
	}
	ll r = 0;
	int ans = 0;
	for (int i = 0; i < v.size() - 1; i ++ ) {
		r ^= change[i];
		ma2[r] += v[i + 1] - v[i];
		ans = max(ans, ma2[r]);
	}
	return ans;
}

int main() {
	srand(time(0));
	scanf("%d%d%d", &n, &X, &Y);
	for (int i = 1; i <= n; i ++ ) {
		int x1, y1, x2, y2;
		scanf("%d%d%d%d", &x1, &y1, &x2, &y2);
		if (x1 > x2) swap(x1, x2);
		if (y1 > y2) swap(y1, y2);
		EX.push_back({x1, x2});
		EY.push_back({y1, y2});
	}
	sort(EX.begin(), EX.end());
	sort(EY.begin(), EY.end());
	int xlen = solve(EX, X);
	int ylen = solve(EY, Y);
	printf("%lld\n", 1ll * xlen * ylen);
	return 0;
}
```
