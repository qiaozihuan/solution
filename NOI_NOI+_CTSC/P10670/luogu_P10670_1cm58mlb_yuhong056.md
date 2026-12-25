考试考这题，结果不会求 $\sum nk \bmod m$，遗憾离场。

题解区怎么都是莫反、数论分块，我太弱了不会，就写一个只用到基础数论的题解吧。。。

首先推推式子：

先设 $X = \lfloor x\rfloor$，因为外面有下取整，因此不影响

$$\sum_{n=1}^N\sum_{m=1}^M\sum_{k=0}^{m-1}\lfloor\frac{nk + X}{m}\rfloor$$
$$\sum_{n=1}^N\sum_{m=1}^M\sum_{k=0}^{m-1}\frac{nk+X - (nk+X) \bmod m}{m}$$
$$\sum_{m=1}^M\sum_{n=1}^N\sum_{k=0}^{m-1}\frac{nk+X - (nk+X) \bmod m}{m}$$
$$\sum_{m=1}^M\frac{\sum_{n=1}^N\sum_{k=0}^{m-1}nk+X - (nk+X) \bmod m}{m}$$
$$\sum_{m=1}^M\frac{\sum_{n=1}^N\sum_{k=0}^{m-1}nk+X - \sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$
$$\sum_{m=1}^M\frac{\sum_{n=1}^N(\sum_{k=0}^{m-1}nk)+mX - \sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$
$$\sum_{m=1}^M\frac{NmX + \sum_{n=1}^N\sum_{k=0}^{m-1}nk - \sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$
$$\sum_{m=1}^MNX + \frac{\sum_{n=1}^N\sum_{k=0}^{m-1}nk - \sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$
$$\sum_{m=1}^MNX + \frac{\sum_{n=1}^Nn(\sum_{k=0}^{m-1}k) - \sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$
$$\sum_{m=1}^MNX + \frac{\sum_{n=1}^Nn(\frac{m \times (m - 1)}{2}) - \sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$
$$\sum_{m=1}^MNX + \frac{(\frac{N \times (N + 1)}{2})(\frac{m \times (m - 1)}{2}) - \sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$
$$MNX + \sum_{m=1}^M\frac{(\frac{N \times (N + 1)}{2})(\frac{m \times (m - 1)}{2}) - \sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$
$$MNX + \sum_{m=1}^M(\frac{N \times (N + 1) \times (m - 1)}{4}) - \frac{\sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$
$$MNX + (\frac{N \times (N + 1) \times (M - 1) \times M}{8}) - \sum_{m=1}^M \frac{\sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$

前面的 $MNX + (\frac{N \times (N + 1) \times (M - 1) \times M}{8})$ 可以 $O(1)$ 求，我们就不管了。接下来看看如何求：
$$\sum_{m=1}^M \frac{\sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m}$$

考虑如何求这个：$\sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m$。

先考虑简化版：$\sum_{n=1}^N\sum_{k=0}^{m-1}nk \bmod m$。

随便输出一下这个 $nk \bmod m$，发现这个极其有规律（以 $n = 6, m = 8$ 为例）：$0,6,4,2,0,6,4,2$。

容易发现他以一个固定的环重复。

找一下规律，设 $d = \gcd(n, m)$，发现环大小为 $\frac{m}{d}$，在环上重复 $d$ 次，一个环的值是：$\{0, d, 2d, 3d, \dots, m - d\}$。

因此我们就可以得到：
$$\sum_{n=1}^N\sum_{k=0}^{m-1}nk \bmod m = \sum_{n = 1}^N d \times \sum_{p = 0}^{m \div d - 1}pd$$

接下来别忘了还有 $X$，容易发现 $X$ 对于这个环改变不大，唯一的区别是环上的值变成了 $\{0 + (X \bmod d), d + (X \bmod d), 2d + (X \bmod d), 3d + (X \bmod d), \dots, m - d + (X \bmod d)\}$。

带回原式：
$$\sum_{n=1}^N\sum_{k=0}^{m-1}(nk + X) \bmod m = \sum_{n = 1}^N d \times \sum_{p = 0}^{m \div d - 1}pd + (X \bmod d)$$

等差数列求和：
$$\sum_{n=1}^N\sum_{k=0}^{m-1}(nk + X)\bmod m = \sum_{n = 1}^N d \times \frac{(m - d + 2(X \bmod d)) \times \frac{m}{d}}{2}$$

稍微整理：
$$\sum_{n=1}^N\sum_{k=0}^{m-1}(nk + X)\bmod m = \sum_{n = 1}^N d \times (\frac{(m - d) \times \frac{m}{d}}{2} + \frac{2(X \bmod d) \times \frac{m}{d}}{2})$$
$$\sum_{n=1}^N\sum_{k=0}^{m-1}(nk + X)\bmod m = \sum_{n = 1}^N (\frac{(m - d) \times m}{2} + \frac{2(X \bmod d) \times m}{2})$$
$$\sum_{n=1}^N\sum_{k=0}^{m-1}(nk + X)\bmod m = \sum_{n = 1}^N \frac{(m - d) \times m}{2} + \sum_{n = 1}^N (X \bmod d) \times m$$
$$\sum_{n=1}^N\sum_{k=0}^{m-1}(nk + X)\bmod m = (\sum_{n = 1}^N \frac{m - d}{2} + \sum_{n = 1}^N (X \bmod d)) \times m$$

带回原式：
$$\sum_{m=1}^M \frac{\sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m} = \sum_{m=1}^M \frac{(\sum_{n = 1}^N \frac{m - d}{2} + \sum_{n = 1}^N (X \bmod d)) \times m}{m}$$
$$\sum_{m=1}^M \frac{\sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m} = \sum_{m=1}^M (\sum_{n = 1}^N \frac{m - d}{2} + \sum_{n = 1}^N (X \bmod d))$$

现在我们把 $k$ 化掉了，重大进展！

把 $m$ 提出去：
$$\sum_{m=1}^M \frac{\sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m} = \sum_{m=1}^M (\sum_{n = 1}^N \frac{m}{2} - \sum_{n = 1}^N\frac{d}{2} + \sum_{n = 1}^N (X \bmod d))$$
$$\sum_{m=1}^M \frac{\sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m} = \sum_{m=1}^M (\frac{Nm}{2} + \sum_{n = 1}^N (X \bmod d) - \sum_{n = 1}^N\frac{d}{2})$$
$$\sum_{m=1}^M \frac{\sum_{n=1}^N\sum_{k=0}^{m-1}(nk+X) \bmod m}{m} = \frac{N \times (M + 1) \times M}{4} + \sum_{m=1}^M (\sum_{n = 1}^N (X \bmod d) - \sum_{n = 1}^N\frac{d}{2})$$

这里的又可以 $O(1)$ 求，所以重点变成求：
$$\sum_{m=1}^M (\sum_{n = 1}^N (X \bmod d) - \sum_{n = 1}^N\frac{d}{2})$$

显然枚举 $n,m$ 没有前途，于是考虑枚举 $d$。

设 $cnt_d = \sum_m^M\sum_n^N[\gcd(n, m) = d]$，那么原式变为：
$$\sum_{d = 1}^{\min(N, M)}cnt_d \times (X \bmod d - \frac{d}{2})$$

这个直接枚举是好做的，所以重点就是如何求 $cnt_d$。

如果你是巨佬，你肯定会用[莫比乌斯反演](https://oi-wiki.org/math/number-theory/mobius/)秒掉，但是我不会。

考虑继续化简 $cnt_d$：
$$cnt_d = \sum_m^M\sum_n^N[\gcd(n, m) = d]$$
$$cnt_d = \sum_m^{\lfloor\frac{M}{d}\rfloor}\sum_n^{\lfloor\frac{N}{d}\rfloor}[\gcd(n, m) = 1]$$

发现这个 $[\gcd(n,m) = 1]$ 极为不好做，考虑容斥原理：
$$cnt_d = \sum_m^{\lfloor\frac{M}{d}\rfloor}\sum_n^{\lfloor\frac{N}{d}\rfloor}1 - \sum_{b = 2}^{\min(\lfloor\frac{M}{d}\rfloor, \lfloor\frac{N}{d}\rfloor)}\sum_m^{\lfloor\frac{M}{d}\rfloor}\sum_n^{\lfloor\frac{N}{d}\rfloor}[\gcd(n,m) = b]$$
看看这个 $\sum_m^{\lfloor\frac{M}{d}\rfloor}\sum_n^{\lfloor\frac{N}{d}\rfloor}[\gcd(n,m) = b]$ 是什么。

将 $n,m$ 同时除 $b$，可得：
$$\sum_m^{\lfloor\frac{M}{d}\rfloor}\sum_n^{\lfloor\frac{N}{d}\rfloor}[\gcd(n,m) = b] = \sum_m^{\lfloor\frac{M}{bd}\rfloor}\sum_n^{\lfloor\frac{N}{bd}\rfloor}[\gcd(n,m) = 1]$$

额这不就是 $cnt_{bd}$ 吗，代回去：
$$cnt_d = \sum_m^{\lfloor\frac{M}{d}\rfloor}\sum_n^{\lfloor\frac{N}{d}\rfloor}1 - \sum_{b = 2}^{\min(\lfloor\frac{M}{d}\rfloor, \lfloor\frac{N}{d}\rfloor)}cnt_{bd}$$

化简：
$$cnt_d = \lfloor\frac{M}{d}\rfloor\lfloor\frac{N}{d}\rfloor - \sum_{b = 2}^{\min(\lfloor\frac{M}{d}\rfloor, \lfloor\frac{N}{d}\rfloor)}cnt_{bd}$$

对于每个 $d$，$O(\frac{\min(M, N)}{d})$ 暴力求 $\sum_{b = 2}cnt_{bd}$ 即可。

时间复杂度：$O(\sum \frac{\min(M, N)}{d}) = \min(M, N) \ln \min(M, N)$

于是我们只用了基础的数学知识就解决的这道题！

最后的式子：
$$MNX + (\frac{N \times (N + 1) \times (M - 1) \times M}{8}) - \frac{N \times (M + 1) \times M}{4} - \sum_{d = 1}^{\min(N, M)}cnt_d \times (X \bmod d - \frac{d}{2})$$

:::info[代码]
```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;

const int MOD = 998244353, INV2 = 499122177, MAXN = 5e5 + 55;

int N, M, X;
double x;

int cnt[MAXN];

int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> N >> M >> x;
	X = floor(x);
	int ans = 1LL * M * N % MOD * X % MOD + 1LL * N * (N + 1) % MOD * (M - 1) % MOD * M % MOD * INV2 % MOD * INV2 % MOD * INV2 % MOD - 1LL * N * (M + 1) % MOD * M % MOD * INV2 % MOD * INV2 % MOD;
	int L = min(N, M);
	for(int i = L; i; i--) {
		cnt[i] = 1LL * (N / i) * (M / i) % MOD;
		for(int j = i * 2; j <= L; j += i) {
			(cnt[i] -= cnt[j]) %= MOD;
		}
		(cnt[i] += MOD) %= MOD;
		(ans -= 1LL * cnt[i] * (X % i - 1LL * i * INV2 % MOD) % MOD) %= MOD;
	}
	cout << (ans + MOD) % MOD;
	return 0;
}
```
:::
