场上做法，和官方 sol 不太一样。

首先枚举 $x$ 的位数 $d$，那么答案一定是关于 $x$ 的 $O(n)$ 次多项式。

按照 `?` 把 $s$ 分段，称第 $i$ 段为第 $i$ 个 `?` 及其后面紧跟的数；特别的，第 $0$ 段为开头的数。记第 $i$ 段的数为 $num_i$，数的长度为 $len_i$。

考虑从左到右加入段，维护多项式 $f,g$，其中 $f$ 表示当前最后一个乘号之前的多项式之和，而 $g$ 表示整个式子的多项式之和。

初始时只有第 $0$ 段，有 $f=1,g=num_0$。加入第 $i$ 段时：

- 若填入乘号，则有 $f\gets g,g\gets g\cdot num_i$；
- 若填入 $x$，则 $f$ 不变，$g\gets g\cdot10^{d+len_i}+f\cdot(x\cdot10^{len_i}+num_i)$。

每次加入一段只要两种转移相加即可，运算都是简单的。于是可以 $O(n^2)$ 递推出答案的多项式。

对 $[\max(10^{d-1},L),\min(10^d-1,R)]$ 内的 $x$ 求和是典，直接套个[正整数 $k$ 次幂前缀和](//codeforces.com/problemset/problem/622/F)就行。这一步复杂度同样是 $O(n^2)$ 的。

综上，时间复杂度 $O(n^2\log R)$，小常数跑的飞快。

场上代码比较丑，不建议参考 >=<
```cpp
using MI = Modint < 1000000007 >;
using poly = vector < MI >;
char s[2009]; int n, len, pos[2009]; ll l, r, lp, rp;
poly f, g, ff, gg; MI pw[2009], num[2009], val[2009][2009], pre[2009], suf[2009], ans;
inline ll pw10(int x) { ll z = 1; while ( x-- ) z *= 10; return z; }
inline poly add(const poly &x, const poly &y) { ... } // 多项式加多项式
inline poly mul(const poly &x, MI y)  { ... } // 多项式乘常数
inline poly mulx(const poly &x) { ... } // 多项式乘 x
inline MI qry(int c, ll x) { ... } // 正整数 c 次幂前缀和
int main()
{
	For(i, 0, 2002) For(c, 0, 2000) val[c][i] = c ? val[c - 1][i] * i : 1;
	read_cstr(s + 1), n = strlen(s + 1), read(l, r);
	For(i, 0, n) pw[i] = i ? pw[i - 1] * 10 : 1;
	For(i, 1, n)
		if ( s[i] == '?' ) pos[++len] = i;
		else num[len] = num[len] * 10 + s[i] - '0';
	pos[len + 1] = n + 1;
	For(d, 1, 18)
	{
		lp = max(l, pw10(d - 1)), rp = min(r, pw10(d) - 1);
		if ( lp > rp ) continue;
		f.clear(), g.clear(), f.push_back(1), g.push_back(num[0]);
		For(i, 1, len)
			ff = add(f, g),
			gg = add(add(mul(add(f, g), num[i]), mul(g, pw[pos[i + 1] - pos[i] - 1 + d])),
					 mulx(mul(f, pw[pos[i + 1] - pos[i] - 1]))),
			f = move(ff), g = move(gg);
		For(i, 0, (int)g.size() - 1) ans += g[i] * ( qry(i, rp) - qry(i, lp - 1) );
	}
	return println(ans.v), 0;
}
```
