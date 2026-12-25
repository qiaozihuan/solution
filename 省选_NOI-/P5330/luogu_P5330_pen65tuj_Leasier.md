如何拥有脑子？如何拥有脑子？如何拥有脑子？如何拥有脑子？如何拥有脑子？如何拥有脑子？如何拥有脑子？如何拥有脑子？如何拥有脑子？如何拥有脑子？

------------

首先说一下我模拟赛时的无脑抽象做法：

- 不妨钦定 $p \leq q$。
- 不难发现关于 $i$ 有循环节 $L = \operatorname{lcm}(p, q)$，则答案可以被拆分成 $f(t) = \lfloor \frac{t}{L} \rfloor f(L) + f(t \bmod L)$。现在我们只需要考虑 $\forall n \in [1, L]$，$f(n)$ 如何计算。
- 考虑 exCRT 合并方程的过程，设 $x$ 满足 $x \equiv a \pmod p, x \equiv b \pmod q$。
- 令 $x = k_1 p + a = k_2 q + b$，则可以解出 $k_1 = \operatorname{inv}(\frac{p}{d}, \frac{q}{d}) \times \frac{a - b}{d} \bmod \frac{q}{d}$。这里 $a, b$ 需要满足 $a \equiv b \pmod d$，其中 $d = \gcd(p, q)$。
- 考虑枚举 $k_1$，则答案可以被拆分为 $k_1(p + 1) \leq n$ 的若干取任意 $a$ 皆可的整段和至多一个散段。散段可以直接暴力枚举 $a$，于是我们只关心整段如何计算。
- 由 $k_1$ 可以解出 $\frac{a - b}{d} \equiv k_1 \times \frac{p}{d} \pmod{\frac{q}{d}}$。考虑 $\forall r \in [0, d)$，对所有 $a \equiv b \equiv r \pmod d$ 分开统计。
- 不难发现此时 $\frac{a - b}{d} = \lfloor \frac{a}{d} \rfloor - \lfloor \frac{b}{d} \rfloor$，于是我们以此为下标用 NTT 做差卷积即可。
- 时间复杂度为 $O(q \log q)$。

但事实上本题存在一个更加高妙的做法。

下文钦定 $p \geq q$，令 $t \leftarrow t - 1$。

其实我们并没有必要真的去模拟 exCRT。考虑模拟暴力：从一个 $x = b \in B$ 出发，每次令 $x \leftarrow x + q$，看一下是否 $\exists a \in A, x \equiv a \pmod p$ 即可。

注意到对于每个 $b$ 而言，$x \bmod p$ 有长为 $L = \frac{p}{\gcd(p, q)}$ 的循环节。

考虑枚举 $b \in B$，则当 $t \geq b$，我们会从 $b$ 开始先经过若干整循环，再走至多一个不完整的段。

预处理所有循环节的前缀信息即可。时间复杂度为 $O(p)$。

- 事实上这里的“循环节”也可以通过图论模型表出：有一张点编号在 $[0, p)$ 中的图，每个点 $x$ 向 $(x + q) \bmod p$ 连边，则该图由若干互不相交的环构成。上文所述“循环节”即为这张图上的一个环。

代码：
```cpp
#include <iostream>
#include <cstdio>

using namespace std;

typedef long long ll;

int a[1000007], b[1000007], belong[1000007], dis[1000007], sum[1000007];
bool vis1[1000007], vis2[1000007];

inline int read_int(){
	int ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = ans * 10 + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}

int gcd(int a, int b){
	return b == 0 ? a : gcd(b, a % b);
}

inline ll read_ll(){
	ll ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = ans * 10 + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}

inline ll calc(int x, ll y, int p, int q, int len){
	if (y == 0) return 0;
	if (y + dis[x] - 1 <= len) return sum[(x + q * (y - 1) % p) % p] - (sum[x] - (vis1[x] ? 1 : 0));
	return sum[belong[x]] - ((sum[x] - (vis1[x] ? 1 : 0)) - sum[(x + q * (y - 1) % p) % p]);
}

int main(){
	int p = read_int(), q = read_int(), n = read_int(), m = read_int(), len;
	ll t = read_ll(), ans = 0;
	for (int i = 1; i <= n; i++){
		a[i] = read_int();
	}
	for (int i = 1; i <= m; i++){
		b[i] = read_int();
	}
	if (p < q){
		swap(p, q);
		swap(n, m);
		swap(a, b);
	}
	len = p / gcd(p, q);
	for (int i = 1; i <= n; i++){
		vis1[a[i]] = true;
	}
	for (int i = 0; i < p; i++){
		if (!vis2[i]){
			int pre = p;
			for (int j = i; ; j = (j + q) % p){
				if (vis2[j]){
					for (int k = i; ; k = (k + q) % p){
						belong[k] = pre;
						if (k == pre) break;
					}
					break;
				}
				vis2[j] = true;
				dis[j] = dis[pre] + 1;
				if (vis1[j]){
					sum[j] = sum[pre] + 1;
				} else {
					sum[j] = sum[pre];
				}
				pre = j;
			}
		}
	}
	t--;
	for (int i = 1; i <= m; i++){
		if (t >= b[i]){
			ll cnt = (t - b[i]) / q + 1;
			ans += sum[belong[b[i]]] * (cnt / len) + calc(b[i], cnt % len, p, q, len);
		}
	}
	cout << ans;
	return 0;
}
```
