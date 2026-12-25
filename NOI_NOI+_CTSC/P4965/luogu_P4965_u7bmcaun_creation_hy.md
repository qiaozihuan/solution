题目容易想到在 Trie 上搜索，当然直接搜点数会爆炸。

容易发现已经点亮的点（能走到的点）是不会清除的，于是键入 $x$ 操作就变成了让当前所有没有 $x$ 这个叉的点加一个 $x$ 叉的儿子，退格则为将所有节点的父亲节点点亮（而除了起点以外所有点的父亲都在它之前就点亮了，所以只对起点生效），最终答案即为总节点数。

开一个数组 $f_i$ 记录当前有多少个点没有 $i$ 叉即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int mod = 19260817;
int n, m, f[26], tot, cnt;
string s1, s2;
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin >> n >> m >> s1 >> s2;
	tot = 1;
	for (char c : s2)
		if (c != 'u')
		{
			c -= 'A';
			int t = tot;
			(tot += t - f[c] + mod) %= mod, f[c] = t;
		}
		else if (cnt < n)
			(tot += 1) %= mod, (f[s1[n - ++cnt] - 'A'] += 1) %= mod;
	cout << tot << '\n';
	return 0;
}
```
