题目链接：[$\texttt{Link}$](https://www.luogu.com.cn/problem/P9196)

给出一种只需要字符串哈希和 STL 的方法。

## $\textbf{Description}$

给定 $n$ 个字符串，这些字符串构成的集合记为 $\{S\}$。

现有 $m$ 个询问，每次询问给出两个字符串 $P,Q$，表示查询 $\{S\}$ 中满足 $P$ 为前缀且 $Q$ 为后缀的字符串的个数。

$1\le n,m\le 10^5,\,1\le |S_i|,|P_i|,|Q_i|\le 10^5,1\le \sum|S_i|,\sum|P_i|,\sum|Q_i|\le2\times10^6$。

## $\textbf{Solution}$

下文中哈希表的时间复杂度看成均摊 $\mathcal O(1)$。

### $\textbf{10 pts}$

判断一个字符串是否为另一个字符串的前 / 后缀，考虑 Hash。

那么有一个很显然的暴力可以写：

对于 $\{S\}$ 中的每个字符串，维护两个集合（`std::map` 或者 `std::set`），分别存前缀和后缀的 Hash 值。查询的时候先对 $P$ 和 $Q$ 进行 Hash，然后 $\mathcal O(n)$ 扫描每个字符串，判断 $P$ 和 $Q$ 的 Hash 值是否属于字符串的前 / 后缀集即可。

时间复杂度：读入与预处理 $\mathcal O(\sum|P_i|+\sum|Q_i|+\sum|S_i|)$，查询 $\mathcal O(nm)$。

### $\textbf{35 pts}$

上述做法以原字符串为对象，我们不妨换个角度，以前后缀 Hash 值为对象。

依然使用哈希表，给每个 Hash 值映射一个 `bool` 数组，查询等价于在前 / 后缀 Hash 值对应的 `bool` 数组中寻找同时为 $1$ 的下标个数。

容易优化为 `std::bitset`，查询的时候两个 `std::bitset` 与一下就行。

时间复杂度：读入与预处理 $\mathcal O(\sum|P_i|+\sum|Q_i|+\sum|S_i|)$，查询 $\mathcal O\left(\dfrac{nm}\omega\right)$。

### $\textbf{100 pts}$

$35\text{ pts}$ 做法的瓶颈在于空间。

MLE 肯定是 `std::map` 炸了。上述做法对每个字符串都保存它所有的前后缀，但是查询不一定用得到，十分浪费。

考虑离线。把 $\{S\}$ 全部存下来，预处理留到后面，先读询问。把所有 $P$ 和 $Q$ 对应的 Hash 值用 `std::map` 记录下来。

然后才是预处理。基本框架依然不变，不同的是仅在当前 Hash 值在询问中有出现时才在对应的 `std::bitset` 上修改。

空间复杂度：$\mathcal O(\sum|S_i|)$ 个 `std::bitset` $\to$ $\mathcal O(m)$ 个 `std::bitset`。

时间复杂度：读入与预处理 $\mathcal O(\sum|P_i|+\sum|Q_i|+\sum|S_i|)$，查询 $\mathcal O\left(\dfrac{nm}\omega\right)$。

---

upd：

本来这里是卡常教程，因为我本来用的是 `std::unordered_map`。

但是如果你用 `__gnu_pbds::gp_hash_table` 的话更本不用卡常。。。

## $\textbf{AC Code}$

```cpp
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#define rep(i, st, ed) for(int i = (st); i <= (ed); i++)
#define per(i, st, ed) for(int i = (st); i >= (ed); i--)
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) ? EOF : *p1++)
char buf[1 << 20], *p1 = buf, *p2 = buf;
template <typename _Tp> inline void read(_Tp& x) {
	char c = gc(); x = 0; bool f = 0;
	for(; !std::isdigit(c); c = gc()) f |= c == '-';
	for(; std::isdigit(c); c = gc()) x = (x << 1) + (x << 3) + (c ^ 48);
	f ? x = ~x + 1 : 1;
}
inline void read(std::string& x) {
	x.clear(); char c = gc(); while(!std::isalpha(c)) c = gc();
	while(std::isalpha(c)) x.push_back(c), c = gc();
}
template <typename _Tp, typename ...Args>
inline void read(_Tp& x, Args& ...args) {
	read(x), read(args...);
}

typedef long long i64;
typedef unsigned long long ui64;
constexpr int N = 1e5 + 5;
constexpr ui64 base = 233;
__gnu_pbds::gp_hash_table<ui64, std::bitset<N>> pre, suf;
__gnu_pbds::gp_hash_table<ui64, bool> p, q;
std::pair<ui64, ui64> qry[N];
std::string S[N], P, Q;
int n, m;

inline ui64 zip(char c) { return c - 'A' + 1; }
signed main() {
	read(n, m); rep(i, 1, n) read(S[i]);
	for(int i = 1, l1, l2; i <= m; i++) {
		read(P, Q);
		ui64 Hash1 = 0, Hash2 = 0;
		l1 = P.size(), l2 = Q.size();
		P = '#' + P, Q = '#' + Q;
		for(int j = 1; j <= l1; j++) Hash1 = Hash1 * base + zip(P[j]);
		for(int j = l2; j >= 1; j--) Hash2 = Hash2 * base + zip(Q[j]);
		p[Hash1] = 1, q[Hash2] = 1;
		qry[i] = std::make_pair(Hash1, Hash2);
	}
	for(int i = 1, len; i <= n; i++) {
		len = S[i].size(), S[i] = '#' + S[i];
		ui64 Hash1 = 0, Hash2 = 0;
		for(int j = 1; j <= len; j++) {
			Hash1 = Hash1 * base + zip(S[i][j]);
			Hash2 = Hash2 * base + zip(S[i][len - j + 1]);
			if(p[Hash1]) pre[Hash1].set(i);
			if(q[Hash2]) suf[Hash2].set(i);
		}
	}
	rep(i, 1, m) printf("%d\n", (int)(pre[qry[i].first] & suf[qry[i].second]).count());
	return 0;
}
```
