:::info[闲话]

~很好的题目，使我阅读题解一个上午毫无头绪。~

:::

### 迷茫

题意翻译过来就是问是否存在合法的内向基环树森林。

首先，走了 $n + k$ 步必然在**环上**（毕竟总共才 $n$ 个点。你把访问点的顺序看成序列，根据鸽巢原理，必然出现重复的点，也就是在环上了）。

这一步不难理解，但是比较难想。如果你卡在了这一步，我推荐你知道这个性质后再做思考，否则这道题对你就没有任何提升了。

### 探索

那么，我们所有的 $a_i$ 构成的集合，就是环上点的集合，而且没有遗漏。否则，如果有一个 $a_i$ 不在环上，返回无解。

具体判定，就是我们先迭代出所有环，记录长度与个数，然后看有无 $a_i$ 不在环上即可。

检查完后，对于所有不在环上的点，必然合法。具体就是，在环确定好之后，可以通过回溯 $n + k$ 步的方法得知自己该指向哪个点。

所以，我们现在只需要看环上的点是否合法即可。

### 前行

不妨设 $m = n + k$。

以下，我们称原图中的环为**原环**，以跳 $a$ 序列得出的环为**新环**。

我们分析一下，一个长度为 $L$ 的原环，在拆解后会变成什么？

:::success[答案]
公布答案：会变成 $\gcd(L,m)$ 个长度为 $\frac{L}{\gcd(L,m)}$ 的新环。
:::

:::info[怎么得到的]
具体，我们探究原环上某一个点走几步会回到自己。

我们设原环上跳了 $x$ 次 $m$ 步后回到自己，那么有：

$$
xm \equiv 0 \pmod L
$$

$x$ 的最小正整数解就是 $\frac{L}{\gcd(L,m)}$，即新环环长。

对应的，$\gcd(L,m)$ 就是该长度新环的个数。
:::

那么有了这一步，我们反过来理解：

> $\gcd(L,m)$ 个长度为 $\frac{L}{\gcd(L,m)}$ 的新环，可以拼出一个长度为 $L$ 的原环。

这样，我们只需要枚举每一种原环的环长（$L \in \left[ 1, n \right]$），然后把 $\gcd(L,m)$ 看作容量，放入长度为 $\frac{L}{\gcd(L,m)}$ 的新环的背包内即可（注意，是完全背包，因为合成无限制）。

最后，我们查询每一种新环长的个数是否可行，不可行就无解，可行即有解。

### 接近

但是，我们观察数据范围，发现这样并不能过。可是背包这个想法感觉很上道啊，难道要放弃这个想法吗？

枚举原环环长好像无法避免，因为不枚举就没办法知道原环的拆解方法，也就没办法回推新环的组合是否合法了。

所以，我们尝试在完全背包这里下文章。能不能简化转移，或者能不能发觉性质呢？

我们观察、打标都能发现：每个新环的背包中，可达的容量，好像都是某一个基本数的倍数。

具体就是：对于两种物品的容量 $a,b$，必然存在另一种容量为 $\gcd(a,b)$ 的物品。

::::info[证明]

我们考虑对于长度为 $l$ 的新环，容量为 $a,b$ 的物品分别是怎么来的。

假设得出 $a$ 的原环长为 $L_a$，得出 $b$ 的原环长为 $L_b$，那么：

- 长 $L_a$ 的原环可以拆解成 $\gcd(L_a, m)$ 个长度为 $\frac{L_a}{\gcd(L_a,m)}$ 的新环。
- 长 $L_b$ 的原环可以拆解成 $\gcd(L_b, m)$ 个长度为 $\frac{L_b}{\gcd(L_b,m)}$ 的新环。

因此有：

$$
\begin{cases}
a = \gcd(L_a, m) \\
b = \gcd(L_b, m) \\
l = \frac{L_a}{\gcd(L_a,m)} \\
l = \frac{L_b}{\gcd(L_b,m)} \\
\end{cases}
$$

我们定义 $v_p(n)$ 为整数 $n$ 的标准分解中质因子 $p$ 的幂次。

由于：

$$
\frac{L_a}{\gcd(L_a,m)}
=
\frac{L_b}{\gcd(L_b,m)}
$$

那么对于任意质因数 $p$，有：

