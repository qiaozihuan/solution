首先有这样一个事实：

- 假如存在走到 $(1, 0)$ 和 $(0, 1)$ 的方案，那么对于任意的点 $(X, Y)$，只需要将 $(1, 0)$ 的路径重复 $X$ 次，将 $(0, 1)$ 的路径重复 $Y$ 即可达到目标。

也就是说，存在走到 $(1, 0)$ 和 $(0, 1)$ 的路径实际上是 $P(a, b) = 1$ 所需要满足的**最小**条件。

而 $(1, 0)$ 和 $(0, 1)$ 的路径本质也相同，只需要将 $(1, 0)$ 路径的横、纵坐标调换即可得到 $(0, 1)$。

所以我们最终就是要求出，存不存在一种路径可以走到 $(1, 0)$。

其次，我们可以将一条路径分成两部分：前一部分由 $(X, Y)$ 变到 $(X+ax, Y+by)$，后一部分由 $(X, Y)$ 变到 $(X + bp, Y + aq)$。

这是因为地图没有限制，同样的一步，先走或者后走没有区别。


$$
 \ 
$$


然后试着将横纵坐标分开讨论：

- 对于纵坐标，我们需要找到一组 $x, y$，满足：
  $$
  ax + by = 0
  $$
  

  也就是说，纵坐标从 $0$ 出发，走了 $x$ 个 $a$ 步，$y$ 个 $b$ 步，最后纵坐标变为 $0$。不难看出，$|ax| = |by| = k \times {\rm lcm}(a, b)$。也就是说这两项的绝对值必须相同，且为 ${\rm lcm}(a, b)$ 的若干倍。此时有：
  $$
  \begin{aligned}
  x = k \times \frac{b}{\gcd(a, b)}\\
  y = - k \times \frac{a}{\gcd(a, b)}\\
  \end{aligned}
  $$
  似乎并没有起到什么限制，于是再看横坐标。

- 对于横坐标，我们需要找到一组 $p_1, q_1, p_2, q_2$，满足：
  $$
  (p_1 - q_1)a + (p_2 - q_2)b = 1
  $$
  且有：
  $$
  \begin{aligned}
  p_1 + q_1 = y\\
  p_2 + q_2 = x\\
  \end{aligned}
  $$
  从含义上来讲，就是横坐标走了 $p_1$ 个 $+a$，走了 $q_1$ 个 $-a$，走了 $p_2$ 个 $+b$，走了 $q_2$ 个 $-b$。

  无论这些 $p, q$ 如何，我们都能由**裴蜀定理**得知，这个方程有解的充要条件是 $\gcd(a, b) = \gcd((p_1 - q_1), (p_2 - q_2)) = 1$，这是我们得到的第一条限制。

  再来观察这些 $p, q$。由于有 $p_1 + q_1 = y$ 的限制，若 $p_1$ 增加 $1$，则 $q_1$ 一定会减少 $1$。所以能看出 $(p_1 - q_1)$ 奇偶性是固定的。至于具体是奇是偶，如果我们取 $q_1 = 0$，那么此时 $p_1 = y - q_1 = y$，也就是说 $(p_1 - q_1)$ 与 $y$ 奇偶性相同。

  同理，$(p_2 - q_2)$ 与 $x$ 奇偶性也相同。

  再者，$(p_1 - q_1)a$  和 $ (p_2 - q_2)b$ 这两项奇偶性一定不同，因为相同的话不可能减出来 $1$。
  $$
   \ 
  $$
  有了这些，我们回到纵坐标的那两个式子：
  $$
  \begin{aligned}
  x = k \times \frac{b}{\gcd(a, b)}\\
  y = - k \times \frac{a}{\gcd(a, b)}\\
  \end{aligned}
  $$
  由于 $\gcd(a, b) = 1$，所以：
  $$
  \begin{aligned}
  x = k \times b\\
  y = - k \times a\\
  \end{aligned}
  $$
  此时 $x, y$ 的奇偶性由 $a, b, k$ 来决定。不难发现，当 $k$ 取偶数时，$x, y$ 也为偶数，所以 $(p_1 - q_1)$ 和 $(p_2 - q_2)$ 也是偶数，那么此时 $(p_1 - q_1)a + (p_2 - q_2)b = 1$ 这个式子一定无解。因为两项都是偶数，一定减不出来 $1$。

  所以 $k$ 一定取奇数，也就是说对 $x, y$，对 $(p_1 - q_1), (p_2 - q_2)$ 的奇偶性没有任何影响。

  因此 $(p_1 - q_1)$ 的奇偶性与 $a$ 相同，$(p_2 - q_2)$ 的奇偶性与 $b$ 相同。因此，在保证 $(p_1 - q_1)a$  和 $ (p_2 - q_2)b$ 这两项奇偶性不同的条件下，我们得出结论：**$a, b$ 奇偶性一定不同**。

