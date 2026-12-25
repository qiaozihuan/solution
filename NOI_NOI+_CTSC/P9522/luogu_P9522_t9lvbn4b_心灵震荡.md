先考虑满足 $a < b$ 的一组限制 $(a, b)$.

![](https://cdn.luogu.com.cn/upload/image_hosting/zz7s3id4.png)

如下图所示，$[1, a-1]$ 与 $[b+1, n]$ 的部分两串完全相同，所以只需考虑 $[a, b]$ 中的部分。

容易发现 $T_a \le T_b$ 等价于：$[a, b-1]$ 中第一个 $s_i \ne s_{i+1}$ 的位置 $i$ 满足 $s_i > s_{i+1}$.

同理，若 $a > b$，则 $T_a \le T_b$ 等价于：$[a, b-1]$ 中第一个 $s_i \ne s_{i+1}$ 的位置 $i$ 满足 $s_i < s_{i+1}$.

以下将上面的两个约束记为“第一类限制”与“第二类限制”。

考虑按段 DP. 设 $f(i, j)$ 表示 $i$ 是某一个连续段的开头（不能与 $i-1$ 位置的元素相同），其字符为 $j$ 的方案数。

考虑从 $f(k, j')$ 转移到 $f(i, j)$ 的条件：

- 若 $j' > j$，则不能存在 $k \le l < i, r \ge i - 1$ 的第二类限制，否则会在位置 $i-1$ 被卡掉。
- 同理，若 $j' < j$，则不能存在 $k \le l < i, r \ge i - 1$ 的第一类限制。

考虑满足这两个约束的 $k$ 都是一段后缀。用 set 动态维护所有满足 $l < i, r \ge i - 1$ 的限制即可。

显然可以使用前缀和优化 DP 做到 $O(nV)$，其中 $V$ 为字符集大小，即 $26$.

答案为 $\displaystyle \sum_{i=1}^n \sum_{j=0}^{V-1} f(i, j)$.

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 5e5 + 5, mod = 1e9 + 7;

int n, m, a[N], b[N], f[N][27], ans, g[27], s[N][27];
vector<int> ins1[N], ers1[N], ins2[N], ers2[N];
multiset<int> s1, s2;

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= m; i++)
	{
		cin >> a[i] >> b[i];
		if(a[i] < b[i]) ins1[a[i]].push_back(i), ers1[b[i] - 1].push_back(i);
		else if(a[i] > b[i]) ins2[b[i]].push_back(i), ers2[a[i] - 1].push_back(i);
	}
	for(int i = 0; i < 26; i++) f[1][i] = s[1][i] = 1;
	for(auto u : ins1[1]) s1.insert(1);
	for(auto u : ins2[1]) s2.insert(1);
	for(int i = 2; i <= n; i++)
	{
		int kl = (s2.empty() ? 0 : *--s2.end()) + 1, sum = 0;
		for(int j = 0; j < 26; j++) g[j] = (s[i - 1][j] - s[kl - 1][j]) % mod; 
		for(int j = 25; j >= 0; j--)
			f[i][j] = (f[i][j] + sum) % mod, sum = (sum + g[j]) % mod;
			
		kl = (s1.empty() ? 0 : *--s1.end()) + 1, sum = 0;
		for(int j = 0; j < 26; j++) g[j] = (s[i - 1][j] - s[kl - 1][j]) % mod; 
		for(int j = 0; j < 26; j++)
			f[i][j] = (f[i][j] + sum) % mod, sum = (sum + g[j]) % mod;
		for(int j = 0; j < 26; j++)
			s[i][j] = (s[i - 1][j] + f[i][j]) % mod;
			
		for(auto u : ers1[i - 1]) s1.erase(s1.find(a[u]));
		for(auto u : ers2[i - 1]) s2.erase(s2.find(b[u]));
		for(auto u : ins1[i]) s1.insert(i);
		for(auto u : ins2[i]) s2.insert(i);
	}
	for(int j = 1; j <= n; j++)
	for(int i = 0; i < 26; i++)
		ans = (ans + f[j][i]) % mod;
	cout << (ans + mod) % mod;
	return 0;
}
```
