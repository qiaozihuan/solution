记 $f_i = \gcd \{a_1, a_2, \cdots, a_i\}, g_i = \gcd \{a_i, a_{i+1}, \cdots, a_n\}, G = \gcd \{a_1, a_2, \cdots, a_n\}$。

有结论：若存在 $f_i = g_{i+1}$，必须有 $f_i = g_{i+1} = G$。考虑反证，首先这个值只可能是 $G$ 的倍数，而如果左右两边的 gcd 都是 $G$ 的倍数且它们相同，整体的 gcd 就不是 $G$ 了，矛盾。

先给原数组全局除掉一个 $G$，显然不影响答案，那么现在条件变为不存在 $f_i = g_{i+1} = 1$。也就是，对每个 $i$ 都存在一个质数 $p$，使得它的倍数在 $b$ 数组的 $[1, i]$ 中全部出现，或者在 $[i+1, n]$ 中全部出现。

考虑挑两个质数 $p_1, p_2$ 出来，把 $p_1$ 倍数放前面，$p_2$ 倍数放后面，同时是 $p_1, p_2$ 倍数的放中间。如果原数组中不是 $p_1$ 或 $p_2$ 的倍数的数超过一个，那就不合法了。现在只需要考虑如何判这个东西。

如果有解，那么 $a_1, a_2$ 中必然存在一个数包含至少一个答案需要的质因子，记这个质因子为 $p_1$。考虑枚举每个这样的质因子，尝试验证是否存在一个复合要求的 $p_2$。

找出剩下的数中所有不是 $p_1$ 倍数的数，设为集合 $S$。依然类似之前的想法，$S_1, S_2$ 中必然存在一个数包含质因子 $p_2$，枚举它再扫一遍序列判断即可。

时间复杂度 $O\left(T\sqrt{V} + \left(\max\limits_{x \le V} \omega(x)\right)^2 \sum n\right)$，其中 $\omega(x)$ 表示 $x$ 的质因子个数，在 $V = 10^{12}$ 以内的最大值为 $11$。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 2e5 + 5;

int n, a[N], cnt[N], b[N];

vector<int> getprs(int x)
{
	vector<int> res;
	for(int i = 2; i * i <= x; i++)
	{
		if(x % i == 0) res.push_back(i);
		while(x % i == 0) x /= i;
	}
	if(x > 1) res.push_back(x);
	return res;
}

vector<int> merge(vector<int> v1, vector<int> v2)
{
	vector<int> res;
	while(!v1.empty() && !v2.empty())
	{
		if(v1.back() == v2.back()) v1.pop_back();
		else if(v1.back() > v2.back()) res.push_back(v1.back()), v1.pop_back();
		else res.push_back(v2.back()), v2.pop_back();
	}
	while(!v1.empty()) res.push_back(v1.back()), v1.pop_back();
	while(!v2.empty()) res.push_back(v2.back()), v2.pop_back();
	reverse(res.begin(), res.end());
	return res;
}

void solve()
{
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> a[i];
	int gc = 0;
	for(int i = 1; i <= n; i++)
		gc = (!gc ? a[i] : __gcd(a[i], gc));
	for(int i = 1; i <= n; i++) a[i] /= gc;
	vector<int> vec = merge(getprs(a[1]), getprs(a[2]));
	vector<int> s;
	for(auto p1 : vec)
	{
		s.clear();
		for(int i = 1; i <= n; i++)
			if(a[i] % p1 != 0) s.push_back(a[i]);
		if((int) s.size() <= 1) return (void) (cout << "YES\n");
		vector<int> vec2 = merge(getprs(s[0]), getprs(s[1]));
		for(auto p2 : vec2)
		{
			int cnt = 0;
			for(auto u : s)
				cnt += (u % p2 != 0);
			if(cnt <= 1) return (void) (cout << "YES\n");
		}
	}
	cout << "NO\n";
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