$$
\frac
{v_p(L_a)}
{\min\left( v_p(L_a), v_p(m) \right)}
=
\frac
{v_p(L_b)}
{\min\left( v_p(L_b), v_p(m) \right)}
$$

不妨设 $v_p(L_a) \le v_p(L_b)$，那么有：

$$
\begin{aligned}

\frac
{\min\left( v_p(L_a),v_p(L_b) \right)}
{\min\left( \min\left( v_p(L_a), v_p(L_b) \right), v_p(m) \right)}

&=

\frac
{\min\left( v_p(L_a),v_p(L_b) \right)}
{\min\left( \min\left( v_p(L_a), v_p(m) \right), \min\left( v_p(L_b), v_p(m) \right) \right)}

\\
&=

\frac
{v_p(L_a)}
{\min\left( v_p(L_a), v_p(m) \right)}

\\
&=

v_p(l)

\end{aligned}
$$

因此，有：

$$
\frac
{\gcd(L_a, L_b)}
{\gcd(\gcd(L_a,L_b),m)}
=
l
$$

等价于：

- 长 $\gcd(L_a,L_b)$ 的原环可以拆解成 $\gcd(\gcd(L_a,L_b), m)$ 个长度为 $\frac{\gcd(L_a, L_b)}{\gcd(\gcd(L_a,L_b),m)}$ 的新环。

而：

$$
\begin{aligned}

\gcd(\gcd(L_a,L_b), m)

&=

\gcd(\gcd(L_a,m), \gcd(L_b,m))

\\
&=

\gcd(a,b)

\end{aligned}
$$

故：

- 长 $\gcd(L_a,L_b)$ 的原环可以拆解成 $\gcd(a,b)$ 个长度为 $\frac{\gcd(L_a, L_b)}{\gcd(a,b)}$ 的新环。

原命题得证。

::::

因此，我们不需要真的去跑整个背包，我们只需要记录下来那个所有容量的最大公因数即可。这样，我们就把背包的时间复杂度降到了 $O(1)$。

### 胜利

下面给出代码示例。

请注意，直接交该代码不能通过。该代码仅保留程序主体部分，并且删去、改动了不影响可读性的部分。请勿尝试通过交题解代码的方式 AC 此题！

:::success[code]
```cpp
#define AC return true
#define WA return false

int n, k;
constexpr int maxn = 5e5 + 5;
constexpr int maxk = 1e9 + 1;
typedef long long ll;

int a[maxn];
bool in_circle[maxn];
int cnt[maxn]; // 记录每个长度的新环个数
int minp[maxn]; // 做背包的最大公因数

void init() {
	for(int i = 1; i <= n; i ++)
		in_circle[i] = false,
		cnt[i] = 0;
}
bool Solve() {
	read(n, k);
	init();
	for(int i = 1; i <= n; i ++) read(a[i]);
	{ // check all the circle
		for(int p, len, i = 1; i <= n; i ++) {
			if(in_circle[a[i]]) continue;
			p = a[i];
			len = 0;
			do {
				in_circle[p] = true;
				p = a[p];
				len ++;
			} while(p != a[i] && len <= n + 2);
			if(len > n + 2) WA;
			cnt[len] ++;
		}
	}
	{ // do the backpack
		for(int i = 1; i <= n; i ++) minp[i] = 0;
		for(int i = 1, tim, len; i <= n; i ++) {
			tim = gcd(i, n + k);
			len = i / tim;
			minp[len] = gcd(minp[len], tim);
		}
	}
	{// check if all the circle can be the right
		ll d;
		for(int i = 1; i <= n; i ++) {
		    if(!cnt[i]) continue;
			if(!minp[i] || (cnt[i] % minp[i])) WA;
		}
	}
	AC;
}

int mian() {
    int t;
	read(t);
	while(t --) {
		if(Solve()) printf("Yes\n");
		else printf("No\n");
	}
	return 0;
}
```
:::

### 结语

如果要输出方案怎么办？

我们可以在处理新环的时候顺便记下来每个新环所含点。然后在伪背包跑完后，按照得到的最大公因数去分配每个新环成为原环的一部分。

对于不在新环上的点，我们可以先把搞出来的原环建反边，然后倍增找到自己连到的点，连上去即可。
