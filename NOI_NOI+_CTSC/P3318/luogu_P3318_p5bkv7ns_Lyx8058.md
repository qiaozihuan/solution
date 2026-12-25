### 前言

[警示后人](https://www.luogu.com.cn/discuss/1435891)，这种题目乱开 `string` 如果出题人卡 256 MB 你就 MLE 了。

### 思路

我们先假设 $N \leq M$，如果不是的话，我们可以把两个集合全部交换然后把所有字符串反转，这样是不影响正确性的，只是相当于把右平移变成左平移。

然后令 $mid = \frac{N + M}{2}$，那么拼接以后的字符串的中点就找出来了。我们考虑拼接的 $s_i$，由于 $N\leq M$，所以拼接以后的中点左侧一定是有一些 $t_j$ 的前缀的（可以为空，$N = M$ 时成立）。

那么左右相当于：

```
ssstt|ttttt
```

这类形式，我们划分为左右两侧的字符串。

考虑固定左边的字符串，我们相当于右侧截断的子串要循环位移成左侧字符串。

那么考虑枚举右侧的一个起点，把右侧的字符串循环成以这个点为起点的字符串，然后判断两个字符串相同就可以了。然而这样大致是 $O(Tot_S \times Tot_T)$ 量级的。

考虑优化。我们可以把左侧拆成 $s_i$ 原有的和截出来的 $t_j$ 的前缀，这个前缀长度是定值。

那么枚举右侧起点以后我们相当于判断起点开始的字符串是否等于 $s_i$，然后把它截掉以后剩下的是否等于在左侧的 $t_j$ 的那一段前缀。

考虑枚举 $t$，把它拆成 $t = pre + x$，那么可以枚举 $x$ 的起点，将其提出以后和 $pre$ 进行匹配，如果匹配成功那么就把删去 $pre$ 后的 $x$ 做一个哈希，因为删去以后的 $x$ 就需要和 $s_i$ 进行匹配了。

:::info[小细节]
我们需要开一个 `unordered_set` 对于每一次枚举的 $t$ 计算。

理由形如 $t =$`aaaaaa`，这种你每一个起点都是成立的，但是你不能每一个相同的串都算一遍，如果 $s = $`aaaa` 的话一次答案会被算 $5$ 次。
:::

计算完以后把所有去重的哈希值开一个哈希表存进去，枚举 $s_i$ 的时候计算哈希值统计答案即可。复杂度 $O(N \times Tot_S + M \times Tot_T)$，具有哈希的巨大常数和容易被卡的性质和哈希表不稳定性我们谨慎一点写就可以了（不要乱开 `string`）。

### 代码

:::info[Code]
```cpp
#include <bits/stdc++.h>

#define ull unsigned long long
using namespace std;
const int base = 13331;
const int N = 4e6 + 6;
int lens, lent, n, m;
// string s[N], t[N]; > 240 MB
vector<string> s, t;
ull pw[N];
int rem;
ull pre[N];
inline void init() {
	pw[0] = 1;
	for (int i = 1; i < N; i++) pw[i] = pw[i - 1] * base;
	return ;
}
ull qry(int x, int y) {
	return pre[y] - pre[x - 1] * pw[y - x + 1];
}
ull get(int i, int j, int len) {
	if (j + len - 1 <= m) return qry(j, j + len - 1);
	int rem_len = len - (m - j + 1);
	// [j, m] + [1, rem_len]
	return qry(j, m) * pw[rem_len] + qry(rem + 1, rem + rem_len);
}
unordered_map<ull, int> mp;
signed main() {
	#ifndef CPH
		freopen("two.in", "r", stdin);
		freopen("two.out", "w", stdout);
	#endif

	ios :: sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> lens >> lent >> n >> m;
	init();
	s.push_back(""); t.push_back("");
	for (int i = 1; i <= lens; i++) {
		string x;
		cin >> x;
		s.push_back(x);
	}
	for (int i = 1; i <= lent; i++) {
		string x;
		cin >> x;
		t.push_back(x);
	}
	if (n > m) {
		swap(lens, lent); swap(n, m);
		for (int i = 1; i <= max(lens, lent); i++) swap(s[i], t[i]);
		for (int i = 1; i <= lens; i++) reverse(s[i].begin(), s[i].end());
		for (int i = 1; i <= lent; i++) reverse(t[i].begin(), t[i].end());
	}
	rem = (n + m) / 2 - n;
	for (int i = 1; i <= lent; i++) {
		// [1 ~ rem] 枚举和这个东西相同的
		for (int j = 1; j <= m; j++) {
			pre[j] = pre[j - 1] * base + t[i][j - 1];
		}
		unordered_set<ull> st; st.clear();
		for (int j = rem + 1; j <= m; j++) {
			if (qry(1, rem) == get(i, j, rem) || !rem) {
				int l = j + rem;
				if (l > m) l -= m, l += rem;
				st.insert(get(i, l, n));
			}
		}
		for (auto it = st.begin(); it != st.end(); ++it) {
			mp[(*it)]++;
		}
	}
	ull ans = 0;
	for (int i = 1; i <= lens; i++) {
		ull hs = 0;
		for (int j = 1; j <= n; j++) hs = hs * base + s[i][j - 1];
		ans += mp[hs];
	}
	cout << ans << '\n';
	return 0;
}
```
:::

感觉这题代码不长，还有很大一段处理输入的。
