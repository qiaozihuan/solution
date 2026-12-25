update on 9.21：感谢 @[tokitsukaze](https://www.luogu.com.cn/user/236937) 在 https://www.luogu.com.cn/discuss/1373214 中提到的关于 memcpy，swap 复杂度较大的问题，已经更新代码。

我们可以把问题的三个拆分成两部分处理，一部分是 “是 $A$ 和 $B$ 的子串”，一部分是“是一个合法的括号串”。

## Task 1

括号串有一个很经典的性质，我们可以把 `(` 看成 $1$，`)` 看成 $-1$，那么一个合法的括号串就要满足：

- 每个位置的前缀和都 $\ge 0$；
- 最后一个位置的前缀和要等于 $0$。

考虑在一个括号串中，我们可以预处理这个串的前缀和 $sum_i$，那么从 $i$ 开始的，长度为 $k$ 的合法括号串条件变成了这样：

- $\min _{j=i} ^ {i+k-1} sum_j - {sum}_{i-1} \ge 0$
- ${sum}_{i+k-1} - {sum}_{i-1} = 0$

我们可以预处理出一个关于 $sum_i$ 的 st 表，这样第一个条件可以二分解决。我们还可以用一个 vector 处理出所有种 $sum_i$ 出现的位置，那么我们找一个最长的串，相当于找一个最远的位置，也可以在 vector 上二分解决。

## Task 2

注意到需要两个串的子串，我们考虑用 SA 处理。
把两个串拼起来后，我们把从 $A$ 串的一个字符开头的后缀标记为 $id_i = 1$，从 $B$ 串的标记为 $id_i = 2$。

我们要求最长的串，也就是对于每个位置 $i$，我们要求 $\max (\operatorname{lcp} (i, x), \operatorname{lcp}(i, y)))$，其中 $x$ 是满足 $rk_x \lt rk_i, id_x \ne id_i$ 的，$rk_x$ 最大的位置；$y$ 是满足 $rk_y \gt rk_i, id_y \ne id_i$ 的，$rk_y$ 最小的位置。

这两个东西都可以用 st 表，$O(n)$ 遍历一遍即可。

## Final

把所有的限制综合起来后，对于每个位置 $i$ 都可以得出一个范围 $[i, i+k-1]$，结合第一部分，我们可以就可以找出最长的合法括号串了。

这里提一嘴，如果你用的是数组式的 SA，一直 TLE $6$ 个点，可以尝试把 $n \le 800$ 的部分的 SA 改为 $O(n^2 \log n)$ 的暴力。

其实我们可以将数组改成 vector，因为 vector 的 swap 只交换指针，是 $O(1)$ 的，可以省下一些常数，这样就过了。

代码中注释掉的部分就是上文提到的把 $n \le 800$ 的部分改成暴力，如果你有需要也可以参考。

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

bool ST;

const int N = 1e6 + 5, M = 1e6 + 5;

int la, lb, n, t, bel[M];
char a[N], b[N], s[M];

void Splice () {
	n = 0;
	for (int i = 1; i <= la; ++i) s[++n] = a[i], bel[n] = 1; s[++n] = '+';
	for (int i = 1; i <= lb; ++i) s[++n] = b[i], bel[n] = 2;
}

int sum[N], mi[N][25];
vector <int> sa (M), id (M), rk (M << 1), Rk (M << 1), cnt (M); // 这里改成 vector 就全过了 
int w, h[M], st[M][25], lg[M]; 

