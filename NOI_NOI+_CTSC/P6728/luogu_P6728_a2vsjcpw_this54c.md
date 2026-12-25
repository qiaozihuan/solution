提供一个简单做法。

考虑字典序的意义。字典序前 $k$ 小相当于是在 Trie 树上跑一遍 DFS 序，然后输出前 $k$ 个。

那么我们直接模拟这个 DFS 的过程。具体的，我们维护当前根链串的哈希值并维护一个 vector 表示所有串的下标，然后找到下一条边。显然，这部分等价于二分出下一个最后出现的位置大于下标最小值的第一个字符。然后，我们对这个字符的下标集合跟 vector 归并。

但是这里时间复杂度还是不太对。我们对于某个字符出现的下标的集合，发现找到第一个可以产生贡献的地方，这样至少使得 $k$ 减 $1$，时间复杂度就对了。

```cpp
#include <bits/stdc++.h>
#define N 1000010
#define int long long
using namespace std;
int n, k, b, mod;
int a[N];
int lst[N], st[21][N], lg[N];
vector<int> vec[N];
inline int qry(int l, int r)
{
	int k = lg[r - l + 1];
	return max(st[k][l], st[k][r - (1 << k) + 1]);
}
inline int bs(int p, int v)
{
	int l = p, r = 1e6, res = -1;
	while (l <= r)
	{
		int mid = (l + r) >> 1;
		if (qry(l, mid) >= v) res = mid, r = mid - 1;
		else l = mid + 1;
	}
	return res;
}
inline pair<int, vector<int>> merg(pair<int, vector<int>>& v, int c)
{
	vector<int>::iterator it = upper_bound(vec[c].begin(), vec[c].end(), v.second[0]);
	int hsh = (v.first * b + c) % mod;
	pair<int, vector<int>> res;
	res.first = hsh;
	while (it != vec[c].end())
	{
		int p = *it;
		for (int i = 0; i < v.second.size() && v.second[i] < p; i++)
		{
			cout << hsh << '\n';
			if (!(--k)) exit(0);
			res.second.push_back(p);
		}
		it++;
	}
	return res;
}
void dfs(pair<int, vector<int>>& v)
{
	int nw = 0;
lop:
	nw = bs(nw + 1, v.second[0] + 1);
	if (nw == -1) return;
	pair<int, vector<int>> res = merg(v, nw);
	dfs(res);
	goto lop;
}
pair<int, vector<int>> v;
signed main()
{
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> k >> b >> mod;
	for (int i = 1; i <= n; i++) cin >> a[i], lst[a[i]] = i, vec[a[i]].push_back(i);
	lg[0] = -1;
	for (int i = 1; i <= 1e6; i++) lg[i] = lg[i >> 1] + 1, st[0][i] = lst[i];
	for (int i = 1; i <= lg[1000000]; i++)
		for (int j = 1; j + (1 << i) <= 1000000; j++)
			st[i][j] = max(st[i - 1][j], st[i - 1][j + (1 << i - 1)]);
	v.second.push_back(0);
	dfs(v);
	return 0;
}
```
