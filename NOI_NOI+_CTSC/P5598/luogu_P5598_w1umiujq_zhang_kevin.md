非常好的计数题！

## 前置知识

P.S. 下文的 $\binom{n}{m}$ 指组合数，即 $C_n^m$。

### Lucas 定理

这个定理对我们并不陌生，但大家一般会记住这个形式：

$$
\binom{n}{m} \equiv \binom{\lfloor\frac{n}{p}\rfloor}{\lfloor\frac{m}{p}\rfloor} \cdot \binom{n \bmod p}{m \bmod p} \pmod p
$$

其中 $p$ 被要求是质数。

但实际上，还有另外一种理解方式：**进制拆分**。

具体地，对于 $n$ 和 $m$ 两个整数，我们将其在 $p$ 进制下拆分，变成 $n = n_0 + n_1 p + n_2 p^2 + \cdots + n_k p^k$ 和 $m = m_0 + m_1 p + m_2 p^2 + \cdots + m_k p^k$（需高位补 $0$，使二者项数一致）。这样，上面 Lucas 定理的式子的意义就是最后一位做组合数运算，剩下的数**右移一位**再进行组合数运算。

因此，我们可以得到如下式子：

$$
\binom{n}{m} \equiv \prod\limits_{i = 0}^k \binom{n_i}{m_i} \pmod p
$$

上式与常见的 Lucas 定理等价。

> 推论：若 $\binom{n + m}{m} \equiv 0 \pmod p$，则 $p$ 进制下 $n + m$ 发生进位。

推论显然正确。因为根据 $Lucas$ 定理，如果 $\binom{n + m}{m} \equiv 0 \pmod p$，则存在一个 $i$ 满足 $\binom{(n + m)_i}{m_i} \equiv 0 \pmod p$。这要求 $m_i > (n + m)_i$，相当于在这一位发生了进位，故推论得证。

### 可重集的排列数

根据我们在数学课上学到的知识，集合满足**互异性**，即元素互不相同。

但是，这里提到的是**可重（chong）集**，也就是每个元素具有**出现次数**这一属性。

本题实际上要我们求得就是可重集排列数的和。

考虑题目中的 $f(l, r)$ 怎么算。不妨设在区间 $[l, r]$ 中，出现了 $m$ 种小球，出现次数分别为 $a_1 \sim a_m$，且满足 $\sum\limits_{i = 1}^m a_i = n$。此时，如果直接排列，方案数为 $n!$，这是显然的。其次，对于第 $1$ 中颜色（有 $a_1$ 个），他会对答案额外贡献 $a_1!$ 倍（真实答案只计算 $1$ 次，但在 $n!$ 中被计算了多次）。

因此，我们可以得到结论：

$$
\binom{n}{a_1, a_2, \cdots a_m} = \frac{n!}{\prod\limits_{i = 1}^m a_i!}
$$

进一步地，根据组合意义，我们可以在 $n$ 个位置中选择 $a_m$ 个给 $m$ 色求，剩余位置有 $\binom{n}{a_1, a_2, \cdots a_{m - 1}}$ 种方式放置其他颜色。

故有推论：

$$
\binom{n}{a_1, a_2, \cdots a_m} = \binom{n - a_m}{a_1, a_2, \cdots a_{m - 1}} \cdot \binom{n}{a_m}
$$

这个推论**很重要**。

## Subtask 1

从 Subtask 1 入手，这一部分保证了数据随机生成。

首先，根据推论：

$$
\binom{n}{a_1, a_2, \cdots a_m} = \binom{n - a_m}{a_1, a_2, \cdots a_{m - 1}} \cdot \binom{n}{a_m}
$$

可以得到递推公式：$f(l, r) = f(l, r - 1) \times \binom{\sum\limits_{i = l}^r a_i}{a_r} \bmod p$。

显然 $\sum\limits_{i = l}^r a_i$ 可以使用前缀和优化。

而且，显然有 $f(l, l) = 1$。因此，我们得到了一个 $\mathcal{O}(n^2\log_p w)$ 的做法。

