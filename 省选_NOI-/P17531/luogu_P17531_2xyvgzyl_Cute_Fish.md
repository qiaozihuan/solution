观察性质好题喵！

正难则反，考虑什么样的序列能在集合里出现。对于一个序列 $[a_1,\dots,a_k]$ 观察其中相邻两数 $a_i,a_{i+1}$，若合法，它们在原序列中满足：

+ $a_i,a_{i+1}$ 相邻，即 $a_{i+1}=a_i+1$。

+ $a_i,a_{i+1}$ 不相邻，且 $a_i$ 后面运算符为 `|`或者 $a_{i+1}$ 前面运算符为 `|`。

此外，对于 $a_1$ 和 $a_k$ 来说，前后必须要有一个 `|` 分隔开加号。考虑设计 $f_i$ 表示考虑前缀 $i$ 能组成的序列个数。为了减少讨论，可以在原串前面加上 $0+$，后面加上 $+(n+1)$ 强制钦定开头为 $0$，结尾为 $n+1$ 那么就不用管对 $a_1,a_k$ 的限制了。转移对当前位置运算符分讨一下，是容易的。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
const int N = 1e6 + 7;
const int mod = 998244353;
int n, f[N], sum[N];
string s;
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> s;
    s = '+' + s + '+';
    sum[0] = f[0] = 1;
    int lst = 0, num = 0;
    for (int i = 1; i <= n + 1; i++)
    {
        if (s[i - 1] == '+')
        {
            (f[i] += num + f[i - 1]) %= mod;
            lst = i;
        }
        else
        {
            (num += f[i - 1]) %= mod;
            if (lst >= 1)
                f[i] = sum[lst - 1];
        }
        (sum[i] += sum[i - 1] + f[i]) %= mod;
    }
    cout << f[n + 1];
}
```
:::
