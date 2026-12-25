dp 的时候钦定一个连续段是极大的复杂度就爆了，所以容易想到[集合划分容斥](https://www.luogu.com.cn/article/ov7ptv00)。把一个序列对答案的贡献看成每一个极长连续段的系数的乘积，这个系数在长度 $<len$ 时为 $1$，否则为 $0$。

设长度为 $L$ 的容斥系数是 $[x^L]H$，那就是 $F=x+x^2+\dots+x^{len-1}=H+H^2+H^3+\cdots$，解得 $H=\frac{x-x^{len}}{1-x^{len}}$。

$$
[x^L]H=
\begin{cases}
1,&L\equiv1\pmod{len},\\
-1,&L\equiv0\pmod{len},\\
0,&\text{其他}.
\end{cases}
$$

dp 的时候拼一段 $(j,i]$ 就乘上对应的系数 $[x^{i-j}]H$，$i$ 作为右端点只需要考虑 $i\equiv j\pmod {len}$ 和 $i-1\equiv j\pmod {len}$ 的 $j$，前缀和优化即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace z {
#define int long long
const int N = 2e6 + 5, mod = 1e9 + 7;
int s[N], a[N], f[N];
void main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    int n, k, len; cin >> n >> k >> len;
    auto calc = [&](int l, int r, int k) -> int {
        auto pre = [&](int x) -> int {
            if(x < k) return 0;
            return s[k + (x - k) / len * len];
        };
        return pre(r) - pre(l - 1);
    };
    for(int i = 1; i <= n; i++) cin >> a[i];
    s[0] = f[0] = 1;
    int c1 = 0, c2 = 0;
    for(int i = 1; i <= n; i++) {
        if(a[i] != -1) {
            if(a[i] != a[c1]) {
                c2 = c1;
                c1 = i;
            } else {
                c1 = i;
            }
        }
        f[i] = (calc(c1, i - 1, (i - 1) % len) - calc(c1, i - 1, i % len)) * k + 
               (calc(c2, c1 - 1, (i - 1) % len) - calc(c2, c1 - 1, i % len));
        f[i] = (f[i] % mod + mod) % mod;
        s[i] = f[i];
        if(i >= len) s[i] = (s[i] + s[i - len]) % mod;
    }
    cout << f[n] << '\n';

}

#undef int

}

int main() {
    z::main();
    return 0;
}
```
