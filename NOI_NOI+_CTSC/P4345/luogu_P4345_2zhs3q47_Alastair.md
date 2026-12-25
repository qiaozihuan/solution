首先根据卢卡斯定理：$C(n, m) = C(\lfloor \frac{n}{p} \rfloor, \lfloor \frac{m}{p} \rfloor) \times C(n \bmod p, m \bmod p)$。

考虑设计 $S(n, k)$ 函数， $S(n, k) = \sum \limits_{i = 0}^{k} C(n, i)$。

考虑乘法原理处理 $C(n \bmod p, m \bmod p)$ 相同的部分。
（为社么不同意处理 $C(\lfloor \frac{n}{p} \rfloor, \lfloor \frac{m}{p} \rfloor)$ 因为 $\lfloor \frac{m}{p} \rfloor$ 在本题数据下范围较广）考虑枚举当 $m \mod p = i$ 时 $C(\lfloor \frac{n}{p} \rfloor, \lfloor \frac{m}{p} \rfloor)$ 的和，考虑一个性质：当 $a \ne b$ 时，若 $a \equiv b\pmod p$ 则 $\lfloor \frac{a}{p} \rfloor \ne \lfloor \frac{b}{p} \rfloor$，所以只需考虑第一个 $\equiv i \pmod p$ 的数和最后一个 $\mod p = i$ 的数。

此时时间复杂度：$O(T \log_{2333} n \times 2333)$。

考虑不去枚举 $i$，观察 $\bmod \ p$ 的取值规律。

观察到 $[0, r]$ 这段区间 $\bmod \ p$ 的取值情况：$0, 1, 2, \dots, p - 1, \dots, 0, \dots, r \bmod \ p$。

所以只有最后一段 $0, 1, \dots, r \bmod \ p$ 不是循环节。

所以只有 $0, 1, \dots, r \bmod \ p$ 这一段区间内在乘法原理计算时会存在 $C(\lfloor \frac{n}{p} \rfloor, \lfloor \frac{r}{p} \rfloor) \times C(n \bmod p, i \bmod p)$ 的贡献。

由于这里还有一个 $C(\lfloor \frac{n}{p} \rfloor, \lfloor \frac{r}{p} \rfloor)$，考虑再写一个计算组合数的 Lucas。

由于这里涉及到 $C(n \bmod p, i \bmod p)$ 的区间之和，所以在 Lucas 预先处理组合数时顺便计算前缀和。

由于我们不需要枚举每种 $a \bmod p$ 的情况了，所以此时时间复杂度：$O(T \log_{2333} n)$。

代码如下：

```cpp
#include<bits/stdc++.h>

using namespace std;

const int mod = 2333;
const long long INF = 5e15;

long long n, k;
int T, c[mod + 5][mod + 5], s[mod + 5][mod + 5];

void init(){
	for(int i = 0; i < mod; i++){
		c[i][0] = 1;
		for(int j = 1; j <= i; j++){
			c[i][j] = c[i - 1][j - 1] + c[i - 1][j];
			if(c[i][j] >= mod) c[i][j] -= mod;
		}
		for(int j = 0; j < mod; j++){
			s[i][j] = c[i][j];
			if(j) s[i][j] += s[i][j - 1];
			if(s[i][j] >= mod) s[i][j] -= mod;
		}
	}
}

long long C1(long long n, long long m){
	if(n < m) return 0;
	return c[n][m];
}

long long C2(long long n, long long m){
	if(n < m) return 0;
	if(n < mod && m < mod) return C1(n, m);
	return C1(n % mod, m % mod) * C2(n / mod, m / mod) % mod;
}

long long solve(long long n, long long r){
	if(n < mod && r < mod) return s[n][r];
	long long now = solve(n / mod, r / mod);
	return (s[n % mod][r % mod] * now % mod + (s[n % mod][mod - 1] - s[n % mod][r % mod] + mod) * (now - C2(n / mod, r / mod) + mod) % mod) % mod;
}

void Solve(){
	cin >> n >> k;
	cout << solve(n, k) << '\n';
}

int main(){
	init();
	ios::sync_with_stdio(0), cin.tie(0);
	for(cin >> T; T--; Solve()){
	}
	return 0;
}
```