因此，对于 $a, b$，满足 $p(a, b) = 1$ 的条件是 $\gcd(a, b) = 1$ 且 $a, b$ 奇偶性不同。

$$
 \ 
$$

接下来考虑求解答案：

$$
\sum \limits_{a=1}^n \sum \limits_{b=1}^n p(a, b) = \sum \limits_{a=1}^n \sum \limits_{b=1}^n [\gcd(a, b) = 1 (a + b) \wedge \bmod 2 = 1]
$$

然后可以令 $b \leq a$：

$$
2 \sum \limits_{a=1}^n \sum \limits_{b=1}^a [\gcd(a, b) = 1 \wedge (a + b) \bmod 2 = 1]
$$

这时你会发现 $(a+b) \bmod 2 = 1$ 这个条件不好处理，所以考虑转化一下。如何转化呢？你会发现，若 $(a+b)$ 是奇数，那么 $(a-b)$ 也一定是奇数。同时，此时 $\gcd(a, a-b)$ 也等于 $1$。所以有：

$$
2 \sum \limits_{a=1}^n \sum \limits_{b=1}^a [\gcd(a, a-b) = 1 \wedge (a - b) \bmod 2 = 1]
$$

这样就可以枚举 $a-b$ 了：

$$
2 \sum \limits_{a=1}^n \sum \limits_{b=0}^{a-1} [\gcd(a, b) = 1 \wedge b \bmod 2 = 1]
$$

这时可以设 $f(x)$ 表示 **$\leq x$ 且与 $x$ 互质的奇数个数**，那么答案就是：

$$
2 \sum \limits_{i = 1}^n f(i) - 2
$$

（减 $2$ 是因为，$1$ 和 $1$ 互质，且 $1$ 为因数，要减去 $2f(1)$）

然后考虑怎么求 $f(i)$。

- 首先考虑 $i$ 是一个偶数，那么不难发现，所有 $\leq i$ 且与 $i$ 互质的数字，一定都没有 $2$ 这个质因子，也就是说**一定是奇数**，所以此时 $f(i) = \varphi(i)$。

- 然后考虑 $i$ 是一个奇数。还是设 $x$ 是 $\leq i$ 且与 $i$ 互质的一个奇数，也就是说 $\gcd(x, i) = 1$，那么显然有 $\gcd(i-x, i) = 1$。这里的 $i-x$ 一定是一个偶数，也就是不符合 $f$ 的条件。所以此时 $f(i) = \frac{\varphi(i)}{2}$

当然，$f(1)$ 需要特判。 


$$
 \ 
$$


