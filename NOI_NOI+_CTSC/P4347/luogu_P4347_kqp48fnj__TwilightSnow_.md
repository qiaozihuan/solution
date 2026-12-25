暴力好题。

先想想最原始的解法。我们每次向后跳 $m$ 格，然后如果发现再单词中间，再往回走到这个单词的开头，再计算长度。但是，这样肯定是会超时，所以，我们想一想能不能优化。

很容易发现，我们直接预处理每一个单词开头的位置和单词的长度，这样每次会跳的时间复杂度与计算的复杂度就是 $O(1)$ 的，可以极大的优化时间复杂度，长度不断递增，就按最坏算（从 $1$ 开始），那复杂度最坏就是 $O(n(\frac11+\frac12+\dots+\frac1n)) \approx O(n \log n)$，可以通过本题。

```
#include<bits/stdc++.h>

using namespace std;

#define up(i, l, r) for (int i = l; i <= r; i++)
#define dw(i, l, r) for (int i = l; i >= r; i--)

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	
	string s;
	getline(cin, s);
	int n = s.size(), a, b;
	cin >> a >> b;
	vector<int> st(n + b + 1, 0), len(n + 5, 0);
	fill(begin(st) + n, end(st), n); // 防止死循环
	for (int i = 0, p = 0; i < n; i++) {
		if (s[i] == ' ') p = i + 1;
		st[i] = p;
		if (i >= p) len[p]++;
	} // 记录开头位置
	up(m, a, b) {
		int res = 0;
		for (int p = 0; p < n; p = st[p + m])
			res += len[p] + 1;
		cout << res - 1 << '\n';
    // 这里的答案实际上就是单词长度和期间的空格的长度之和
    // 我计算的时候算的是每一个单词跟一个空格，所以会多算一个空格
	}
	return 0;
}

```

所以，这道紫就这么水灵灵的写完了？
