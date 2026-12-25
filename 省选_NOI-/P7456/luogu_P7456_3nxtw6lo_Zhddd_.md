题意：给定 $n$ 个模式串和一个文本串，问要拼成文本串最少需要几个模式串。其中模式串可重叠。

设 $f_i$ 为拼成文本串前 $i$ 位所需要的模式串个数最小值。

对于文本串的前 $i$ 位组成的前缀，如果有很多模式串与这个前缀的后缀相匹配，那么选其中长度最大的一定更优，设其中长度最大的模式串的长度为 $L$，那么可以列出状态转移方程：

$$f_i \gets \min (f_j) + 1$$

其中 $j$ 满足 $i - L\le j\le i - 1$。

一开始，如果前 $i$ 位能被一个模式串直接表示出来，$f_i \gets 1$，否则 $f_i \gets inf$。最后，如果 $f_{slen} > slen$（其中 $slen$ 为文本串的长度），说明运算过程中有 $inf$ 的参与，即不可能通过已有的模式串表达出来。

现在要解决的问题是 $L$ 怎么求与 $f_i$ 怎么维护。前者将模式串建成 AC 自动机，可以直接求得，后者因为要支持单点修改和区间查询最小值，所以可以使用线段树。

时间复杂度：$O(n\log n)$。

```cpp
#include <iostream>
#include <cstdio>
#include <cstring>
using namespace std;
const int N = 3e5 + 10, INF = 3e5 + 10;
int n, idx, dep[N], tr[N][26], len[N], q[N], ne[N];
char s[N], str[N];
// s 为文本串，str 为模式串，tr 为 Trie 树，segtr 为线段树。
struct Node{
	int l, r, minn;
} segtr[N * 4];
void insert() {
	int p = 0;
	for (int i = 0; str[i]; i++) {
		int u = str[i] - 'a';
		if (!tr[p][u]) tr[p][u] = ++idx, dep[idx] = dep[p] + 1;
		p = tr[p][u];
	} 
	len[p] = dep[p];
} 
void buildTrie() {
	int hh = 0, tt = -1;
	for (int i = 0; i < 26; i++) {
		if (tr[0][i]) q[++tt] = tr[0][i];
	}
	while (hh <= tt) {
		int p = q[hh++];
		for (int i = 0; i < 26; i++) {
			int u = tr[p][i];
			if (!u) tr[p][i] = tr[ne[p]][i];
			else {
				ne[u] = tr[ne[p]][i];
				q[++tt] = u;
			}
		} 
		len[p] = max(len[ne[p]], len[p]);
	}
}
void pushup(int u) {
	segtr[u].minn = min(segtr[u << 1].minn, segtr[u << 1 | 1].minn);
}
void buildSegtree(int u, int l, int r) {
	segtr[u] = {l, r, INF};
	if (l != r) {
		int mid = (l + r) >> 1;
		buildSegtree(u << 1, l, mid);
		buildSegtree(u << 1 | 1, mid + 1, r);
		pushup(u);
	}
}
void modify(int u, int x, int k) {
	if (segtr[u].l == segtr[u].r && segtr[u].l == x) segtr[u].minn = k;
	else {
		int mid = (segtr[u].l + segtr[u].r) >> 1;
		if (x <= mid) modify(u << 1, x, k);
		else modify(u << 1 | 1, x, k);
		pushup(u);
	}
}
int query(int u, int l, int r) {
	if (l <= segtr[u].l && segtr[u].r <= r) return segtr[u].minn;
	int mid = (segtr[u].l + segtr[u].r) >> 1, res = INF;
	if (l <= mid) res = min(res, query(u << 1, l, r));
	if (r > mid) res = min(res, query(u << 1 | 1, l, r));
	return res;
}
int main() {
	scanf("%d%s", &n, s + 1);
	for (int i = 0; i < n; i++) {
		scanf("%s", str);
		insert();
	}
	buildTrie();
	buildSegtree(1, 1, (int)strlen(s + 1));
	for (int i = 1, j = 0; s[i]; i++) {
		int u = s[i] - 'a';
		j = tr[j][u];
		int t;
		if (i - len[j] >= 1) t = query(1, i - len[j], i - 1) + 1;
		else t = 1;
		modify(1, i, t);
	}
	int ans = query(1, (int)strlen(s + 1), (int)strlen(s + 1));
	if (ans > (int)strlen(s + 1)) printf("-1");
	else printf("%d", ans);
	return 0;
} 
```
