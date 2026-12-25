首先发现题目允许 $k=30\times n$，考虑只压缩 $n$ 个数。

对于 $T=1$ 我们考虑构造函数 $f(x_i) = y_i$，然后把 $f(1),f(2),\cdots,f(n)$ 的值求出来后把它们的二进制形式作为答案输出即可。对于 $T=2$，用我们的答案复原出之前构造的函数，然后回答询问即可，构造和复原函数均使用朴素的拉格朗日插值法实现时间复杂度为 $O(n^3)$，可以过。

:::info[拉格朗日插值法]{open}

我们常常遇到一些形如给定 $n$ 个函数上的点 $P_i(x_i,y_i)$，求函数 $f(x)$ 的值的问题。解决此类问题的常用方法之一是拉格朗日插值法。

我们考虑记点 $P_i(x_i,y_i)$ 在坐标系上的投影为 $P_i'(x_i,0)$。那么我们不妨构造 $n$ 个函数 $f_1,f_2,\cdots,f_n$ 使得 $f_i$ 经过：

$$
\begin{cases} 
P_j'(x_j,0) & i \ne j \\ P_i(x_i,y_i) 
\end{cases}
$$

那么我们最后要求的 $f(x) = \sum_{i=1}^{n} f_i(x)$。

不妨设 $f_i(x) = t \times \Pi_{i\ne j} (x-x_j)$，代入坐标容易得出 $t = \frac{y_i}{\Pi_{i\ne j}(x_i-x_j)}$，那么 $f(x)=\sum_{i=1}^{n} y_i \times \Pi_{i\ne j} \frac{x-x_j}{x_i-x_j}$。

直接算时间复杂度就是 $O(n^2)$。

本题 $x_i,y_i$ 值域为 $[1,10^9]$，计算时对 $10^9+7$ 取模即可。
:::

:::success[参考代码]{close}
```cpp
#include <bits/stdc++.h>
#define int long long 
using namespace std; 
const int N = 105; 
const int mod = 1e9 + 7; 
int T, n, q, k, x[N], y[N], f[N]; 
string S; 
inline int qpow(int base, int po) {
    int ret = 1; 
    for (; po; po >>= 1, base = base * base % mod) if(po & 1) ret = ret * base % mod; 
    return ret; 
}  
inline int getinv(int x) {return qpow(x, mod - 2); }
signed main() {
    cin >> T; 
    if(T == 1) {
        cin >> n; 
        for (int i = 1; i <= n; i++) {
            cin >> x[i] >> y[i]; 
        } 
        for (int I = 1; I <= n; I++) {
            for (int i = 1; i <= n; i++) {
                int p = y[i], q = 1; 
                for (int j = 1; j <= n; j++) {
                    if(i == j) continue; 
                    p = p * (I - x[j]) % mod; 
                    q = q * (x[i] - x[j]) % mod; 
                } 
                p = ((p * getinv(q) % mod) + mod) % mod; 
                f[I] = (f[I] + p + mod) % mod;                       
            }
        } 
        cout << n * 30 << endl; 
        for (int i = 1; i <= n; i++) {
            for (int j = 29; j >= 0; j--) {
                cout << ((f[i] & (1 << j)) ? 1 : 0); 
            }
        }
    } else {
        cin >> n >> q >> k; 
        int cnt = 1; 
        for (int i = 1; i <= n; i++) {
            x[i] = i, y[i] = 0; 
            for (int j = 0; j < 30; j++) {
                char c; cin >> c; 
                y[i] <<= 1; y[i] += (c == '1');  
            }
        }
        for (int I = 1; I <= q; I++) {
            int key, ans = 0; cin >> key;  
            for (int i = 1; i <= n; i++) {
                int p = y[i], q = 1; 
                for (int j = 1; j <= n; j++) {
                    if(i == j) continue; 
                    p = p * (key - x[j]) % mod; 
                    q = q * (x[i] - x[j]) % mod; 
                } 
                p = ((p * getinv(q) % mod) + mod) % mod; 
                ans = (ans + p + mod) % mod; 
            } 
            cout << ans << endl; 
        }
    }
    return 0;
}
```
:::
