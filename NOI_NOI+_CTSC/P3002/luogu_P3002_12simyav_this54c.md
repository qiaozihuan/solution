贪心题。

考虑到这个操作其实是将第二个字符串分成若干段使得每一段都是第一个字符串的子串，求最少分隔段数。

第一眼存在一个非常直接的贪心，而且似乎非常对：每次贪心的选一个最长满足是第一个字符串子串的前缀，然后删掉这个前缀。

想了一下，似乎没法举出反例，于是考虑证明这样构造的方案一定是最优方案之一。

考虑反证法，假设存在一个比当前方案更优的方案，即这个方案段数小于当前方案且合法。

尝试构造这样的一段东西，满足不存在任意一个新方案段完全包含一个旧方案段，且新方案段右端点大于这个被包含的旧方案段的右端点。不难发现，一个一个添加，新方案第一段右端点一定不能大于旧方案第一段右端点，新方案第二段右端点一定不能大于旧方案第二段右端点，以此类推，新方案由于段数小于旧方案段数，所以新方案最后一段够不到序列最右段，所以这个东西没法构造出来。

所以，一定存在一个新方案段完全包含一个旧方案段，且新方案段右端点大于这个被包含的旧方案段的右端点。然后可以发现，如果存在这个东西，意味着我们在尝试构造旧方案这个被包含的段时，还能继续向右尝试，违背我们的构造方法，出现矛盾，因此得证这个构造的最优性。

然后对于这个构造方法，想要快速实现可以用后缀数组或者后缀自动机。很显然后缀自动机只需要在其转移边上跑直到跑到空节点即可，实现简易，故作者使用了后缀自动机解决。

```cpp
#include <bits/stdc++.h>
#define N 100010
using namespace std;
int n, m, ans = 1;
int nxt[N][26], len[N], fa[N], lst = 1, cnt = 1;
inline void ins(const int& v)
{
	int p = lst; int nw = lst = ++cnt;
	len[nw] = len[p] + 1;
	while (p && !nxt[p][v]) nxt[p][v] = nw, p = fa[p];
	if (!p) fa[nw] = 1;
	else
	{
		int q = nxt[p][v];
		if (len[q] == len[p] + 1) fa[nw] = q;
		else
		{
			int sp = ++cnt; len[sp] = len[p] + 1, fa[sp] = fa[q];
			for (int i = 0; i < 26; i++) nxt[sp][i] = nxt[q][i];
			fa[q] = fa[nw] = sp;
			while (p && nxt[p][v] == q) nxt[p][v] = sp, p = fa[p];
		}
	}
}
int main()
{
	cin >> n >> m;
	char c;
	while (n--) cin >> c, ins(c - 'A');
	int nw = 1;
	while (m--)
		if (cin >> c, nxt[nw][c - 'A']) nw = nxt[nw][c - 'A'];
		else nw = nxt[1][c - 'A'], ans++;
	cout << ans;
	return 0;
}
```
