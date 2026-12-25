分享一个不用字典树的做法，而且码量差不多。

因为是随机生成，所以最长公共前缀的长度极大概率不超过 $34$，把长度小于等于 $34$ 的 $s$ 的连续子串单独拉出来。

考虑如何查询单个 $data(x.y)$，显然可以枚举最长公共前缀的长度 $len$，然后查询这个区间内有没有两个相同的长度为 $len$ 的串，但是如何查询呢？对于每个串我们预处理一个 $lst$ 表示上一个与它相同的串的位置。有两个相同的串，充要条件为 $\max_{j=x}^{y} lst_j\geq x$ ，`ST` 表维护即可。

下面考虑如何一次查询多个 $data(x,y)$，仍然是枚举最长公共前缀的长度，然后对于每个长度 $len$，二分出最大的 $l$ 使得 $l$ 到 $y$ 这一段有两个长度为 $len$ 的串相等，那么 $[x,l]$ 到 $y$ 这段的答案就可以是 $len$。从小到大枚举 $len$，我们需要一个支持区间覆盖的线段树，但是这样就超时了。

考虑另辟蹊径，如果 $data(x,y)$ 的答案为 $len$，那么一定会在 $i$ 枚举到 $[1,len]$ 间各统计一次，总共统计 $len$ 次，所以不需要线段树，每次统计到给它加上就行了。

时间复杂度为 $O(n\log n)$，带有一个 $34$ 的常数，所以有点卡常。

```cpp
#include <bits/stdc++.h>
#define For(i, a, b) for (int i = (a); i <= (b); i ++)
#define foR(i, a, b) for (int i = (a); i >= (b); i --)
using namespace std;
int n, q;
char s[100005];
int f[35][17][100005];
int lg[100005], pre[17];
unordered_map <unsigned long long, int> m;
unsigned long long h[100005], hsh[100005];
unsigned long long getha (int x, int y) {return (unsigned long long) (hsh[y] - hsh[x - 1] * h[y - x + 1]);}
int query (int l, int x, int y) {
	int b = lg[y - x + 1];
	return max (f[l][b][x], f[l][b][y - pre[b] + 1]);
}
void init () {
	h[0] = 1;
	For (i, 1, 100000) h[i] = h[i - 1] * 13331;
}
void solve () {
	For (i, 0, 16) pre[i] = 1 << i;
	scanf ("%d%d%s", &n, &q, s + 1);
	For (i, 1, n) hsh[i] = hsh[i - 1] * 13331 + s[i];
	lg[1] = 0;
	For (i, 2, 100000) lg[i] = lg[i / 2] + 1;
	For (i, 1, min (n, 34) ) {
		For (j, 1, n - i + 1) {
			if (m[getha (j, j + i - 1)]) f[i][0][j] = m[getha (j, j + i - 1)];
			m[getha (j, j + i - 1)] = j;
		}
		int len = n - i + 1;
		For (j, 1, 16) For (k, 1, len - pre[j] + 1)
			f[i][j][k] = max (f[i][j - 1][k], f[i][j - 1][k + pre[j - 1]]);
		m.clear ();
	}
	while (q --) {
		int x, y;
		scanf ("%d%d", &x, &y);
		long long ans = 0;
		For (len, 1, min (n, 34) ) {
			if (x + 1 + len - 1 > n) break;
			int R = min (y, n - len + 1);
			if (query (len, x, R) < x) break;
			int l = x, r = R - 1, mid;
			while (l <= r) {
				mid = l + r >> 1;
				if (query (len, mid, R) >= mid) l = mid + 1;
				else r = mid - 1;
			}
			ans += l - x;
		}
		printf ("%lld\n", ans);
	}
}
signed main () {
	solve ();
	return 0;
}
```
