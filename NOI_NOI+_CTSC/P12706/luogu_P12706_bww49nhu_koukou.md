考虑将 $n \times n$ 的矩阵分成若干块来构造。

设 $K$ 为 $\le \sqrt{n}$ 的最大质数。我们将构造一个 $K^2 \times K^2$ 的矩阵（如果 $n > K^2$，则补零）。

于是我们可以将矩阵划分为 $K \times K$ 个 $K \times K$ 的小块。我们需要保证：

1. 每行在每个列块中恰好有一个 $1$。
2. 任意两行至多有一个公共的 $1$。

将行号 $i$ 表示为 $(r, c)$，其中 $0 \le r, c < K$：

- $r = \lfloor i / K \rfloor$（行的大块号）
- $c = i \bmod K$（块内的行号）

同样，列号 $j$ 可表示为 $(x, y)$，其中 $0 \le x, y < K$：

- $x = \lfloor j / K \rfloor$（列的大块号）
- $y = j \bmod K$（块内的列号）

考虑这样构造：第 $i$ 行在第 $x$ 个列块中，1 的位置为：$y = (c + r \cdot x) \bmod K$，对应的列号为 $j = x \cdot K + y$。

思考如何证明这样做是对的。

显然没一行恰好有 $K$ 个 $1$，所以只需要考虑第 $2$ 个限制。

设两行分别为 $(r_1, c_1)$ 和 $(r_2, c_2)$，且 $r_1 \neq r_2$ 或 $c_1 \neq c_2$。

假设它们在两个不同的列块 $x_1$ 和 $x_2$（$x_1 \neq x_2$）有公共列，则：$\begin{cases}c_1 + r_1 x_1 \equiv c_2 + r_2 x_1 \pmod{K} \\c_1 + r_1 x_2 \equiv c_2 + r_2 x_2 \pmod{K}\end{cases}$

两式相减得：$r_1(x_1 - x_2) \equiv r_2(x_1 - x_2) \pmod{K}$

即：$(r_1 - r_2)(x_1 - x_2) \equiv 0 \pmod{K}$

由于 $K$ 是质数且 $x_1 \neq x_2$，所以 $r_1 \equiv r_2 \pmod{K}$，即 $r_1 = r_2$。

代入第一式得 $c_1 \equiv c_2 \pmod{K}$，即 $c_1 = c_2$，与两行不同矛盾。

因此任意两行至多有一个公共列。

因为是构造 $K^2$ 行，每行需要计算 $K$ 个位置，总时间复杂度 $O(K^3) = O(n^{1.5})$。总 $1$ 的个数 $= K^3$，当 $n$ 接近 $K^2$ 时达到 $\Theta(n^{1.5})$，满足条件。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n, L;
int main() 
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
    cin >> n >> L;
    int k = 0;
    for(int p = sqrt(n); p >= 2; p--) 
    {
        bool prime = 1;
        for(int i = 2; i * i <= p; i++)
        {
            if(p % i == 0) 
            { 
                prime = 0; 
                break; 
            }
        }
        if(prime) 
        { 
            k = p;
            break; 
        }
    }
    for(int i = 0; i < k * k; i++) 
    {
        string row(n, '0');
        if(i < k * k) 
        {
            int r = i / k, c = i % k;
            for(int j = 0; j < k; j++) 
            {
                int col = j * k + (c + r * j) % k;
                if(col < n) row[col] = '1';
            }
        }
        cout << row << "\n";
    }
    return 0;
}
```
:::

随便拿下最优解第一，比第二要快两倍还多。
