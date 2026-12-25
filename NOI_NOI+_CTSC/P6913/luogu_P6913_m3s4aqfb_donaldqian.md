考试题，感谢 [JDScript0117](https://www.luogu.com.cn/user/910593) 提供的解法。

为了方便，我们设 $f(i)$ 表示平行四边形面积为 $i$ 时的答案。这篇 [题解](https://www.luogu.com.cn/article/qlptdn76) 已经证明 $f(n) = \sum\limits_{a\ge 1}d(a)d(n-a)$，这里 $d(n)$ 表示 $n$ 的因子个数，并假设负数的 $d$ 为 $0$。

$$
\begin{align*}
f(n)&=\sum\limits_{a+b=n}d(a)d(b)\\
&=\sum\limits_{a+b=n}\sum\limits_{x|b}d(a)\\
&=\sum\limits_{x\ge 1}\sum\limits_{k\ge 1}d(n-xk)\\
&=\sum\limits_{x=1}^n\sum\limits_{i=1}^{n-1}[i\bmod x=n\bmod x]\times d(i)\\
&=\sum\limits_{x=1}^{B-1}\sum\limits_{i=1}^{n-1}[i\bmod x=n\bmod x]\times d(i)+\sum\limits_{x=B}^n\sum\limits_{k\ge 1}^{\lfloor\frac{n}{x}\rfloor}d(n-xk)
\end{align*}
$$

其中 $B$ 是某个值。我们发现前面一坨容易 $O(nB)$ 处理，考虑后面一坨怎么做。

定义 $g(i,x)=\sum\limits_{j\ge 0}d(i-xj)=g(i-x,x)+d(i)$，其中第二维值域为 $O(\frac{n}{B})$，可以 $O(\frac{n^2}{B})$ 处理。

那么我们有 $\sum\limits_{x=B}^n\sum\limits_{k= 1}^{\lfloor\frac{n}{x}\rfloor}d(n-xk)=\sum\limits_{k=1}^{\lfloor\frac{n}{B}\rfloor}g(n-Bk,k)$，故也可以 $O(\frac{n^2}{B})$ 计算，显然 $B=\sqrt n$ 时有最优复杂度 $O(n^{\frac{3}{2}})$。

然后每次询问可以用 st 表做到 $O(1)$，最后复杂度 $O(n^{\frac{3}{2}}+n\log n+T)$。（不会 st 表的小朋友可以用线段树哦！）

代码。
```cpp
#define R 500000

const int maxn = 500010, B = 710;
int f[B], s[maxn], d[maxn], a[maxn];

bool operator > (pii x, pii y) { return x.first == y.first ? x.second < y.second : x.first > y.first; }
pii max_ (pii x, pii y) { return x > y ? x : y; }
pii st[maxn][19];

signed main () {
	for (int i = 1; i <= R; i++) {
		for (int j = i; j <= R; j += i) d[j]++;
	}
	for (int j = 1; j < B; j++) {
		int lst = 0;
		for (int i = 0; i < j; i++) f[i] = 0;
		for (int i = 1; i <= R; i++) {
			if (++lst == j) lst = 0;
			if (j <= i) a[i] += f[lst];
			f[lst] += d[i];
		}
	}
	for (int j = 1; j <= B; j++) {
		for (int i = 1; i <= R; i++) {
			if (j * B <= i) a[i] += s[i - j * B];
			s[i] = (i < j ? 0 : s[i - j]) + d[i];
		}
	}
	for (int i = 1; i <= R; i++) st[i][0] = {a[i], i};
	for (int j = 1; j < 19; j++) {
		for (int i = 1; i <= R; i++) if (i + (1 << j) - 1 <= R) {
			st[i][j] = max_ (st[i][j - 1], st[i + (1 << (j - 1))][j - 1]);
		}
	}
	int t, l, r, len; read (t);
	while (t--) {
		read (l), read (r), len = log2 (r - l + 1);
		pii ans = max_ (st[l][len], st[r - (1 << len) + 1][len]);
		printf("%d %d\n", ans.second, ans.first);
	}
	return 0;
}
```
