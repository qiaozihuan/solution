更简单的解法。

考虑怎么用比较少的数搞出 $2^{\lfloor\log_2 n\rfloor+1}-1$，发现一个方法是选择 $\operatorname
{highbit}(n)$ 和 $\operatorname
{highbit}(n) - 2$。此时可能个数还不够 $m$，那么我们试图搞搞第 $0$ 位。

把 $n=7$ 写出来：

```
111
110
101
100
 11
 10
  1
```

首先选的是 ```100``` 和 ```10```，然后我们发现 $2i$ 和 $2i + 1$ 异或值恰为 $1$，可以两个两个选。分讨一下 $m$ 的奇偶性即可。

但是我们发现这个做法在少数情况下会出错，具体为 $m=1$ 和 $n-m\leq2$ 时。

$m=1$ 出错的原因显然：这个做法首先就要选两个数。这时可以 $O(n)$ 枚举做。

而另一种的问题在于我们有可能浪费了两个数 $\operatorname{highbit}(n)-1$ 和 $n$，此时也可以 $O(n)$ 枚举做。

于是特判后按此方法做，总时间为 $O(n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
int t, n, m;
vector<int> res[4][4];
vector<int> f(int n, int m) {
	if(max(n, m) < 4)
		return res[n][m];
	int tmp, t;
	vector<int> ans;
	for(int i = 29; ~i; i--)
		if(n >> i & 1) {
			tmp = i;
			break;
		}
	t = (1 << tmp + 1) - 1;
	if(m == 1) {
		if(n == t)
			return {n};
		return {};
	}
	if(n - m < 3) {
		int s = 0;
		for(int i = 1; i <= n; i++)
			s ^= i;
		if(n == m) {
			if(s == t) {
				for(int i = 1; i <= n; i++)
					ans.push_back(i);
				return ans;
			}
			return {};
		}
		if(n == m + 1) {
			for(int i = 1; i <= n; i++)
				if((s ^ i) == t) {
					for(int j = 1; j <= n; j++)
						if(i ^ j)
							ans.push_back(j);
					return ans;
				}
			return {};
		}
		if(n == m + 2) {
			for(int i = 1; i <= n; i++) {
				int cur = s ^ i ^ t;
				if(cur != i && cur <= n) {
					for(int j = 1; j <= n; j++)
						if(i != j && cur != j)
							ans.push_back(j);
					return ans;
				}
			}
			return {};
		}
	}
	ans = {1 << tmp, (1 << tmp) - 2}, ans.reserve(m);
	int f = 1;
	if(m & 1)
		ans.push_back(1), f = 0;
	for(int i = 2; i < n && ans.size() < m; i += 2)
		if(i != (1 << tmp) && i != (1 << tmp) - 2)
			ans.push_back(i), ans.push_back(i + 1), f ^= 1;
	if(!f)
		return ans;
	ans[1]++;
	return ans;
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> t, res[1][1] = {1}, res[2][2] = {1, 2}, res[3][1] = {3}, res[3][2] = {1, 2};
	while(t--) {
		cin >> n >> m;
		vector<int> v = f(n, m);
		if(v.empty())
			cout << -1;
		else
			for(int i : v)
				cout << i << ' ';
		cout << '\n';
	}
	return 0;
}
```