void __init__ () {
	// log
	for (int i = 2; i <= n; ++i) lg[i] = lg[i >> 1] + 1; 
	// ( = 1  ) = -1
	for (int i = 1; i <= la; ++i) sum[i] = mi[i][0] = sum[i - 1] + (a[i] == '(' ? 1 : -1);
	for (int j = 1; j <= 19; ++j) for (int i = 1; i + (1 << j) - 1 <= la; ++i) mi[i][j] = min (mi[i][j - 1], mi[i + (1 << j - 1)][j - 1]);
	// SA & height & sttable
//	if (n <= 800) {
//		// 如果你 TLE #100 #101 #137 #138 #184 #185 这几个点，可以把这段加上 
//		for (int i = 1; i <= n; ++i) sa[i] = i;
//		sort (sa + 1, sa + n + 1, [](int x, int y) {
//			for (int i = x, j = y; i <= n && j <= n; ++i, ++j) 
//				if (s[i] != s[j]) return s[i] < s[j];
//			return (n - x + 1) < (n - y + 1);
//		});
//		for (int i = 1; i <= n; ++i) rk[sa[i]] = i;
//	} else {
		int m = 50;
		for (int i = 1; i <= m; ++i) cnt[i] = 0;
		for (int i = 1; i <= n; ++i) cnt[rk[i] = s[i]]++;
		for (int i = 1; i <= m; ++i) cnt[i] += cnt[i - 1];
		for (int i = n; i >= 1; --i) sa[cnt[rk[i]]--] = i;
		
		for (w = 1; w < n; w <<= 1) {
			for (int i = 1; i <= m; ++i) cnt[i] = 0;
			int res = 0;
			for (int i = n - w + 1; i <= n; ++i) id[++res] = i;
			for (int i = 1; i <= n; ++i) if (sa[i] > w) id[++res] = sa[i] - w;
			
			for (int i = 1; i <= n; ++i) cnt[rk[i]]++;
			for (int i = 1; i <= m; ++i) cnt[i] += cnt[i - 1];
			for (int i = n; i >= 1; --i) sa[cnt[rk[id[i]]]--] = id[i];
			
//			memcpy (Rk, rk, sizeof rk); 
			swap (rk, Rk);
			int tot = 0;
			for (int i = 1; i <= n; ++i) {
				if (Rk[sa[i]] == Rk[sa[i - 1]] && Rk[sa[i] + w] == Rk[sa[i - 1] + w]) rk[sa[i]] = tot;
				else rk[sa[i]] = ++tot;
			}
			m = tot;
			if (m == n) break;
		}
//	}
	for (int i = 1, j = 0; i <= n; ++i) {
		if (rk[i] == 0) continue;
		j = max (j - 1, 0);
		while (s[i + j] == s[sa[rk[i] - 1] + j]) ++j;
		h[rk[i]] = j;
	}
	for (int i = 1; i <= n; ++i) st[i][0] = h[i];
	for (int j = 1; j <= 19; ++j) for (int i = 1; i + (1 << j) - 1 <= n; ++i) st[i][j] = min (st[i][j - 1], st[i + (1 << j - 1)][j - 1]);
}
int query (int x, int y) {
	int Lg = lg[y - x + 1];
	return min (mi[x][Lg], mi[y - (1 << Lg) + 1][Lg]); 
}
int Query (int x, int y) {
	if (x == y) return 0x3f3f3f3f;
	x++; int Lg = lg[y - x + 1];
	return min (st[x][Lg], st[y - (1 << Lg) + 1][Lg]);
}

int suf[M];
vector <int> v[M];
const int add = 5e5;
void solve () {
	int last = 0, llast = 0;
	for (int i = 1; i <= n; ++i) suf[i] = 0;
	for (int i = 1; i <= n; ++i) {
		if (bel[sa[i]] != bel[sa[last]]) llast = last;
		last = i;
		if (llast) suf[sa[i]] = Query (llast, i);
	}
	last = llast = 0;
	for (int i = n; i >= 1; --i) {
		if (bel[sa[i]] != bel[sa[last]]) llast = last;
		last = i;
		if (llast) suf[sa[i]] = max (suf[sa[i]], Query (i, llast));
	}
	for (int i = 1; i <= la; ++i) {
		v[sum[i] + add].push_back (i);
		int l = i, r = la, ans = i;
		while (l <= r) {
			int mid = l + ((r - l) >> 1);
			if (query (i, mid) >= sum[i - 1]) {
				ans = mid;
				l = mid + 1; 
			} else r = mid - 1;
		}
		suf[i] = min (suf[i], ans - i + 1);
	}
	int ans = 0;
	for (int i = 1; i <= la; ++i) {
		if (v[sum[i - 1] + add].empty () || v[sum[i - 1] + add][0] > i + suf[i] - 1) continue;
		auto pos = upper_bound (v[sum[i - 1] + add].begin (), v[sum[i - 1] + add].end (), i + suf[i] - 1) - 1;
		ans = max (ans, *pos - i + 1);
	}
	cout << ans << '\n';
	for (int i = 1; i <= la; ++i) if (!v[sum[i] + add].empty ()) v[sum[i] + add].clear (); // 记得清空 
	for (int i = 1; i <= n; ++i) s[i] = '\0'; // 记得清空 
}

bool ED;

int main () {

	ios::sync_with_stdio (false);
	cin.tie (0); cout.tie (0);
	
	cerr << "[Memory] " << (&ST - &ED) / 1024 / 1024 << " MB\n";
	
	cin >> t;
	while (t--) {
		cin >> a + 1 >> b + 1;
		la = strlen (a + 1), lb = strlen (b + 1);
		
		Splice (); // Task 2
		for (int i = 1; i <= n; ++i) sa[i] = rk[i] = 0; // 记得清空 
		__init__ (); // Task 1 & 2
		solve (); // Task 1
	}
	
	return 0;
}

```
::::
