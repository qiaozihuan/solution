（题面虽然魔怔但是不妨碍这是道挺有含金量的题）

$\min$ 值不容易维护，因此先分类讨论 $\bigoplus_{i = 1}^{n} a_i < \bigoplus_{i = 1}^{n} b_i$ 以及 $\bigoplus_{i = 1}^{n} a_i > \bigoplus_{i = 1}^{n} b_i$。下面默认做前一种情况。

我们要在 $\bigoplus b$ 有办法大于 $\bigoplus a$ 的情况下最大化 $\bigoplus a$，这通常是线性基能做的，我们把关于 $a$ 的线性基 $(fa, fb)$ 建出来，其中 $fa_i$ 代表第 $i$ 位的基，$fb_i$ 表示如果用了线性基的这一项，$b$ 会异或 $fb_i$。把不在线性基 $f$ 中的 $b$ 值再塞到线性基 $g$ 中。

重点讲一下贪心流程：（定义二元组的异或为两个元素分别异或）

- 维护一个二元组 $(cur_a, cur_b)$，和一个变量 $comp$ 。
- 从 $30$ 位枚举到 $0$ 位，设当前位是 $i$：

  - 如果这一位没有线性基，那么看看 $cur_a$ 在这一位上是否是 $1$。如果是，检测 $b$ 用 $fb_{[0, i - 1]}$ 和 $g$ 的值是否能大于等于 $comp + 2^i$，如果是，则 $comp = comp + 2 ^ i, cur = cur \oplus f$；
  - 如果这一位有线性基，那么先看我们用了这个线性基后 $cur_a$ 变大还是变小，我们检测在用和不用的情况中，$cur_a$ 相对较大的情况下，$b$ 用 $fb_{[0, i - 1]}$ 和 $g$ 的值是否能大于等于 $comp + 2^i$，如果是，$comp = comp + 2 ^ i$，并做相应的操作（用或者不用线性基）。

```cpp
/* Good Game, Well Play. */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 200010;
int T, n, res; struct Group {int a, b, id;} s[N], p[N];
Group operator ^ (Group u, Group v) {return {u.a ^ v.a, u.b ^ v.b, u.id};}
struct LB
{
	Group f[35];
	inline void reset() {for(int i = 0; i <= 34; ++i) f[i] = {0, 0, 0};}
	inline Group insert(Group cur)
	{
		for(int i = 30; i >= 0; --i)
		{
			if(!(cur.a & (1 << i))) continue;
			if(f[i].id) cur = cur ^ f[i];
			else {f[i] = cur; return {0, 0, 0};}
		}
		return cur;
	}
	inline void debug()
	{
		for(int i = 0; i <= 30; ++i)
			if(f[i].id)
				cerr << "! " << i << " " << f[i].a << " " << f[i].b << " " << f[i].id << '\n';
	}
}; LB lb, oth;
inline bool work(Group cur, int pt, long long comp)
{
	LB dp = oth;
	for(int i = pt; i >= 0; --i)
		if(lb.f[i].id)
			dp.insert({lb.f[i].b, lb.f[i].a, lb.f[i].id});
	long long res = cur.b;
	for(int i = 30; i >= 0; --i)
	{
		if(!dp.f[i].id) continue;
		if(res & (1 << i)) continue;
		res = res ^ dp.f[i].a;
	}
	return (comp <= res);
}
inline void work()
{
	lb.reset(); oth.reset();
	for(int i = 1; i <= n; ++i) p[i] = lb.insert(s[i]);
	for(int i = 1; i <= n; ++i)
	{
		swap(p[i].a, p[i].b);
		if(p[i].id) oth.insert(p[i]);
	}
	
	Group cur = {0, 0, 0}; int comp = 0;
	for(int i = 30; i >= 0; --i)
	{
		if(!lb.f[i].id)
		{
			if((cur.a & (1 << i)) && work(cur, i - 1, comp + (1 << i)))
				comp += (1 << i);
		}
		else if(cur.a & (1 << i))
		{
			if(work(cur, i - 1, comp + (1 << i))) comp += (1 << i);
			else cur = cur ^ lb.f[i];
		}
		else
		{
			if(work(cur ^ lb.f[i], i - 1, comp + (1 << i)))
				cur = cur ^ lb.f[i], comp += (1 << i);
			else;
		}
	}
	res = max(res, comp);
}
inline void sol()
{
	cin >> n; res = INT_MIN;
	for(int i = 1; i <= n; ++i) cin >> s[i].a, s[i].id = i;
	for(int i = 1; i <= n; ++i) cin >> s[i].b;
	work(); for(int i = 1; i <= n; ++i) swap(s[i].a, s[i].b); work();
	cout << res << '\n';
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> T;
	while(T--) sol();
	return 0;
}
/*

*/
```