但注意到一个优化：如果某一时刻满足 $f(l, r) = 0 \pmod p$，则 $f(l, r + x)(x > 0)$ 都不必再计算，因为一定也是 $0$。

故可以枚举 $l$，然后再暴力计算 $r$，但遇到 $0$ 就停止计算。这样的时间复杂度是 $\mathcal{O}(nl \log_p w)$。其中 $\log_p w$ 是使用 Lucas 定理计算组合数的复杂度，$l$ 表示平均枚举多少次右端点就会遇到 $0$。

这里给出结论：在**随机数据**下，可重集排列数非 $0$ 的区间只有 $\mathcal{O}(n)$ 个，即 $l$ 几乎可以按 $1$ 计算。

因此，我们的做法的期望时间复杂度是 $\mathcal{O}(n \log_p w)$，可以获得 $31$ 分。

参考代码（不知道为何 Subtask 2 只 TLE 了一个点）：

```cpp
//Subtask 1 (31 pts)
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int x = 0, f = 1;
	char ch = getchar();
	while(!isdigit(ch)){
		if(ch == '-') f = -1;
		ch = getchar();
	}
	while(isdigit(ch)){
		x = (x << 1) + (x << 3) + (ch ^ 48);
		ch = getchar();
	}
	return x * f;
}
inline void write(int x){
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) write(x / 10);
	putchar(x % 10 + '0');
	return;
}
int n, p, a[500005], s[500005], c[10][10];
inline int C(int n, int m){
	if(m > n) return 0;
	if(n < p && m < p) return c[n][m];
	return C(n / p, m / p) * C(n % p, m % p) % p;
}
signed main(){
	n = read(), p = read();
	for(int i = 1; i <= n; i++) a[i] = read(), s[i] = s[i - 1] + a[i];
	for(int i = 0; i <= p; i++){
		c[i][0] = 1;
        for(int j = 1; j <= i; j++){
            c[i][j] = (c[i - 1][j - 1] + c[i - 1][j]) % p;
        }
    }
	int ans = 0;
	for(int l = 1; l <= n; l++){
		int lst = 1;
		for(int r = l; r <= n; r++){
			if(!lst) break;
			ans += (lst = C(s[r] - s[l - 1], a[r]) * lst % p);
		}
	}
	write(ans);
	return 0;
}
```

## Subtask 2

这一部分的 $n$ 只有 $5 \times 10^4$，且时限 $5$ 秒。

此时我们就需要用到 Lucas 定理和推论了。

观察式子：

$$
\binom{n}{m} \equiv \prod\limits_{i = 0}^k \binom{n_i}{m_i} \pmod p
$$

以及推论：若 $\binom{n + m}{m} \equiv 0 \pmod p$，则 $p$ 进制下 $n + m$ 发生进位。

容易发现当前缀和的某一位发生了一次进位时，组合数变为 $0$！

如果数据中不存在大量的 $0$，则完全可以按照 Subtask 1 的方法去做，时间复杂度是正确的。

但是，万一数据中出现大量 $0$，组合数非 $0$ 的区间个数会大幅增长，导致超时。

所以，我们需要考虑单独计算 $0$ 的贡献，而这是容易的。

具体地，我们可以计算一个数组 $nxt_i$，表示 $i$ 之后的第一个非 $0$ 位置。每次如果遇到 $0$，批量统计 $[i, nxt_i)$ 即可。

时间复杂度 $\mathcal{O}(np\log_p^2 w)$，可以通过前两个 Subtask。

参考代码（获得 $31 + 32 = 63pts$）：

