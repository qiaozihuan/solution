其实这题一开始的想法是牛顿迭代来着，倍增算是意料之外的解法了。关于 DGF 牛顿迭代的正确性证明和实际操作，请见 [DGF 的计算理论：牛顿迭代与特殊求逆运算](https://www.luogu.com.cn/article/fvuj6pau)，你也可以在这篇文章中见到本文的解法，以下是简单的复述。

---

> 给定积性函数 $g(n)$，若 $f(n)$ 满足 $f(n)=\sum_{d|n,d<n}f(d)g(n/d),f(1)=1$，试求出 $f(1),\cdots,f(n)$ 的值。

设 $F(z)=\sum_{n\ge 1}f(n)n^{-z},G(z)=\sum_{n\ge 1}g(n)n^{-z}$，则我们就是要求 $F=1/(2-G)$，这相当于是做 DGF 求逆。回忆求逆的牛顿迭代式：

$$F\leftarrow 2F_0-(2-G)F_0^2$$

当 $F_0$ 的前 $\sqrt n$ 项都是正确的时，我们就能通过上面这条式子直接求出前 $n$ 项。在上面这条式子中，计算 $F_0^2$ 的时间复杂度是 $\Theta(n)$，乘上 $2-G$ 的时间复杂度是 $\Theta(n\log\log n)$。至于 $F_0$，我们可以直接做 DGF 求逆，以 $\Theta(\sqrt n\log n)$ 的时间花销将其求出。

综上，我们可以在 $\Theta(n\log \log n)$ 时间内求解 $1/(2-G)$。代码如下：


```cpp
#include <cmath>
#include <cstdio>
#include <iostream>
#define int unsigned int
using namespace std;

const int Mx = 5e7 + 5;

bool Vis[Mx];
int Prime[Mx / 10], tot;
int Phi[Mx]; 

void Sieve(int Nx){
	Phi[1] = 1;
	for(int i = 2; i < Nx; ++i){
		if(!Vis[i]) Prime[++tot] = i, Phi[i] = i - 1;
		for(int j = 1; j <= tot && Prime[j] * i < Nx; ++j){
			Vis[i * Prime[j]] = 1;
			if(i % Prime[j] == 0){
				Phi[i * Prime[j]] = Phi[i] * Prime[j];
				break;
			}
			Phi[i * Prime[j]] = Phi[i] * Phi[Prime[j]];
		}
	}
}

int Temp[Mx];
void Inv(const int *F, int *G, int n){
	Temp[1] = 1;
	for(int i = 2; i <= n; ++i) Temp[i] = -F[i];
	for(int i = 2; i <= n; ++i){
    	for(int j = (i << 1); j <= n; j += i) Temp[j] -= Temp[i] * F[j / i];
    }
	for(int i = 1; i <= n; ++i) G[i] = Temp[i];
}

int F[Mx], G[Mx], H[Mx], R[Mx];

signed main(){
	
	
	int n; scanf("%u", &n);
	
	Sieve(n + 1);
	int m = ceil(sqrt(n + 1)) - 1;
	for(int i = 2; i <= m; ++i) F[i] = -Phi[i]; F[1] = 1;
	Inv(F, G, m);
	
	for(int i = 1; i <= m; ++i) for(int j = 1; j <= m; ++j) R[i * j] += G[i] * G[j];
	for(int i = 1; i <= m * m; ++i) H[i] = R[i];
	for(int i = 1; i <= tot; ++i) for(int j = n / Prime[i]; j; --j){
		for(long long k = Prime[i]; j * k <= n; k *= Prime[i]) H[j * k] += H[j] * Phi[k];
	}
	for(int i = 1; i <= n; ++i) H[i] -= 2 * R[i];
	for(int i = 1; i <= m; ++i) H[i] = -H[i];
	
	int ans = 0;
	for(int i = 1; i <= n; ++i) ans ^= H[i];
	printf("%u", ans);
	
	return 0;
}
```
