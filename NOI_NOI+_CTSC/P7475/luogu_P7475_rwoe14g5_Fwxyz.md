### 解题思路
看到了后缀，想到 Trie 树上子树。考虑按照它给出的优先级把所有结尾在这颗子树内的字符串排序，用平衡树维护，那么查询就解决了。考虑修改：直接把包含查询出的字符串的所有平衡树修改即可，其实就是这个字符串的结尾节点到根的路径上的所有平衡树，先删再加（因为需要把它重新排序）即可。

### 具体实现
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5, M = 2e6 + 5;
int T = 1, n, m, x, rt[N << 3], cnt, l[M], r[M], k[M], siz[M];
string a;
struct String
{
	string s;
	int cnt;
	const bool operator < (const String b) const
	{
		if (cnt ^ b.cnt)
			return cnt > b.cnt;
		return s < b.s;
	}
	const bool operator <= (const String b) const
	{
		if (cnt ^ b.cnt)
			return cnt > b.cnt;
		return s <= b.s;
	}
}t[M];
void pushup (int x)
	{siz[x] = siz[l[x]] + siz[r[x]] + 1;}
int New (String s)
{
	int x = ++ cnt;
	l[x] = r[x] = 0;
	k[x] = rand ();
	t[x] = s;
	siz[x] = 1;
	return x;
}
void split (int x, int &L, int &R, String p)
{
	if (! x)
		return L = R = 0, void ();
	if (t[x] <= p)
	{
		L = x;
		split (r[x], r[x], R, p);
	}
	else
	{
		R = x;
		split (l[x], L, l[x], p);
	}
	pushup (x);
}
void _split (int x, int &L, int &R, String p)
{
	if (! x)
		return L = R = 0, void ();
	if (t[x] < p)
	{
		L = x;
		_split (r[x], r[x], R, p);
	}
	else
	{
		R = x;
		_split (l[x], L, l[x], p);
	}
	pushup (x);
}
int merge (int x, int y)
{
	if (! x || ! y)
		return x | y;
	if (k[x] <= k[y])
		return r[x] = merge (r[x], y), pushup (x), x;
	l[y] = merge (x, l[y]);
	pushup (y);
	return y;
}
string pre (string s)
{
	int len = s.size ();
	for (int i = len - 1; i >= 0; -- i)
		if (s[i] != 'a')
		{
			s[i] -= 1;
			return s;
		}
	string res = "";
	for (int i = 1; i < len; ++ i)
		res += 'a';
	return res;
}
void Insert (int x, String s)
{
	int L, R;
	split (rt[x], L, R, s);
	rt[x] = merge (merge (L, New (s)), R);
}
void Erase (int x, String s)
{
	int L, R, l1, r1;
	split (rt[x], L, R, s);
	_split (L, L, r1, s);
	rt[x] = merge (merge (L, merge (l[r1], r[r1])), R);
}
void add (int x, String s)
{
	Erase (x, s);
	++ s.cnt;
	Insert (x, s);
}
int kth (int x, int k)
{
	int tmp = siz[l[x]] + 1;
	if (k == tmp)
		return x;
	if (k < tmp)
		return kth (l[x], k);
	return kth (r[x], k - tmp);
}

int num, son[N << 3][26];
void ins (string s)
{
	int cur = 0;
	Insert (0, {s, 0});
	for (char ch : s)
	{
		int &p = son[cur][ch - 'a'];
		if (! p)
			p = ++ num;
		Insert (p, {s, 0});
		cur = p;
	}
}
void solve ()
{
	cin >> n;
	for (int i = 1; i <= n; ++ i)
		cin >> a,
		ins (a);
	cin >> m;
	while (m --)
	{
		int cur = 0, fl = 1, x;
		cin >> a >> x;
		for (char ch : a)
		{
			cur = son[cur][ch - 'a'];
			if (! cur)
			{
				cout << "404Error\n";
				fl = 0;
				break;
			}
		}
		if (fl)
		{
			x = min (x, siz[rt[cur]]);
			String tmp = t[kth (rt[cur], x)];
			cur = 0;
			add (cur, tmp);
			for (char ch : tmp.s)
				cur = son[cur][ch - 'a'],
				add (cur, tmp);
			cout << tmp.s << '\n';
		}
	}
}
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0);
	srand (time (0));
	while (T --)
		solve ();
	return 0;
}
```
