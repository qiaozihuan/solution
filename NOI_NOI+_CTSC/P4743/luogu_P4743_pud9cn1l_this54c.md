水题。

看到动态插入和删除，由于线段树，树状数组无法解决，想到平衡树。

发现每个节点有 $M$ 个信息，不同信息之间没有关系，可以分开 push up，于是上个伸展树就做完了。

将 $N$ 与 $Q$ 看作同阶，时间复杂度 $O(NM\log N)$，轻松通过。

```cpp
#include <bits/stdc++.h>
#define N 20010
#define M 210
#define chk(x) (son[fa[x]][1] == x)
using namespace std;
int n, m, t, k, x, y;
int res[N][M], val[N][M];
int son[N][2], fa[N], siz[N], rot, cnt;
inline void upda(const int& x)
{
	siz[x] = siz[son[x][0]] + 1 + siz[son[x][1]];
	for (int i = 0; i < m; i++) res[x][i] = res[son[x][0]][i] + val[x][i] + res[son[x][1]][i];
}
inline void rtt(const int& x)
{
	int f = fa[x]; int g = fa[f]; bool op = chk(x);
	fa[x] = g; if (g) son[g][chk(f)] = x;
	son[f][op] = son[x][op ^ 1]; if (son[x][op ^ 1]) fa[son[x][op ^ 1]] = f;
	son[x][op ^ 1] = f, fa[f] = x;
	upda(f); upda(x);
}
inline void splay(int x, int& rt)
{
	for (int f; (f = fa[x]) && fa[x] != fa[rt]; rtt(x))
		if (fa[f] && fa[f] != fa[rt])
			rtt(chk(x) == chk(f) ? f : x);
	rt = x;
}
inline int kth(int k)
{
	int x = rot;
lop:
	int val = 1 + siz[son[x][0]];
	if (k > val) k -= val, x = son[x][1];
	else if (k == val) return x;
	else x = son[x][0];
	goto lop;
}
inline void ins(const int& p)
{
	int l = kth(p + 1), r = kth(p + 2);
	splay(l, rot); splay(r, son[l][1]);
	cnt++;
	siz[cnt] = 1;
	cin >> k;
	while (k--) cin >> x >> y, res[cnt][x] = val[cnt][x] = y;
	fa[cnt] = r, son[r][0] = cnt;
	upda(r), upda(l);
}
inline void qry(int l, int r)
{
	l = kth(l), r = kth(r + 2);
	splay(l, rot); splay(r, son[l][1]);
	for (int i = 0; i < m; i++) cout << res[son[r][0]][i] << ' ';
	cout << '\n';
}
inline void del(const int& p)
{
	int l = kth(p), r = kth(p + 2);
	splay(l, rot); splay(r, son[l][1]);
	fa[son[r][0]] = 0;
	son[r][0] = 0;
	upda(r), upda(l);
}
int main()
{
	cin >> n >> m;
	cnt = 2;
	rot = 1;
	son[1][1] = 2, fa[2] = 1;
	siz[1] = 2, siz[2] = 1;
	for (int i = 0; i < n; i++) ins(i);
	cin >> t;
	string op;
	static int p, q;
	while (t--)
	{
		cin >> op;
		if (op == "I") cin >> p, ins(p);
		else if (op == "D") cin >> p, del(p);
		else if (op == "QA") cout << siz[rot] - 2 << '\n';
		else if (op == "QS") cin >> p >> q, qry(p, q);
	}
	cout << "end";
	return 0;
}
```
