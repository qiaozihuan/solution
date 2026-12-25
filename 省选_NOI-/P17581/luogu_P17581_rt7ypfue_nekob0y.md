## 题意

对于所有的 $i \in [1, n] \cap \mathbb{Z}$，将原序列像一般的文本编辑器压缩到 $i$ 列，询问在横着看和竖着看两种情况内是否能看到指定字符串的或。

## 解法

### 横着看

对于每一行，要求判断是否存在一个子串，考虑 KMP 即可。

但每次都做一遍 KMP 是不行的，考虑我们处理完整个子串的 Border 数组后就根据是否能匹配将原数组压缩成 $0$ 和 $1$ 序列，意为以其为末尾能不能匹配匹配字符串。

问题变成了，对于每一行，令我们正在枚举每行 $i$ 个的情况，我们正在处理 $(j, j + i]$。显然的判断 $[j + m, \min\{j + i, n\}]$（注意一行没被填满 $i$ 的情况）是否存在一个 $1$，前缀和预处理既可以实现 $\operatorname{O}(1)$ 判断。

因此复杂度变成了 $\operatorname{O}(\sum \frac{n}{i})$，等价于 $\operatorname{O}(n \ln n)$。

### 竖着看

首先明显的发现：匹配字符串所匹配对应的原字符串下标应当是 $\{j, j + i, \cdots, j + ki, \cdots, j + (m - 1)i\}$。

先考虑枚举 $i$，然后枚举 $j$，然后再枚举 $j + i$ 的做法。

考虑优化 $i$ 的范围：

- $m = 1$：$i \le n$；
- $m > 1$：$i \le \frac{n - 1}{m - 1}$。

加上前缀优化是 $\operatorname{O}(n^2)$ 复杂度，不太能过。

考虑如果固定 $i$，那么如果当前匹配到了 $j + ki$，那么下一项会是 $(j + ki) + i$。

枚举 $k$ 和所有对应的可行的 $j + (k - 1)i$，当前的答案应当是先全部左移 $i$，然后与所有与所需要匹配字符串 $b_k$ 字符对应的下标取交。

考虑 `std::bitset` 优化，预处理每个字符所在的下标，每次左移 $i$ 表示当前所匹配的位置左移，然后与 $b_k$ 所对应的 `std::bitset` 取交。

有解就是 `std::bitset` 并非全为 `False`，反之亦然。

直接做是 $\operatorname{O}(nm\frac{n}{w})$，加上 $i$ 的枚举范围的优化就是 $\operatorname{O}(\frac{n}{m}m\frac{n}{w}) = \operatorname{O}(n\frac{n}{w})$，基本可以通过。

将上面两种情况合并即是答案，注意要开 O2 优化。

## 代码

```cpp
#include <bits/stdc++.h>

using namespace std; 

constexpr int N = 2e5 + 1; 
string a, b;
int T, n, m, g[N];
bitset<N> ans;
bitset<N> pos[26];

void kmp(const string & a, const string & b) {
	string s = b + '|' + a; vector<int> pi(s.size());
	for (size_t i = 1; i < s.size(); i ++) {
		pi[i] = pi[i - 1];
		while (pi[i] && s[pi[i]] != s[i]) 
			pi[i] = pi[pi[i] - 1];

		if (s[i] == s[pi[i]]) pi[i] ++;
	}

	for (size_t i = b.size(); i < s.size(); i ++) 
		g[i - b.size()] = pi[i] == b.size();
}

auto main() -> int {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	for (cin >> T; T; T --) {
		cin >> n >> m >> a >> b;

		kmp(a, b);
		for (int i = 1; i <= n; i ++) g[i] += g[i - 1];

		for (int i = 1; i <= n; i ++) ans.reset(i);
		for (int i = m; i <= n; i ++)
			for (int j = 0; j <= n && !ans[i]; j += i)
				if (g[min(i + j, n)] - g[min(j + m - 1, n)]) 
					ans.set(i);  

		for (auto & i : pos) i.reset();
		for (int i = 1; i <= n; i ++)
			pos[a[i - 1] - 'a'].set(i);

		const int up = m > 1 ? (n - 1) / (m - 1) : n;
		for (int i = 1; i <= up; i ++) {
			if (ans[i]) continue; 

			auto it = b.begin();
			bitset<N> f = pos[(* it ++) - 'a'];
			for (; it != b.end(); it ++)
				(f <<= i) &= pos[* it - 'a'];
			if (f.count()) ans.set(i);
		}

		for (int i = 1; i <= n; i ++) cout << ans[i];
		cout << '\n';
	}

	return 0; 
}
```
