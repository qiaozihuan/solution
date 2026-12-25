写一个详细点的题解。

设给定的集合幂级数 $F(x)=\sum_S a_sx^S$，$A_n=\{a_0,a_1\dots a_{2^n-1}\}$，$B_n=\{a_{2^n},a_{2^n+1}\dots a_{2^{n+1}-1}\}$，$\operatorname{exp}(A_n)=f_n$。所求即 $f_n$。

首先有 $f_0=1$。考虑由 $f_n$ 推出 $f_{n+1}$。其中 $\forall S\subseteq \{0,1,\dots,n-1\},[x^S]f_{n+1}=[x^S]f_n$，因此只需要求出 $n\in S$ 的 $[x^S]f_{n+1}$ 即可。

下面式子中 $S \sqcup T$ 为 $S,T$ 的无交并。集合比较大小是比较对应的二进制数的大小。

$$
\begin{aligned}

&[x^S]f_{n+1}=\sum_{k\ge 0}\frac{A_{n+1}^k}{k!}\\
&=\sum_{k\ge 0}\sum_{T_1\sqcup T_2\sqcup\dots\sqcup T_k=S\land T_1<T_2<\dots<T_k}\prod_{i=1}^k a_{T_i}\\
&=\sum_{n\in T_k} a_{T_k}\sum_{k\ge 0}\sum_{T_1\sqcup T_2\sqcup\dots\sqcup T_{k-1}=S\setminus \{T_k\}\land T_1<T_2<\dots<T_{k-1}}\prod_{i=1}^{k-1} a_{T_i}\\
&= \sum_{n\in T_k}a_{T_k}[x^{S\setminus \{T_k\}}]f_n\\
&= [x^{S \setminus\{n\}}]B_n * f_n

\end{aligned}

$$

子集卷积即可。时间复杂度 $\sum_{i=0}^{n-1}2^i i^2\le n^2\sum_{i=0}^{n-1}2^i=O(n^2 2^n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int unsigned
#define pc(x) __builtin_popcountll(x)
const int N = 21, mod = 998244353;
int a[1 << N], n, e[1 << N];
int A[N][1 << N], B[N][1 << N], C[N][1 << N];
void fwt(int *a, int coef, int len) {
    for(int j = 0; j < len; j++) 
        for(int i = 0; i < 1 << len; i++) if(i >> j & 1)
            a[i] = (a[i] + 1ull * coef * a[i ^ (1 << j)]) % mod;
}
void conv(int *a, int *b, int len, int *c) {
    for(int i = 0; i < len; i++) 
        for(int j = 0; j < 1 << len; j++) 
            A[i][j] = B[i][j] = C[i][j] = 0;
    for(int i = 0; i < 1 << len; i++) A[pc(i)][i] = a[i], B[pc(i)][i] = b[i];
    for(int i = 0; i <= len; i++) fwt(A[i], 1, len), fwt(B[i], 1, len);
    for(int i = 0; i <= len; i++) {
        for(int j = 0; j < 1 << len; j++)
            for(int k = 0; k <= i; k++)
                C[i][j] = (C[i][j] + 1ull * A[k][j] * B[i - k][j]) % mod;   
        fwt(C[i], mod - 1, len);
    }         
    for(int i = 0; i < 1 << len; i++) c[i] = C[pc(i)][i];
}
void exp(int *a, int *b) {
    b[0] = 1;
    for(int i = 0; i < n; i++) 
        conv(a + (1 << i), b, i, b + (1 << i));
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    cin >> n;
    for(int i = 0; i < 1 << n; i++) cin >> a[i];
    exp(a, e);
    for(int i = 0; i < 1 << n; i++) cout << e[i] << " ";

}

#undef int

}


int main()
{
    z::main();
    return 0;
}
```
