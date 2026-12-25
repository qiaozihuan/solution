### 前言

纪念一下时隔三个月再次场切紫壮举。太不容易了。不好怎么被卡常了。

感觉这题写着思路很清晰啊，但是忘记 ACAM 怎么写了所以去 OI-wiki 上面抄了个模板。

### 题意

$n$ 个字符串 $s_i$，保证从左至右 $s_i$ 长度单调不降。$f(t)$ 表示 $t$ 的前缀等于后缀的次数，然后你需要计算：

$$
\sum_{1 \leq i < j \leq n} {f(s_i + s_j)}
$$

两个字符串之间的加号表示拼接。

### 思路

拿到这题很难绷啊，对串串有本能抗拒，并且本人除了哈希会打模板以外其他都不会。

但是我们可以推性质。

> 以下用 `|` 表示分界线。
>
> $L = \sum |s_i|$。

:::info[如果拼接以后前缀和后缀不跨越分界线，我们怎么计算？]

形如这种情况：

```
____
abcdcdb|cdbdddabcd
              ____
```

我们肯定可以第一个想到这种情况，就相当于 $i < j$ 的时候 $s_i$ 的某个前缀要等于 $s_j$ 的某个后缀。

考虑枚举 $j$，从左往右的过程中每一次统计完答案后把 $s_j$ 的所有前缀做一个哈希存到哈希表里面计数，然后统计的时候把 $s_j$ 的每一个后缀做一个哈希进行匹配统计就可以了。

由于用了个 `map`，时间复杂度应该是 $O(L \log L)$ 的。
:::

那么剩下的情况还有几种，但是由于 $|s|$ 单调不降所以我们只有两种情况：

- 左侧右端点跨过了分界线而右侧左端点没有。

- 两个都跨过了。

:::info[跨越了两个怎么计算（尝试按照上述方法）]
形如：

```
x  oo
______
aa|aaaa
 ______
 x   oo
```

这种情况。

我们可以发现 `x` 段和 `o` 段是相同的，那么考虑把他们删掉：

```
 _
aa|aaaa
   _
```

（作者实在不会构造这种情况对不起）

那么我们可以发现，我们可以分别删掉跨过边界的两段，然后必然会变成左边的一段后缀和右边的一段前缀。

于是我们的问题变成：如何在删掉 $s_i$ 的一段前缀并且这个前缀是 $s_i$ 的一段后缀，然后删掉 $s_j$ 的一段后缀并且这段后缀为 $s_j$ 的前缀，使得留下来的两个字符串相同。

于是我们还可以用哈希，对于扫描到 $s_i$ 的时候可以直接枚举某个前缀是否为后缀，合法就把删掉这段前缀的 $s_i$ 的哈希值加入哈希表；同样，对于扫描到 $s_j$ 的时候可以枚举，然后把这段后缀删掉后做哈希进行匹配计数。

可以做到复杂度 $O(L \log L)$。加入和计数都是线性的，然后 `std::map` 是 $O(\log L)$ 的。
:::

:::info[只有左侧跨越（这个和上面两个完全不一样了）]
现在是这样的：

```
_____
bcb|cbcbc
     ____
```

同样的我们考虑把越界的删掉：

```
____x
bcb|cbcbc
     ___x
```

相当于左侧剩下一个整串 $x$，然后右边剩下一个删去后缀的串 $y$，需要满足 $x$ 是 $y$ 的后缀。那么 ACAM 可以解决这个问题。

复杂度不知道，并不会 ACAM。

询问 OI-wiki，复杂度 $O(L \log L)$。
:::

需要大力卡常。其实洛谷不用。

### 代码

:::info[ACAM 不好玩]
```cpp
#include <bits/stdc++.h>

#define ll long long
#define pii pair<ll, ll>
using namespace std;
const int N = 1e6 + 6;
const int S = 26;
const pii base = make_pair(13331, 131), mod = make_pair(1e9 + 7, 998244353);
pii pre[N];
map<pii, ll> num, num2;
int sub_id;
int n;
string s[N];
// 字符串长度递增！
int times = 0, tr[N][S], fa[N];
int ed[N];
int cnt[N];
pii pw[N];
inline void init() {
	pw[0] = make_pair(1, 1);
	for (int i = 1; i < N; i++) {
		pw[i].first = pw[i - 1].first * base.first % mod.first;
		pw[i].second = pw[i - 1].second * base.second % mod.second;
	}
	return ;
}
inline void ins(const string &x) {
	int p = 0;
	for (const char &c : x) {
		if (!tr[p][c - 'a']) tr[p][c - 'a'] = ++times;
		p = tr[p][c - 'a'];
	} ed[p]++;
	return ;
}
inline void build() {
	queue<int> q;
	for (int i = 0; i < S; i++) if (tr[0][i]) q.push(tr[0][i]);
	while (!q.empty()) {
		int p = q.front();
		q.pop();
		cnt[p] = cnt[fa[p]] + ed[p];
		for (int i = 0; i < S; i++) {
			if (tr[p][i]) {
				fa[tr[p][i]] = tr[fa[p]][i], q.push(tr[p][i]);
			}
			else tr[p][i] = tr[fa[p]][i];
		}
	}
	return ;
}
inline pii get(int l, int r) { // 0base -> 1base
	l++; r++;
	pii x;
	x.first = (pre[r].first - pre[l - 1].first * pw[r - l + 1].first % mod.first + mod.first) % mod.first;
	x.second = (pre[r].second - pre[l - 1].second * pw[r - l + 1].second % mod.second + mod.second) % mod.second;
	return x;
}
signed main() {
	// #ifndef CPH
	// 	freopen("match.in", "r", stdin);
	// 	freopen("match.out", "w", stdout);
	// #endif

	ios :: sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	// cin >> sub_id;
	cin >> n;
	init();
	for (int i = 1; i <= n; i++) {
		cin >> s[i];
		ins(s[i]);
	}
	build();
	ll ans = 0;
	for (int i = 1; i <= n; i++) {
		pre[0] = make_pair(0, 0);
		for (int j = 1; j <= (int)s[i].size(); j++) {
			pre[j].first = (pre[j - 1].first * base.first + s[i][j - 1]) % mod.first;
			pre[j].second = (pre[j - 1].second * base.second + s[i][j - 1]) % mod.second;
		}
		int p = 0;
		for (int j = 1; j < (int)s[i].size(); j++) {
			p = tr[p][s[i][j - 1] - 'a'];
			if (get(j, s[i].size() - 1) == get(0, s[i].size() - 1 - j)) {
				ans += cnt[p];
			}
		}
	} // AC zidongji 
	for (int i = 1; i <= n; i++) {
		pre[0] = make_pair(0, 0);
		for (int j = 1; j <= (int)s[i].size(); j++) {
			pre[j].first = (pre[j - 1].first * base.first + s[i][j - 1]) % mod.first;
			pre[j].second = (pre[j - 1].second * base.second + s[i][j - 1]) % mod.second;
		}
		// solve
		for (int j = 0; j < (int)s[i].size(); j++) {
			if (get(0, j) == get(s[i].size() - 1 - j, s[i].size() - 1)) ans += num2[get(0, s[i].size() - 1 - j - 1)];
			ans += num[get(j, s[i].size() - 1)];
		}
		// add
		for (int j = 0; j < (int)s[i].size(); j++) {
			num[get(0, j)]++;
			if (get(0, j) == get(s[i].size() - 1 - j, s[i].size() - 1)) num2[get(j + 1, s[i].size() - 1)]++;
		}
	}
	cout << ans << " ";
	return 0;
}
```
:::

### 闲话

其实某个人并没有看到长度递增这件事情。
