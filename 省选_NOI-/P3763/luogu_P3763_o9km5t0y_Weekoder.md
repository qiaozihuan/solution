### 思路

蒟蒻不会什么 FFT，后缀数组，只好老老实实写哈希了qwq。

题意：求在字符串 $S_0$ 中，有多少个长度为 $|S|$ 的子串，能在修改至多 $3$ 个位置后变为 $S$。

我们可以想到枚举每个子串并统计答案。相同的部分不需要修改，我们可以二分找到最长的相同前缀并加 $1$，表示跳过了不相同的一个字符。这个过程是在将 $S_{0_{i\dots i+|S|-1}}$ 和 $S_{1\dots |S|}$ 比较，由于加了 $1$，如果在某次二分后表示字符串 $S$ 的下标 $pos$ 满足 $pos>|S|$，就满足条件，可以贡献一个答案。否则，则需要判断最后一段字符串是否相同。

具体细节见代码，代码如下：

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef unsigned long long ull;

const int N = 1e5 + 5, base = 1e9 + 7;

int T, n, m;

string s0, s;

ull pw[N], hs1[N], hs2[N];

ull get_hash(ull hs[], int l, int r) {
	return hs[r] - hs[l - 1] * pw[r - l + 1]; 
}

int bin_search(int st1, int st2) { 
	int l = -1, r = m - st2 + 2;
	while (l + 1 < r) {
		int mid = l + r >> 1;
		if (get_hash(hs1, st1, st1 + mid - 1) == get_hash(hs2, st2, st2 + mid - 1))
			l = mid;
		else
			r = mid;
	}
	return l;
}

bool check(int pos) {
	int cnt = 1, last = pos + m - 1, poss = pos;
	for (int i = 1; i <= 3; i++) {
		int step = bin_search(pos, cnt);
		pos += step + 1;
		cnt += step + 1;
		if (cnt > m)
			return 1;
	}
	return get_hash(hs1, pos, last) == get_hash(hs2, cnt, m);
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> T;
	while (T --) {
		cin >> s0 >> s;
		n = s0.size(), m = s.size();
		s0 = '#' + s0, s = '#' + s;
		pw[0] = 1;
		for (int i = 1; i <= n; i++) {
			hs1[i] = hs1[i - 1] * base + s0[i];
			pw[i] = pw[i - 1] * base;
		}
		for (int i = 1; i <= m; i++)
			hs2[i] = hs2[i - 1] * base + s[i];
		int ans = 0;
		for (int i = 1; i + m - 1 <= n; i++)
			ans += check(i);
		cout << ans << "\n";
	}
	return 0;
}
```
