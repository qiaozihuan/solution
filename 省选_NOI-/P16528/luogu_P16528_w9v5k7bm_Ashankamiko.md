## 思路
首先可以想到用 01-trie 进行贪心，但这样的时空复杂度 $O(n \log V)$，炸了。

将 $m$ 的最高位提取出来，设这位为 $k$。容易发现 $x$ 能配对当且仅当之前有一个数 $y$，满足 $\lfloor \frac{x}{2^k} \rfloor = \lfloor \frac{y}{2^k} \rfloor$，因为这代表了大于等于 $m$ 的那些位相同，异或之后可以消除。还有一种特殊的情况，$\lfloor \frac{x}{2^k} \rfloor = \lfloor \frac{y}{2^k} \rfloor \oplus 1$，这种时候需要特判一下 $x \oplus y < m$。

由于匹配对是相邻的，所以匹配上之后要将当前的数清空。

时间复杂度 $O(n)$，空间复杂度 $O(V)$。
### 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define in cin
#define out cout
const int N = 5e7 + 5;
int mp[N], nums[(int)5e6 + 5], cnt;
inline int read() { //不加快读可能TLE
	int res = 0;
	char ch = getchar();
	while (!isdigit(ch)) ch = getchar();
	while (isdigit(ch)) res = res * 10 + ch - '0', ch = getchar();
	return res;
}
signed main() {
	int n = read(), m = read();
	int k = __lg(m);
	while (n--) {
		int x = read();
		if (mp[x >> k] || (mp[(x >> k) ^ 1] && (x ^ mp[(x >> k) ^ 1]) < m)) {
			putchar('Y');
			for (int i = 1; i <= cnt; i++) mp[nums[i] >> k] = 0;
			cnt = 0;
		} else {
			putchar('N');
			nums[++cnt] = mp[x >> k] = x;
		}
	}
	return 0;
}
```
