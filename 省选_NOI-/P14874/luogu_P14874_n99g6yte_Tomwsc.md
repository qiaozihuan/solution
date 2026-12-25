喵喵题。

## 思路

数据范围给得挺松，所以可以考虑一下 DP。观察发现朴素的 DP 是容易的，具体地说：
  
设 $f_{i, j}$ 表示 DP 完子弹字符串的前 $i$ 个字符且当前子弹字符串与目标字符串的最长公共前后缀的长度为 $j$ 的答案。

思考转移的过程。设当前的最长公共前后缀为 $s$，则容易发现如果我们往目标字符串后添加一个字符使最长公共前后缀变成 $s?$（$?$ 是被添加的那个字符），此时答案的相较于添加之前，增加了 $\text{border}(s?)+1$。

举个例子。若目标字符串是 `abababa`，而 $s$ 是 `ababab`。若往后增加一个 `a`，则 $s$ 变成 $s'$ 即 `abababa`。$s'$ 相较于 $s$ 对答案新产生的贡献（这些贡献均为 $s'$ 的一段后缀）即为：`a`、`aba`、`ababa`、`abababa`。而 $s$ 原先存在的有贡献的后缀为：`ab`、`abab`、`ababab`。容易发现，$s'$ 因为是由 $s$ 往后延申一个字符产生，所以其多产生了 $\text{border}(s')+1$ 个贡献。

故此时转移便是简单的了。我们枚举子弹字符串下一个拼接的字符，设添加上此字符后与目标字符串的最长公共前后缀长度为 $len$，转移便为：

$$f_{i+1,len}\leftarrow \max\{f_{i, j}+\text{border\ of\ len}+1\}$$

考虑到 $len$ 和后半部分的贡献显然都可以 KMP 预处理，所以此时就做完了。

时间复杂度是 $O(|\sum|n^2)$。

## 代码

::::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using ld = long double;
using ull = unsigned long long;
using i128 = __int128;

using PII = pair<int, int>;
using PLL = pair<ll, ll>;

#define fi first
#define se second

constexpr ll inf = (1ll << 62);
constexpr int N = 2e5 + 10;

template <typename T> void chkmax(T& a, T b) { a = max(a, b); }
template <typename T> void chkmin(T& a, T b) { a = min(a, b); }

vector<int> KMP(string s) {
	int n = s.length();
	vector<int> nxt(n);
	for (int i = 1; i < n; i++) {
		int j = nxt[i - 1];
		while (j && s[j] != s[i]) j = nxt[j - 1];
		if (s[i] == s[j]) j++;
		nxt[i] = j;
	}
	return nxt;
}

void solve() {
	string s;
	int len;
	cin >> s >> len;
	int n = s.size();
	s += '%';
	vector<int> val(n + 1);
	vector<vector<int>> f(len + 1, vector<int> (n + 1));
	vector<array<int, 26>> border(n + 1);
	for (auto i : border) fill(i.begin(), i.end(), 0);
	auto nxt = KMP(s);
	f[1][1] = 1;
	for (int i = 0; i <= n; i++) {
		for (int j = 0; j < 26; j++) {
			int k = i;
			while (k && s[k] - 'a' != j) k = nxt[k - 1];
			if (s[k] - 'a' == j) k++;
			border[i][j] = k;
		}
		for (int j = i; j; j = nxt[j - 1]) {
			val[i]++;
		}
	}
	for (int i = 1; i < len; i++) {
		for (int j = 0; j <= min(i, n); j++) {
			for (int k = 0; k < 26; k++) {
				chkmax(f[i + 1][border[j][k]], f[i][j] + val[border[j][k]]);
			}
		}
	}
	cout << *max_element(f[len].begin(), f[len].end()) << "\n";
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int t = 1;
	// cin >> t;
	while (t--) {
		solve();
	}
	return 0;
}
```
::::