```cpp
//Subtask 1, 2 (63 pts)
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int x = 0, f = 1;
	char ch = getchar();
	while(!isdigit(ch)){
		if(ch == '-') f = -1;
		ch = getchar();
	}
	while(isdigit(ch)){
		x = (x << 1) + (x << 3) + (ch ^ 48);
		ch = getchar();
	}
	return x * f;
}
inline void write(int x){
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) write(x / 10);
	putchar(x % 10 + '0');
	return;
}
int n, p, a[500005], s[500005], c[10][10], nxt[500005];
inline int C(int n, int m){
	if(m > n) return 0;
	if(n < p && m < p) return c[n][m];
	return C(n / p, m / p) * C(n % p, m % p) % p;
}
signed main(){
	n = read(), p = read();
	for(int i = 1; i <= n; i++) a[i] = read(), s[i] = s[i - 1] + a[i];
	for(int i = 0; i <= p; i++){
		c[i][0] = 1;
        for(int j = 1; j <= i; j++){
            c[i][j] = (c[i - 1][j - 1] + c[i - 1][j]) % p;
        }
    }
    nxt[n] = n + 1; for(int i = n - 1; i >= 1; i--) nxt[i] = !a[i + 1] ? nxt[i + 1] : i + 1;
	int ans = 0;
	for(int l = 1; l <= n; l++){
		int lst = 1, r = l;
		while(r <= n){
			if(!lst) break;
			if(!a[r]){
				ans += (nxt[r] - r) * lst;
				r = nxt[r];
			}else{
				ans += (lst = C(s[r] - s[l - 1], a[r]) * lst % p);
				r++;			
			}
		}
	}
	write(ans);
	return 0;
}
```

## Subtask 3

其实正解和 Subtask 2 挺像的。

根据刚才说的，Lucas 本质是在进行 $p$ 进制拆分然后分别计算组合数。

如果每次都调用一遍 Lucas 去计算组合数，时间复杂度会增加一个 $\log_p w$，无法通过。

不过，注意到每次我们只需要统计前缀和的变化，因此可以借助 `vector` 在 $p$ 进制下操作，每次只需要暴力做加法，然后模拟 Lucas 计算组合数。

特别的，这里的 $p$ 进制加法写起来非常简单，因为只要发生进位就结束了，所以特判即可。

总时间复杂度 $\mathcal{O}(np\log_p w)$，其中 $w = 10^{18}$，可以通过这道题。

参考代码（AC 代码）：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int x = 0, f = 1;
	char ch = getchar();
	while(!isdigit(ch)){
		if(ch == '-') f = -1;
		ch = getchar();
	}
	while(isdigit(ch)){
		x = (x << 1) + (x << 3) + (ch ^ 48);
		ch = getchar();
	}
	return x * f;
}
inline void write(int x){
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) write(x / 10);
	putchar(x % 10 + '0');
	return;
}
int n, p, a[500005], c[10][10], nxt[500005];
vector<pair<int, int> > v[500005];
// inline int C(int n, int m){
// 	if(m > n) return 0;
// 	if(n < p && m < p) return c[n][m];
// 	return C(n / p, m / p) * C(n % p, m % p) % p;
// }
signed main(){
	n = read(), p = read();
	for(int i = 1; i <= n; i++) a[i] = read();
	for(int i = 0; i <= p; i++){
		c[i][0] = 1;
		for(int j = 1; j <= i; j++){
			c[i][j] = (c[i - 1][j - 1] + c[i - 1][j]) % p;
		}
	}
	nxt[n] = n + 1; for(int i = n - 1; i >= 1; i--) nxt[i] = !a[i + 1] ? nxt[i + 1] : i + 1;
	for(int i = 1; i <= n; i++){
		int pos = 0, x = a[i];
		while(x){
			pos++;
			if(x % p != 0) v[i].push_back({x % p, pos}); // 存非 0 位
			x /= p;
		}
	}
	int ans = 0;
	for(int l = 1; l <= n; l++){
		int lst = 1, r = l + 1;
		vector<int> num(log2(1e18) + 1, 0);
		for(auto x : v[l]) num[x.second] = x.first;
		ans++; // f(l, l) = 1
		while(r <= n){
			if(!lst) break;
			if(!a[r]){
				ans += (nxt[r] - r) * lst;
				r = nxt[r];
			}else{
				for(auto x : v[r]){
					num[x.second] += x.first;
					if(num[x.second] >= p) goto Bye; // 发生进位
					lst = lst * c[num[x.second]][x.first] % p;
				}
				ans += lst, r++;
			}
		}
		Bye:;
	}
	write(ans);
	return 0;
}
```
