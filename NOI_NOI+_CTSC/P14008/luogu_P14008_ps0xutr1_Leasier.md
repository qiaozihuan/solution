考虑枚举一个**极长颜色段** $[l, r]$ 并统计其贡献，则要求是：

- $a_l = a_{l + 1} = \cdots = a_r$。
- $a_l \neq a_{l - 1}, a_r \neq a_{r + 1}$。

前者看上去相对便于处理，但后者看上去非常让人难受 /ll

考虑去掉这一限制。设有系数 $f(n)$，满足：

- $\forall \operatorname{len} \in \mathbb{N}^*$，有 $\displaystyle\sum_{i = 1}^{\operatorname{len}} f(i) (\operatorname{len} - \ i + 1) = \operatorname{len}^2$。

这样的话，只需让一个**颜色段** $[l, r]$ 的贡献为 $f(r - l + 1)$，求和后即为**极长连续段**的贡献。

解方程可得 $f(1) = 1$，$\forall n \geq 2, n \in \mathbb{N}^*$，$f(n) = 2$。

设 $\operatorname{rmin}_{l, r}, \operatorname{lmax}_{l, r}$ 分别表示 $r_i, l_i$ 的区间最小、最大值，设 $\operatorname{prod}_{l, r} = \displaystyle\prod_{i = l}^r (r_i - l_i + 1)$，则答案为：

- $2 \displaystyle\sum_{1 \leq l < r \leq n} [\operatorname{rmin}_{l, r} \geq \operatorname{lmax}_{l, r}] \frac{\operatorname{rmin}_{l, r} - \operatorname{lmax}_{l, r} + 1}{\operatorname{prod}_{l, r}} + n$。

分治，将 $[l, r]$ 劈成 $[l, \operatorname{mid}], [\operatorname{mid} + 1, r]$ 两半。

- 设 $\operatorname{rmin}_i$ 在 $l \leq i \leq \operatorname{mid}$ 时表示 $\operatorname{rmin}_{i, \operatorname{mid}}$，在 $\operatorname{mid} < i \leq r$ 时表示 $\operatorname{rmin}_{\operatorname{mid} + 1, i}$。
- 类似地定义 $\operatorname{lmax}_i, \operatorname{prod}_i$。
- 对一个 $l \leq i \leq \operatorname{mid}$ 而言，我们想要求 $\displaystyle\frac{1}{\operatorname{prod}_i} \sum_{\min(\operatorname{rmin}_i, \operatorname{rmin}_j) \geq \max(\operatorname{lmax}_i, \operatorname{lmax}_j)} \frac{\min(\operatorname{rmin}_i, \operatorname{rmin}_j) - \max(\operatorname{lmax}_i, \operatorname{lmax}_j) + 1}{\operatorname{prod}_j}$。
- 合法的 $j$ 的范围随 $i$ 增加而增加，故而可以通过双指针求出。
- 将分子拆分为三坨：常数可以直接前缀和解决；而满足 $\min(\operatorname{rmin}_i, \operatorname{rmin}_j) = \operatorname{rmin}_j$ 的 $j$ 是一个后缀，同样可以通过双指针求出，随后也可以直接前缀和解决；另一坨同理。
- 故而处理长为 $\operatorname{len}$ 的区间的时间复杂度为 $O(\operatorname{len})$。

线性预处理逆元即可。时间复杂度为 $O(n \log n)$。

可能需要一些常数优化。出于某些未知原因，使用 C++98 提交跑得比较快。

