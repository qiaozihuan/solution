### 思路


---

首先我们知道, $ k \bmod 2 $ , $ k \bmod 3 $ , $ k \bmod 4 $ , … , $ k \bmod n $ 的值是在 $ [0,n-1] $ 之间的不重复的 $ n - 1 $ 个数。理论上应该会有 $ 2^{n-1} $ 种可选择的方案数，但很明显，这是不对的，我们多算了一些不合法的部分.

这里举个反例：如果 $ k \bmod 2 = 0 $ , 那么必有
$ k \bmod 4 \neq 1 $ , 但是我们刚才的算法会算出那部分. 

所以如果 $ k \bmod 2 = 0 $ 时 , $ k \bmod 4 = 2 $ , 不能让 $ k \bmod 4 = 0 $ 是因为 $ 0 $ 已经在 $ k \bmod 2 $ 时使用过了.同理 $ k \bmod 6 = 4 $ , ...

而如果 $ k \bmod 2 = 1 $ , 时 , 有 $ k \bmod 4 = 3 $ , $ k \bmod 6 = 5 $ , ...

而 $ k \bmod 3 $ 也是一样的 , 如果 $ k \bmod 3 = 0 $ , 时 , $ k \bmod 6 = 3 $ , $ k \bmod 9 = 6 $ , ...

而 $ k \bmod p = q$ 时 , 必有 $ k \bmod 2p = (q+p) $ , ... 

而如果我们能确认 $ k \bmod p $ , $ k \bmod 2p $ , ...    其中的任意一个的值，那么也可以求出其他部分.

我们只要知道了 $ k \bmod 2 $ 的值 , 就可以求出 $ k \bmod 6 $ 的值，也可推出 $ k \bmod 3 $ 的值 , 当然也可以推出 $ k \bmod 5 $ , $ k \bmod 7 $ , ...   都可以求出来.

那哪些数不能在已知 $ k \bmod 2 $ 求出来的呢 , 当且仅当 $ p $ 为质数且 $ p \leq n $ , $ 2 \times p \gt n $ , 时不能得出.

当 $ k \bmod 2 = 0 $ 时 , 我们考虑所有不能直接求出的 $ p $ , 那么还没有用过且合法的模数一共用 $ 1 $ 个 , 这里注意特判一下 $ n $ 是否为质数 , 如果是的话 $ n $ 的情况还会多一个.

总结一下 , 若 $ n $ 为质数 , 那么有 $ 2 $ 种可能 , 反之只有 $ 1 $ 种.

而 $ k \bmod 2 = 1 $ 时 , 每一种不能求出的 $ p $ , 都有两种可能 , 设 $ cnt $ 为 $ \lfloor \frac {n} {2} \rfloor + 1 $ 到 $ n $ 的质数个数 , 根据乘法原理知答案为 $ 2^{cnt} $.

所以最终答案：

$$ answer=\begin{cases}
2 + 2^{cnt} & \operatorname{is-prime(n)} \\
1 + 2^{cnt} & otherwise. 
\end{cases}$$

$ \operatorname{is-prime(n)} $ 为真时代表 $ n $ 为质数.

