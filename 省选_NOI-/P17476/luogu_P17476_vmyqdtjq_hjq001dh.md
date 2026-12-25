~~如果你会 unordered_map 就不要看这篇题解了。下面的题解比我的简单多了，因为我不会用，所以只是将它换成了 $4$ 模哈希。~~

借鉴了一下[这篇题解](https://www.luogu.com.cn/article/bgmrye4x)和[这篇题解](https://www.luogu.com.cn/article/e9wrj5bp)。

### 题意：

给你一棵大小为 $(n+1)$ 字典树和一个长度为 $m$ 字符串，每次询问一个子串在这棵字典树上的失配次数 $CFail$ 和最终位置 $Dest$。每次失配就会跳过这个字符并回到根节点重新匹配。

### 思路：

##### 求字符串中每个位置开始的最后一个匹配的的位置 $f_i$。

发现就是要求最长一个前缀在字典树上出现过，于是就想到了哈希 + 二分。因为如果 $mid\le f_i$ 则 $S_{i,j}$ 一定出现过，而如果 $mid\ge f_i$ 则 $S_{i,j}$ 一定没出现过。

考虑到要求出一个字符串在字典树中是否出现，我们可以找一个大小比 $mod$ 小的桶，但是这样空间复杂度就太大了，怎么办？那就将 $mod$ 调小一点，~~这样就不用 unordered_map 了~~，不过只取模两个就不够了。我是怕不够，就取了 $4$ 个。

每次都是跳到 $f_i+2$，后面 $f_i\gets f_i+2$。

##### 倍增求答案（会的可以跳）。

设 $g_{i,j}$ 为从 $i$ 开始第 $2^i$ 个失配的位置。

- 预处理：设 $$g_{i,j} = \begin{cases}
  f_i & j=0 \\
  g_{g_{i,j-1},j-1} & j>0 \\
  \end{cases}\ $$。
- 求值：从 $j$ 的最大值到 $0$ 依次看 $g_{x,j}-1$ 与 $y$ 的关系，大于就不用管，小于等于就 $x\gets g_{x,j}$，并给 $CFail$ 增加 $2^j$。$Dest$ 就是此时 $S_{x,y}$ 的位置，用前面的哈希处理。

### 代码

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define LL long long
#define N 100005
int trie[N][26];
int p[18];
int f[N];
int d[N][18];
struct ha {
	int hs[N], h[N], ht[N * 300], po[N], mod;
} a, b, c, e;
int geta(int x, int y) {
	return a.ht[(a.h[y] - a.h[x - 1] * 1LL * a.po[y - x + 1] % a.mod + a.mod) %
				a.mod];
}
int getb(int x, int y) {
	return b.ht[(b.h[y] - b.h[x - 1] * 1LL * b.po[y - x + 1] % b.mod + b.mod) %
				b.mod];
}
int getc(int x, int y) {
	return c.ht[(c.h[y] - c.h[x - 1] * 1LL * c.po[y - x + 1] % c.mod + c.mod) %
				c.mod];
}
int gete(int x, int y) {
	return e.ht[(e.h[y] - e.h[x - 1] * 1LL * e.po[y - x + 1] % e.mod + e.mod) %
				e.mod];
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int T;
	cin >> T;
	a.mod = 29999999;
	b.mod = 29999989;
	c.mod = 29961559;
	e.mod = 30000001;
	p[0] = 1;
	a.po[0] = 1;
	b.po[0] = 1;
	c.po[0] = 1;
	e.po[0] = 1;
	for (int i = 1; i <= 17; i++) p[i] = p[i - 1] * 2;
	for (int i = 1; i <= 100000; i++) {
		a.po[i] = (a.po[i - 1] * 27LL) % a.mod;	 // 其实不用LL
		b.po[i] = (b.po[i - 1] * 27LL) % b.mod;
		c.po[i] = (c.po[i - 1] * 27LL) % c.mod;
		e.po[i] = (e.po[i - 1] * 27LL) % e.mod;
	}
	while (T--) {
		memset(d, 0, sizeof(d));
		int n, m, q;
		cin >> n >> m >> q;
		for (int i = 1; i <= n; i++) {
			int fa;
			char ch;
			cin >> fa >> ch;
			trie[fa][ch - 'a'] = i;
			a.hs[i] = (a.hs[fa] * 27LL + ch - 'a' + 1) % a.mod;
			a.ht[a.hs[i]] = i;
			b.hs[i] = (b.hs[fa] * 27LL + ch - 'a' + 1) % b.mod;
			b.ht[b.hs[i]] = i;
			c.hs[i] = (c.hs[fa] * 27LL + ch - 'a' + 1) % c.mod;
			c.ht[c.hs[i]] = i;
			e.hs[i] = (e.hs[fa] * 27LL + ch - 'a' + 1) % e.mod;
			e.ht[e.hs[i]] = i;
		}
		string s;
		cin >> s;
		for (int i = 1; i <= m; i++) {
			a.h[i] = (a.h[i - 1] * 27LL + s[i - 1] - 'a' + 1) % a.mod;
			b.h[i] = (b.h[i - 1] * 27LL + s[i - 1] - 'a' + 1) % b.mod;
			c.h[i] = (c.h[i - 1] * 27LL + s[i - 1] - 'a' + 1) % c.mod;
			e.h[i] = (e.h[i - 1] * 27LL + s[i - 1] - 'a' + 1) % e.mod;
		}
		for (int i = 1; i <= m; i++) {
			int l = i - 1, r = m;
			while (l < r) {
				int mid = (l + r + 1) >> 1;
				if (geta(i, mid) && getb(i, mid) && getc(i, mid) &&
					gete(i, mid)) {
					l = mid;
				} else {
					r = mid - 1;
				}
			}
			f[i] = l + 2;
		}
		for (int i = 1; i <= m; i++) {
			d[i][0] = f[i];
		}
		d[m + 1][0] = m + 2;
		d[m + 2][0] = m + 2;
		for (int l = 1; l <= 17; l++) {
			for (int i = 1; i <= m + 2; i++) {
				d[i][l] = d[d[i][l - 1]][l - 1];
			}
		}
		while (q--) {
			int x, y, fail = 0;
			cin >> x >> y;
			for (int i = 17; i >= 0; i--) {
				if (d[x][i] <= y + 1) {
					x = d[x][i];
					fail += p[i];
				}
			}
			cout << fail << " "
				 << min(min(geta(x, y), getb(x, y)),
						min(getc(x, y), gete(x, y)))
				 << endl;
			// 如果哈希冲突时应找到最早的，因为后面会覆盖前面的，但大概率不会把4个都覆盖了
		}
		for (int i = 1; i <= n; i++) {
			a.ht[a.hs[i]] = 0;
			b.ht[b.hs[i]] = 0;
			c.ht[c.hs[i]] = 0;
			e.ht[e.hs[i]] = 0;
		}  // 多测只需清空覆盖过的
	}
	return 0;
}

```
:::

##### [警示后人](https://www.luogu.com.cn/discuss/1387727)

请求通过\~