继续化式子：
$$
\begin{aligned}
ans(n) = & 2 \sum \limits_{i = 1}^n f(i) - 2\\
= & 2 \left( \sum \limits_{i = 1}^n \varphi(i) [i \bmod 2 = 0] + \sum \limits_{i = 1}^n \frac{\varphi(i)}{2} [i \bmod 2 = 1] \right) - 2\\
= & 2 \sum \limits_{i = 1}^n \varphi(i) [i \bmod 2 = 0] + \sum \limits_{i = 1}^n \varphi(i) [i \bmod 2 = 1] - 2\\
= & \sum \limits_{i=1}^n \varphi(i) + \sum \limits_{i=1}^n \varphi(i) [i \bmod 2 = 0] - 2\\
\end{aligned}
$$
考虑一下 $\sum \limits_{i=1}^n \varphi(i) [i \bmod 2 = 0]$ 的意义，如果我们将 $n$ 变为 $\left\lfloor \frac{n}{2} \right\rfloor$，那么对于所有 $i = 2k$（其中 $k$ 是奇数），有 $\varphi(i) = \varphi(k)$（积性函数性质）；对于所有 $i = 2k$（其中 $k$ 是偶数），有 $\varphi(i) = 2\varphi(k)$（质因子不变，数字变为原来的两倍）。

所以有：

$$
\begin{aligned}
& \sum \limits_{i=1}^n \varphi(i) + \sum \limits_{i=1}^n \varphi(i) [i \bmod 2 = 0] - 2\\
= & \sum \limits_{i=1}^n \varphi(i) + \left( 2 \sum \limits_{i = 1}^{\left\lfloor \frac{n}{2} \right\rfloor} \varphi(i) [i \bmod 2 = 0] + \sum \limits_{i = 1}^{\left\lfloor \frac{n}{2} \right\rfloor} \varphi(i) [i \bmod 2 = 1] \right) - 2\\
= & \sum \limits_{i=1}^n \varphi(i) + ans \left( \left\lfloor \frac{n}{2} \right\rfloor \right)\\
\end{aligned}
$$

所以最终有：

$$
ans(n) = \sum \limits_{i=1}^n \varphi(i) + ans \left( \left\lfloor \frac{n}{2} \right\rfloor \right)
$$
$ans$ 的求解是 $\mathcal{O}(\log n)$ 的，而求 $\varphi$ 的前缀和可以杜教筛做到 $\mathcal{O}(n^{\frac{2}{3}})$，这里不多赘述。

总时间复杂度 $\mathcal{O}(n^{\frac{2}{3}} \log n)$。

Code:

```cpp
#include <iostream>
#include <cstdio>
#include <unordered_map>
using namespace std;
typedef unsigned long long ull;

const int maxn = 1e7 + 5;
const int maxk = 1e7;

int T, tot;
int prime[maxn>>1];
bool not_prime[maxn];
ull n, ans;
ull phi[maxn];
unordered_map<ull, ull> mp;

inline void prework() {
	phi[1] = 1;
	for(int i = 2; i <= maxk; i++) {
		if(!not_prime[i]) prime[++tot] = i, phi[i] = i-1;
		for(int j = 1; j <= tot && i*prime[j] <= maxk; j++) {
			not_prime[i*prime[j]] = true;
			if(i%prime[j] == 0) {
				phi[i*prime[j]] = phi[i] * prime[j];
				break;
			}
			phi[i*prime[j]] = phi[i] * phi[prime[j]];
		}
	}
	for(int i = 2; i <= maxk; i++) phi[i] += phi[i-1];
}

inline ull f(ull x) {
	if(x&1) return ((x+1) >> 1) * x;
	else return (x >> 1) * (x+1);
}

ull sum(ull x) {
	if(x <= maxk) return phi[x];
	if(mp[x]) return mp[x];
	ull res = f(x);
	for(ull l = 2, r; l <= x; l = r+1) {
		r = x/(x/l);
		res -= (r-l+1) * sum(x/l);
	}
	return mp[x] = res;
}

int main() {
	prework();
	scanf("%d", &T);
	while(T--) {
		scanf("%llu", &n); 
		ans = 0;
		while(n != 1) {
			ans += sum(n);
			n >>= 1;
		}
		printf("%llu\n", ans);
	}
	return 0;
}
```