而 $ cnt $ 可以用 [Meissel–Lehmer 算法](https://oi-wiki.org/math/number-theory/meissel-lehmer/) 可以在亚线性时间复杂度内求出



---


### 代码部分

```cpp
#include<bits/stdc++.h>

using namespace std;

typedef long long LL;
const int N = 5e6 + 2, mod = 998244353;
bool np[N];
int prime[N], pi[N];

int getprime() {
    int cnt = 0;
    np[0] = np[1] = true;
    pi[0] = pi[1] = 0;
    for(int i = 2; i < N; ++i) {
        if(!np[i]) prime[++cnt] = i;
        pi[i] = cnt;
        for(int j = 1; j <= cnt && i * prime[j] < N; ++j) {
            np[i * prime[j]] = true;
            if(i % prime[j] == 0)   break;
        }
    }
    return cnt;
}
const int M = 7;
const int PM = 2 * 3 * 5 * 7 * 11 * 13 * 17;
int phi[PM + 1][M + 1], sz[M + 1];
void init() {
    getprime();
    sz[0] = 1;
    for(int i = 0; i <= PM; ++i)  phi[i][0] = i;
    for(int i = 1; i <= M; ++i) {
        sz[i] = prime[i] * sz[i - 1];
        for(int j = 1; j <= PM; ++j) {
            phi[j][i] = phi[j][i - 1] - phi[j / prime[i]][i - 1];
        }
    }
}
int sqrt2(LL x) {
    LL r = (LL)sqrt(x - 0.1);
    while(r * r <= x)   ++r;
    return int(r - 1);
}
int sqrt3(LL x) {
    LL r = (LL)cbrt(x - 0.1);
    while(r * r * r <= x)   ++r;
    return int(r - 1);
}
LL getphi(LL x, int s) {
    if(s == 0)  return x;
    if(s <= M)  return phi[x % sz[s]][s] + (x / sz[s]) * phi[sz[s]][s];
    if(x <= prime[s]*prime[s])   return pi[x] - s + 1;
    if(x <= prime[s]*prime[s]*prime[s] && x < N) {
        int s2x = pi[sqrt2(x)];
        LL ans = pi[x] - (s2x + s - 2) * (s2x - s + 1) / 2;
        for(int i = s + 1; i <= s2x; ++i) {
            ans += pi[x / prime[i]];
        }
        return ans;
    }
    return getphi(x, s - 1) - getphi(x / prime[s], s - 1);
}
LL getpi(LL x) {
    if(x < N)   return pi[x];
    LL ans = getphi(x, pi[sqrt3(x)]) + pi[sqrt3(x)] - 1;
    for(int i = pi[sqrt3(x)] + 1, ed = pi[sqrt2(x)]; i <= ed; ++i) {
        ans -= getpi(x / prime[i]) - i + 1;
    }
    return ans;
}
LL lehmer_pi(LL x) {
    if(x < N)   return pi[x];
    int a = (int)lehmer_pi(sqrt2(sqrt2(x)));
    int b = (int)lehmer_pi(sqrt2(x));
    int c = (int)lehmer_pi(sqrt3(x));
    LL sum = getphi(x, a) + LL(b + a - 2) * (b - a + 1) / 2;
    for (int i = a + 1; i <= b; i++) {
        LL w = x / prime[i];
        sum -= lehmer_pi(w);
        if (i > c) continue;
        LL lim = lehmer_pi(sqrt2(w));
        for (int j = i; j <= lim; j++) {
            sum -= lehmer_pi(w / prime[j]) - (j - 1);
        }
    }
    return sum;
}
inline LL qpow(LL a, LL b) {
	LL ans = 1;
	while (b) {
		if (b & 1) {
			ans = ans * a % mod;
		}
		a = a * a % mod;
		b >>= 1;
	}
	return ans;
}
int main() {
    init();
    /*
    LL n;
    while(cin >> n) {
        cout << lehmer_pi(n) << endl;
    }*/
    int t;
    cin >> t;
    while(t--) {
    	LL n, ans = 0;
    	cin >> n;
    	if (n == 3) {
    		cout << 4 << "\n";
    		continue;
		}
    	LL tmp = n / 2 + 1;
    	LL cnt = lehmer_pi(n) - lehmer_pi(tmp - 1); //求n/2+1到n的质数个数
    	if(lehmer_pi(n) - lehmer_pi(n - 1) == 1) {
    		ans = 2;
		}else {
			ans = 1;
		}
		cout << ans + qpow(2, cnt) << "\n";
	}
    return 0;
}
```
Meissel–Lehmer 算法实现部分摘自于 [这篇文章](https://blog.csdn.net/weixin_30586085/article/details/98655524)

最后，感谢您~~耐着性子~~看到这里qwq
