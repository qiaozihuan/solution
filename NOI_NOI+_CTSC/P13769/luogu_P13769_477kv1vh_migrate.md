先考虑 $O(n^2)$ 怎么做。  

很容易想到枚举斜率，我们发现斜率可以分为两个完全一样的部分。

对于每一部分，我们先将 $45$ 度斜线下的部分计算出来，会发现这条斜线下和这条斜线上的部分是一样的，把它们加起来减去斜线数量再加上直线数量即可。  

然后考虑下面的那部分怎么算，直接枚举，对于斜率为 $\frac{i}{j}$ 的情况有 $(n-i)(n-j)$ 种选择。

但是会发现可能有重复计算，我们把线段延长两倍，假设原来的那一段重复算了 $k$ 次，则延长两倍后刚好算了 $k-1$ 次，直接减去就恰好算了 $1$ 次。

我们不难列出式子：$\sum\limits_{i=1}^{n-1} \sum\limits_{j=1}^{i} [\gcd(i, j)=1](n-i)(n-j)-\sum\limits_{i=1}^{\left\lfloor\frac{n-1}{2}\right\rfloor}\sum\limits_{j=1}^i [\gcd(i, j)=1](n-2i)(n-2j)$。  

考虑这个式子如何快速计算，先看减号左边的部分：  
$$
\begin{aligned}
  \sum\limits_{i=1}^{n-1} \sum\limits_{j=1}^{i} [\gcd(i, j)=1](n-i)(n-j) &= \sum\limits_{i=1}^{n-1} \sum\limits_{j=1}^{i} [\gcd(i, j)=1](n^2-ni-nj+ij) \\
                 &= n^2\sum\limits_{i=1}^{n-1}\varphi(i)-n\sum\limits_{i=1}^{n-1} i\varphi(i)-n\sum\limits_{i=1}^{n-1}\sum\limits_{j=1}^i[\gcd(i,j)=1]+\sum\limits_{i=1}^{n-1} i\sum\limits_{j=1}^i [\gcd(i,j)=1]
\end{aligned}
$$

现在考虑 $\sum\limits_{i=1}^k$ 怎么快速求出，容易发现互质数是成对出现的，若 $\gcd(x,y)=1,x\le y$，则有 $\gcd(y-x,y)=1$。根据此性质可以得出 $\sum\limits_{i=1}^k[\gcd(i,j)=1]=\frac{k\varphi(k)}{2}$，注意特判 $1$。

把那四个东西预处理出来即可。减号右边的式子同理，这里就省略了。

注意这个还不是最终的答案，只是一个部分。令这个答案为 $r$，则一部分为 $n+2r-(2n+3)$（因为 $45$ 度斜线的数量是 $2n-3$ 条，自己画个图就能看出来）。最终答案就是一个部分的两倍。
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

using i32 = int32_t;
using i64 = int64_t;
using ui32 = uint32_t;
using ui64 = uint64_t;

namespace strdp {
	int t, n;
	const int N = 1e7, mod = 1e6 + 3;
	int sum1[N + 5], sum2[N + 5], sum3[N + 5], sum4[N + 5];
	vector<int> divs[N + 5];
	bool vis[N + 5];
	void main() {
		for (int i = 2; i <= N; i++) {
			if (!vis[i]) {
				for (int j = i; j <= N; j += i) {
					vis[j] = 1;
					divs[j].push_back(i);
				}
			}
		} 
		sum3[1] = sum4[1] = 1;
		for (int i = 1; i <= N; i++) {
			int res = i;
			for (int j : divs[i]) res = res / j * (j - 1);
			sum1[i] = (sum1[i - 1] + res) % mod;
			sum2[i] = (sum2[i - 1] + res * i) % mod;
			if (i > 1) sum3[i] = (sum3[i - 1] + res * i / 2) % mod;
			if (i > 1) sum4[i] = (sum4[i - 1] + res * i / 2 % mod * i) % mod;
		}
		cin >> t;
		while (t--) {
			cin >> n;
			if (n == 1) {
				cout << 0 << "\n";
				continue;
			}
			int t1 = n * n % mod * sum1[n - 1] % mod;
			int t2 = n * sum2[n - 1] % mod;
			int t3 = n * sum3[n - 1] % mod;
			int t4 = sum4[n - 1];
			int t5 = n * n % mod * sum1[(n - 1) / 2] % mod;
			int t6 = 2 * n * sum2[(n - 1) / 2] % mod;
			int t7 = 2 * n * sum3[(n - 1) / 2] % mod;
			int t8 = 4 * sum4[(n - 1) / 2];
			cout << (((t1 - t2 - t3 + t4 - t5 + t6 + t7 - t8) * 2 - n + 3) * 2 % mod + mod) % mod << "\n";
		}
	}
}

i32 main() {
	
	int t = 1;
	// cin >> t;
	
	while (t--) strdp::main();
	return 0;
}
```
