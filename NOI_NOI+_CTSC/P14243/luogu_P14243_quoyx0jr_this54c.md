水黑（本蒟蒻第一个独立写出的黑）。

对于 $l$，$r$ 的限制，套路差分，这样更好做。

对于处理形如 $[1,r)$ 与一个集合中的数的异或一堆数，可以套路数位 DP 成 $\log V$ 段。例如，对于 $100110$ 我们可以拆成 $0xxxxx$，$1000xx$，$100010x$ 的三段，其中 $x$ 符号表示这一位可以取任意。这样有什么好处呢？我们在批量处理异或时，一般会利用 01trie，而这样的若干段在 01trie 上正好对应一个完整的子树，方便我们计算答案。

现考虑一个子树内询问怎么办。发现这个询问是可以分治的，即我们讨论一个子树这一位异或 $1$ 还是 $0$ 时，这一位的贡献可以直接计算，然后把问题丢给左右儿子。但是这样方法询问时间复杂度仍然是 $O(n)$。

发现我们可能在分治的过程中大量询问某一个子树的答案，考虑记忆化。因为一个子树内部被询问第 $k$ 大时不可能超过子树的大小，因此加入记忆化后总时空复杂度均为 $O(n\log n)$。

由于这个空间是有限的，因此我们不需要查询的时候记忆化，直接在所有查询前预处理所有子树的答案就行了。

```cpp
#include <bits/stdc++.h>
#define N 100010
#define M N << 6
#define int long long
#define mod 998244353
using namespace std;
int n, q, x, nw;
bool f;
int son[M][2], cnt = 1, siz[M], dep[M];
int qp[100], qp2[100];
vector<int> kth[M];
void init(int x)
{
	if (!x) return;
	kth[x].resize(siz[x]);
	if (dep[x] == 0) return;
	init(son[x][0]);
	init(son[x][1]);
	for (int i = 0; i < siz[x]; i++)
	{
		if (i >= siz[son[x][0]]) kth[x][i] += qp[dep[x]] + kth[son[x][1]][i - siz[son[x][0]]];
		else kth[x][i] += kth[son[x][0]][i];
		if (i >= siz[son[x][1]]) kth[x][i] += qp[dep[x]] + kth[son[x][0]][i - siz[son[x][1]]];
		else kth[x][i] += kth[son[x][1]][i];
		kth[x][i] %= mod;
	}
}
inline int qry(int v, int k)
{
	if (v == 1152921504606846975) return kth[1][k];
	v++;
	nw = 1;
	int val = 0, res = 0;
	for (int i = 59; ~i; i--)
	{
		f = v >> i & 1;
		if (f)
		{
			res = (res + val * qp2[i]) % mod;
			if (k >= siz[son[nw][0]]) res += qp[i + 1] + kth[son[nw][1]][k - siz[son[nw][0]]];
			else res += kth[son[nw][0]][k];
			res %= mod;
		}
		if (k >= siz[son[nw][f]]) k -= siz[son[nw][f]], val = (val + qp2[i]) % mod, nw = son[nw][f ^ 1];
		else nw = son[nw][f];
	}
	return res;
}
signed main()
{
	qp[1] = 1, qp2[0] = 1;
	for (int i = 2; i < 70; i++) qp[i] = qp[i - 1] * 4 % mod, qp2[i - 1] = qp2[i - 2] * 2 % mod;
	cin >> n >> q;
	while (n--)
	{
		cin >> x, nw = 1, siz[1]++;
		for (int i = 59; ~i; i--)
		{
			f = x >> i & 1;
			if (!son[nw][f]) son[nw][f] = ++cnt;
			nw = son[nw][f];
			siz[nw]++;
			dep[nw] = i;
		}
	}
	dep[1] = 60;
	init(1);
	static int l, r, k;
	while (q--) cin >> l >> r >> k, k--, cout << (qry(r, k) - qry(l - 1, k) + mod) % mod << '\n';
	return 0;
}
```
