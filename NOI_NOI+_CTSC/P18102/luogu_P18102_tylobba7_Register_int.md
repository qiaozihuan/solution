不难观察到你只需要操作三种串：$00,11,1001$。

$1010101\cdots01$ 的串我们是无法处理的，不妨将其分为若干连续段，每段都是一个极长的 $10$ 交替的串。于是我们有一个惊人的发现：依次操作等价于将两个相邻的串同时删去一个 $1$。

所以转化为了一个序列问题：有一个长度为 $m$ 的序列 $a$，每次可以选一个 $i$ 将 $a_i,a_{i+1}$ 同时 $-1$，归零的数删去，问最后 $a$ 的总和最小是多少。这是简单的，分讨一下最大的元素是否占一半与总和的奇偶性即可。

最后需要注意头尾是否会有多余的 $0$。无非两种情况：已经有了 $0$，或者占住头尾的串不得不被删，判断一下就好了。总复杂度线性。

:::info[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 1e6 + 10;

int T, n; char s[MAXN];

int main() {
	for (scanf("%d", &T); T--; ) {
		scanf("%s", s + 1), n = strlen(s + 1);
		if (n == 1) { puts("1"); continue; }
		vector<int> t; int w = 0, tot = 0;
		for (int i = 1; i <= n; i++) {
			if (s[i] == '0') continue; int j = i;
			for (; j + 2 <= n && s[j + 1] == '0' && s[j + 2] == '1'; j += 2);
			int len = j - i + 2 >> 1; i = j;
			w = max(w, len), tot += len, t.emplace_back(len);
		}
		if (t.empty()) { puts("1"); continue; }
		if (t.size() == 1) { printf("%d\n", tot * 2 - 1 + (s[1] == '0') + (s[n] == '0')); continue; }
		bool f = w * 2 > tot; int ans = f ? w * 2 - tot : tot & 1;
		if (!ans) puts("1");
		else {
			ans <<= 1;
			if ((s[1] == '0' || f && t[0] < w) && (s[n] == '0' || f && t.back() < w)) ++ans;
			printf("%d\n", ans);
		}
	}
}
```
:::
