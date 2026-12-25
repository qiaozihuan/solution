### 思路

首先一个重要结论：一个字符串**本质不同**的回文子串的数量是 $O(n)$ 级别的。

> 字符串 $s$ 和字符串 $t$ 本质不同，即 $\exists s_i,s_i\neq t_i$。

可以基于 manacher 算法简单证明：由于 manacher 中进行字符串扩展的次数级别为均摊 $O(n)$，而每次扩展最劣会增加 $1$ 个新的本质不同的回文子串，因此得证。

有了此结论，在保证询问随机的数据下，我们可以认为长度为 $x$ 的本质不同的回文子串数量的级别为 $O(1)$。

因此有此做法：对于每次询问，访问所有在 $S$ 中长度为 $len2$ 的回文子串，并判断此串长度为 $len1$ 的前缀是否是回文串。最后输出满足条件的子串中第一次出现下标最靠前的即可。

### 实现

根据此做法，我们可以知道，我们需要预处理出所有回文子串并记录其第一次出现时的下标。

具体做法为，用 $n$ 个 `set` 保存长度为 $i$ 的回文串的哈希值和左端点下标，做一遍 manacher（奇数和偶数各跑一遍，不然统计时不太方便），然后对于每一个回文串的中心，二分回文串的范围。以中心为 $i$，奇数串的最大半径为 $d_i$ 举例，找出在 $1$ 到 $d_i$ 范围中以 $i$ 为中心且未出现过的最小的回文串，记这个回文串的半径为 $p$，然后添加半径从 $p$ 到 $d_i$ 的回文串到对应的 `set` 即可。

最后在期望大小为 $1$ 的 `set` 中二分时间忽略不计，添加 $n$ 个回文串，查询 $n$ 次，都是在期望大小为 $1$ 的 `set`上操作，因此期望复杂度为 $O(n)$，但实际因为常数会比 PAM 的做法慢上一些。

### 代码


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int d1[500005], d2[500005], n, q, x, y;
unsigned int h[500005], p[500005];
string s;
struct node {
	unsigned int num;
	int id;
	bool operator < (const node &a) const {
		return num < a.num;
	}
};
unsigned int hsh(int l, int r) {
	if (l == 0) return h[r];
	return h[r] - h[l - 1] * p[r - l + 1];
}//字符串哈希，因为好像没有卡哈希所以使用自然溢出
set<node> st[500005];
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> q >> s;
	for (int i = 0, l = 0, r = -1; i < n; i++) {
		int k = (i > r) ? 1 : min(d1[l + r - i], r - i + 1);
		while ((0ll <= (i - k)) && i + k < n && s[i - k] == s[i + k]) {
			k++;
		}
		d1[i] = k--;
		if (i + k > r) {
			l = i - k;
			r = i + k;
		}
	}//manacher模板 
	for (int i = 0, l = 0, r = -1; i < n; i++) {
		int k = (i > r) ? 0 : min(d2[l + r - i + 1], r - i + 1);
		while ((0ll <= (i - k - 1)) && i + k < n && s[i - k - 1] == s[i + k]) {
			k++;
		}
		d2[i] = k--;
		if (i + k > r) {
			l = i - k - 1;
			r = i + k;
		}
	}
	h[0] = s[0], p[0] = 1;
	for (int i = 1; i < n; i++) h[i] = (h[i - 1] * 131ull) + s[i], p[i] = p[i - 1] * 131ull;
	for (int i = 0; i < n; i++) {
		int l = 1, r = d1[i], ans = 0x3f3f3f3f;
		while (l <= r) {
			int mid = (l + r) >> 1;
			if (st[mid * 2 - 1].find({hsh(i - mid + 1, i + mid - 1), i - mid + 1}) == st[mid * 2 - 1].end()) {
				r = mid - 1;
				ans = mid;
			} else l = mid + 1;
		}
		for (int j = ans; j <= d1[i]; j++) {
			st[j * 2 - 1].insert({hsh(i - j + 1, i + j - 1), i - j + 1});
		}
	}//二分并添加未出现过的回文子串 
	for (int i = 0; i < n; i++) {
		int l = 1, r = d2[i], ans = 0x3f3f3f3f;
		while (l <= r) {
			int mid = (l + r) >> 1;
			if (st[mid * 2].find({hsh(i - mid, i + mid - 1), i - mid}) == st[mid * 2].end()) {
				r = mid - 1;
				ans = mid;
			} else l = mid + 1;
		}
		for (int j = ans; j <= d2[i]; j++) {
			st[j * 2].insert({hsh(i - j, i + j - 1), i - j});
		}
	}
	while (q--) {
		cin >> x >> y;
		int ans = 0x3f3f3f3f3f3f;
		for (auto [_, i] : st[y]) {
			unsigned int num = hsh(i, i + x - 1);
			if (st[x].find({num, i}) == st[x].end()) continue;
			ans = min(ans, i + 1);
		}
		if (ans > n) cout << "-1\n";
		else cout << ans << "\n";
	}
	return 0;
}
```
