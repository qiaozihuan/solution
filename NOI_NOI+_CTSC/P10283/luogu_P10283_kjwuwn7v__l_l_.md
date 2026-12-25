发现一个超级复杂写法，时间复杂度和空间复杂度均为 $O(n\log_2n)$。

首先把所有人编号放到 01trie 上面，然后变成了花费 $1$ 的代价将一个人所在的节点走到他的任意儿子节点，最小化花费使得任意两人不是祖先关系。

考虑一个人的最优决策一定是找到深度最小的不被其他人覆盖的位置，然后如果走到这个节点经过了其他人，那么这个人就会被挤到另外一个儿子节点。

考虑定义（无限）有序数列 $w_{u}$ 代表，在 $u$ 到根上有若干人要到达这个子树，那么为了使得合法，每增加一人对答案的贡献是多少。由于 01trie 留的空间是非常多的，我们发现这个数列的增长的非常慢，实际上第一个数和第 $10^5$ 个数之间相差不超过 $18$，因此我们可以直接记录数列的第一个数 $w_1$ 以及 $w_1,w_1+1,w_1+2,\cdots,w_1+18$ 分别出现的次数，合并的时候直接对位相加然后保留前 $19$ 个值即可。

遇到了需要移动的点可以直接找到数列的最小值（不必要更新你存储的 $w_1$），具体实现可以看代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 1000005, K = 19;
int trie[MAXN][2], cnt[MAXN], tot = 1;
int bas[MAXN]; long long wi[MAXN][K];
long long ans;
void insert(char *str) {
	int n = strlen(str + 1); for (int i = 1, rt = 1; i <= n; i++) {
		int x = str[i] - '0'; if (trie[rt][x] == 0) trie[rt][x] = ++tot;
		rt = trie[rt][x]; if (i == n) cnt[rt]++;
	} ans -= n;
}
void merge(int &bas1, long long *w1, int bas2, const long long *w2) {
	if (bas1 <= bas2) for (int i = bas2 - bas1; i < K; i++) w1[i] += w2[i - bas2 + bas1];
	else for (int i = K - 1; ~i; i--) w1[i] = (i >= bas1 - bas2 ? w1[i - bas1 + bas2] : 0) + w2[i];
	bas1 = min(bas1, bas2);
}
void build(long long *w) {w[0] = 1; for (int i = 2; i < K; i++) w[i] = 1 << (i - 2);}
void merge(int rt, int dep) {
	if (trie[rt][0] == 0 && trie[rt][1] == 0) {
		bas[rt] = dep; build(wi[rt]);
	}
	else if (trie[rt][0] == 0 || trie[rt][1] == 0) {
		int v = trie[rt][0] | trie[rt][1]; merge(v, dep + 1);
		bas[rt] = dep + 1; build(wi[rt]); merge(bas[rt], wi[rt], bas[v], wi[v]);
	}
	else {
		merge(trie[rt][0], dep + 1); merge(trie[rt][1], dep + 1);
		memcpy(wi[rt], wi[trie[rt][0]], sizeof wi[0]); bas[rt] = bas[trie[rt][0]];
		merge(bas[rt], wi[rt], bas[trie[rt][1]], wi[trie[rt][1]]);
	}
	while (cnt[rt]--) for (int i = 0; ; i++) if (wi[rt][i]) {wi[rt][i]--; ans += bas[rt] + i; break;}
}
char str[MAXN];
int main() {
	int n; scanf("%d", &n);
	while (n--) scanf("%s", str + 1), insert(str);
	merge(1, 0); printf("%lld\n", ans);
}
```
