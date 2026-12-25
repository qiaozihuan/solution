对于“同类串”的定义，我们可以将他简化成：

在两个串 $s,t$ 中，如果相同的字母所出现的位置一致，则可视为同类。

比如在 `aabbcca` 和 `xxyyzzx` 中，

`a` 出现的位置为 `0 1 6`，`b` 为 `2 3`，`c` 为 `4 5`；

`x` 出现的位置为 `0 1 6`，`y` 为 `2 3`，`z` 为 `4 5`。

所有相同的字母所出现的位置可以一一对应，则这两个串同类。

回到题目，我们很容易看出答案可以二分得出。

所以二分 $k$ 之后，我们只需要判断 $s,t$ 中所有长度为 $k$ 的子串是否能匹配“同类”即可。

根据刚才的简化结论，发现可以将这些子串中**所有字母的出现的相对其在串中的前一个位置记录下来**。

还是以 `aabbcca` 为例，`a` 出现的位置为 `0 1 6`，`b` 为 `2 3`，`c` 为 `4 5`；

那么每个字母的相对其前一个位置可以视作：`a` 出现的位置为 `0 1 5`，`b` 为 `0 1`，`c` 为 `0 1`。

相当于一个**差分**。

将这些相对位置记录下来后，我们发现，只要两串中所有字母的相对其前一个位置可以一一对应，就可以算作“同类”。

这一部分显然可以用序列哈希和集合哈希搞定，简单来说就是把每个字母的相对位置用序列哈希压成一个数，再将各个字母的哈希值哈希起来判断。

而枚举长度为 $k$ 的子串时，我们需要对于每个字母采用双指针维护**当前子串中**的相对位置。

简单来说就是维护出在当前长度为 $k$ 的区间里的当前字母出现过的位置。

```cpp
while (pos[j] + 1 < (int)p[j].size() && p[j][pos[j] + 1] <= i + k - 1) pos[j] ++;
while (st[j] + 1 < (int)p[j].size() && p[j][st[j]] < i) st[j] ++;
```
类似于上述代码，其中 $p_j$ 表示 $j$ 字母在整个串中出现过的位置，而 $st_j,pos_j$ 即当前区间出现过的 $j$ 的双指针。

这样复杂度就是 $\Theta(n\log n)$ 了。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define pb emplace_back
#define ull unsigned long long
const int N = 1e5 + 5, base = 1e9 + 7, mod = 1e9 + 9;
const long long inf = 0x3f3f3f3f3f3f3f3f;
char s[N], t[N];
int n, ans, hs1[30][N], hs2[30][N], pw[N];
int pos1[N], pos2[N], st1[N], st2[N], m;
vector<int> p1[30], p2[30];
int get1(int l, int r, int i) {
	if(l > r) return 0;
	return hs1[i][r] - 1ll * hs1[i][l - 1] * pw[r - l + 1];
}
int get2(int l, int r, int i) {
	if(l > r) return 0;
	return hs2[i][r] - 1ll * hs2[i][l - 1] * pw[r - l + 1];
}
bool check(int k) {
	unordered_map<ull, bool> mp;
	for (int i = 0; i < 26; i ++) st1[i] = st2[i] = 0, pos1[i] = pos2[i] = -1;
	for (int i = 1; i <= m - k + 1; i ++) {
		vector<int> o2;
		for (int j = 0; j < 26; j ++) {
			while (pos2[j] + 1 < (int)p2[j].size() && p2[j][pos2[j] + 1] <= i + k - 1) pos2[j] ++;
			while (st2[j] + 1 < (int)p2[j].size() && p2[j][st2[j]] < i) st2[j] ++;
			if(st2[j] < pos2[j]) o2.pb((1ll * get2(st2[j] + 1, pos2[j], j) * base + (i + k - p2[j][pos2[j]])));
  			//双指针+序列哈希
		}
      	sort(o2.begin(), o2.end());
		ull sum2 = 0;
		for (int e : o2) sum2 = sum2 * mod + e;
		mp[sum2] = 1;
  		//集合哈希
	}
	for (int i = 1; i <= n - k + 1; i ++) {
		vector<int> o1;
		for (int j = 0; j < 26; j ++) {
			while (pos1[j] + 1 < (int)p1[j].size() && p1[j][pos1[j] + 1] <= i + k - 1) pos1[j] ++;
			while (st1[j] + 1 < (int)p1[j].size() && p1[j][st1[j]] < i) st1[j] ++;
			if(st1[j] < pos1[j]) o1.pb((1ll * get1(st1[j] + 1, pos1[j], j) * base + (i + k - p1[j][pos1[j]])));
		}
      	sort(o1.begin(), o1.end());
		ull sum1 = 0;
		for (int e : o1) sum1 = sum1 * mod + e;
		if(mp.count(sum1)) return 1;
	}
	return 0;
}
void Solve() {
	cin >> (s + 1) >> (t + 1);
	n = strlen(s + 1), m = strlen(t + 1), pw[0] = 1;
	for (int i = 1; i <= n; i ++)
		p1[s[i] - 97].pb(i);
	for (int i = 1; i <= m; i ++)
		p2[t[i] - 97].pb(i);
	for (int i = 1; i <= max(n, m); i ++)
		pw[i] = 1ll * pw[i - 1] * base;
	for (int i = 0; i < 26; i ++) {
		for (int j = 0; j < (int)p1[i].size() - 1; j ++) {
			hs1[i][j + 1] = (1ll * hs1[i][j] * base + p1[i][j + 1] - p1[i][j]);
		}
		for (int j = 0; j < (int)p2[i].size() - 1; j ++) {
			hs2[i][j + 1] = (1ll * hs2[i][j] * base + p2[i][j + 1] - p2[i][j]);
		}
	}
  //记录相对位置
	int l = 1, r = min(n, m), ans = 1;
	while (l <= r) {
		int mid = l + r >> 1;
		if (check(mid)) l = mid + 1, ans = mid;
		else r = mid - 1;
	}
	printf("%lld\n", ans);
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr), cout.tie(nullptr);
	int T = 1;
//	cin >> T;
	while (T --) {
		Solve();
	}
	return 0;
}
```