代码：
```cpp
#include <stdio.h>

namespace Fread {
	const int BUFFER_SIZE = 1 << 26;
	char buffer[BUFFER_SIZE + 7];
	char *pstart = buffer, *pend = buffer;
	
	char getchar(){
		if (pstart < pend) return *pstart++;
		pstart = buffer;
		pend = buffer + fread(buffer, 1, BUFFER_SIZE, stdin);
		return pstart == pend ? EOF : *pstart++;
	}
	
	int read(){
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
}

typedef long long ll;

const int mod = 998244353;
int ans = 0;
int l[2000001], r[2000001], len[2000001], prod[2000001], inv_prod[2000001], inv_len[2000001], rmin[2000001], lmax[2000001], sum1[2000001], sum2[2000001], sum3[2000001];

int quick_pow(int x, int p){
	int ans = 1;
	while (p){
		if (p & 1) ans = 1ll * ans * x % mod;
		x = 1ll * x * x % mod;
		p >>= 1;
	}
	return ans;
}

void init(int n){
	prod[0] = 1;
	for (int i = 1; i <= n; i++){
		prod[i] = 1ll * prod[i - 1] * len[i] % mod;
	}
	inv_prod[n] = quick_pow(prod[n], mod - 2);
	for (int i = n - 1; i >= 0; i--){
		inv_prod[i] = 1ll * inv_prod[i + 1] * len[i + 1] % mod;
	}
	for (int i = 1; i <= n; i++){
		inv_len[i] = 1ll * inv_prod[i] * prod[i - 1] % mod;
	}
}

int min(int a, int b){
	return a < b ? a : b;
}

int max(int a, int b){
	return a > b ? a : b;
}

int add(int x, int y){
	return x + y >= mod ? x + y - mod : x + y;
}

void solve(int L, int R){
	if (L == R) return;
	int mid = (L + R) >> 1, rpr = inv_len[mid + 1];
	rmin[mid] = r[mid];
	lmax[mid] = l[mid];
	for (int i = mid - 1; i >= L; i--){
		rmin[i] = min(rmin[i + 1], r[i]);
		lmax[i] = max(lmax[i + 1], l[i]);
	}
	sum1[mid] = sum2[mid] = sum3[mid] = 0;
	rmin[mid + 1] = r[mid + 1];
	lmax[mid + 1] = l[mid + 1];
	sum1[mid + 1] = inv_len[mid + 1];
	sum2[mid + 1] = 1ll * r[mid + 1] * inv_len[mid + 1] % mod;
	sum3[mid + 1] = 1ll * l[mid + 1] * inv_len[mid + 1] % mod;
	for (int i = mid + 2; i <= R; i++){
		rmin[i] = min(rmin[i - 1], r[i]);
		lmax[i] = max(lmax[i - 1], l[i]);
		rpr = 1ll * rpr * inv_len[i] % mod;
		sum1[i] = add(sum1[i - 1], rpr);
		sum2[i] = (sum2[i - 1] + 1ll * rmin[i] * rpr) % mod;
		sum3[i] = (sum3[i - 1] + 1ll * lmax[i] * rpr) % mod;
	}
	for (int i = L, j = mid, k = R + 1, l = R + 1, x = 1ll * inv_prod[mid] * prod[L - 1] % mod; i <= mid; x = 1ll * x * len[i++] % mod){
		if (rmin[i] < lmax[i]) continue;
		while (j < R && min(rmin[i], rmin[j + 1]) >= max(lmax[i], lmax[j + 1])) j++;
		if (j == mid) continue;
		ll sum = sum1[j];
		while (k > mid + 1 && rmin[k - 1] < rmin[i]) k--;
		while (l > mid + 1 && lmax[l - 1] > lmax[i]) l--;
		if (k <= j){
			if (k > mid + 1) sum += 1ll * rmin[i] * sum1[k - 1];
			sum += sum2[j] - sum2[k - 1];
		} else {
			sum += 1ll * rmin[i] * sum1[j];
		}
		if (l <= j){
			if (l > mid + 1) sum -= 1ll * lmax[i] * sum1[l - 1];
			sum -= sum3[j] - sum3[l - 1];
		} else {
			sum -= 1ll * lmax[i] * sum1[j];
		}
		ans = (ans + sum % mod * x) % mod;
	}
	solve(L, mid);
	solve(mid + 1, R);
}

int main(){
	int n = Fread::read();
	for (int i = 1; i <= n; i++){
		l[i] = Fread::read();
		r[i] = Fread::read();
		len[i] = r[i] - l[i] + 1;
	}
	init(n);
	solve(1, n);
	if (ans < 0) ans += mod;
	printf("%lld", (ans * 2ll + n) % mod);
	return 0;
}
```
