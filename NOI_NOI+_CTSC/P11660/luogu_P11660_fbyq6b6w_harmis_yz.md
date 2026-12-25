注意到 $b \le 500$，考虑暴力。我们去枚举所有的 $b$，由于 $f(x)=\lfloor \frac{x+a}{b}\rfloor=\lfloor \frac{a}{b}\rfloor+\lfloor \frac{x+a-\lfloor \frac{a}{b}\rfloor \times b}{b}\rfloor=\lfloor \frac{a}{b}\rfloor+\lfloor \frac{x + a\bmod b}{b}\rfloor$，其中 $\lfloor \frac{a}{b}\rfloor$ 对任意的 $x$ 都是一样的。所以这玩意没用。那么对于一个 $b$，可能得到不同答案的 $a$ 就只有 $O(b)$ 个了。

考虑 $A_i$ 和 $A_{i-1}$ 在 $b$ 一定的时候，$a$ 的取值范围，使得 $f(A_i)=f(A_{i-1})$。注意到 $\lfloor \frac{x+a}{b}\rfloor - \lfloor \frac{x}{b}\rfloor \le 1$，所以 $|f(A_i)-f(A_{i-1})|$ 在 $a=y$ 时的值相比 $a=0$ 时的值变化量不超过 $1$。也就是说，当 $a=0$ 时 $|f(A_i)-f(A_{i-1})| \ge 2$ 的 $(i,i-1)$ 是不可能产生贡献的。

令 $A_i \ge A_{i-1}$。对 $a=0$ 时 $f(A_i)$ 与 $f(A_{i-1})$ 的大小分类讨论：

1. $f(A_{i})=f(A_{i-1})$。记 $r_i=A_i \bmod b$。当 $a+r_i \ge b$ 时 $f(A_i)$ 的值会增加 $1$，$f(A_{i-1})$ 同理。那么 $i$ 和 $i-1$ 要么都不增加，要么都增加。则 $a$ 的取值范围为 $[0,b-\max(r_i,r_{i-1})) \cup [b-\min(r_i,r_{i-1}),b)$。
2. $f(A_i) =f(A_{i-1})+1$。那么当 $f(A_{i-1})$ 增加且 $f(A_i)$ 不增加时会产生贡献。则 $a$ 的取值范围为 $[b-r_{i-1},b-r_{i})$。

那么这样就能维护出 $l=1 \land r=n$ 时的所有答案了。现在考虑区间询问。很容易想到，记 $f_{a,b,i}$ 表示在 $a,b$ 已知时，$f(A_i)$ 是否等于 $f(A_{i-1})$。但是这样空间是 $O(b^2 n)$ 的。注意到我们的预处理是 $O(nb)$ 的复杂度，这样维护前缀和查询的复杂度是 $O(m)$ 的。考虑平衡，我们拿时间换空间，最简单的情况不难想到可以分块。我们将每 $B$ 个数在 $a,b$ 已知时的答案维护在一起，那么查询的时候就只需要暴力维护散块的答案了。这样的时间复杂度是 $O(nb+m(\frac{n}{B}+B))$ 的，空间复杂度是 $O(b^2\frac{n}{B})$ 的。当 $b=\sqrt{n}$ 时可以做到时间复杂度 $O(nb+m\sqrt{n})$，空间复杂度 $O(b^2 \sqrt{n})$。

哦，这题卡空间。
