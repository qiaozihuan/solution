## 思路

题目要求很少，所以很容易从两个方面思考。

一个方面是思考如何构造 $M$，让它与 $N$ 之积逐位符合条件。但是由于每增加一位对乘积的影响很大，所以这条路不太行。

另一个方面就是构造 $N \times M$，也就是那个 01 串。

设 $X=NM$，由于 $N$ 固定，最小化 $M$ 等价于最小化 $X$。

朴素的方式就是直接 BFS 尝试加一位 $0$ 或者 $1$。但是这样不好存储状态也不好做剪枝。

注意到最终答案要满足 $X$ 被 $N$ 整除，也就是我们只关心 $X\bmod N$。如果有多个同余的那么在他们基础上转移的效果是一样的，所以对于每一种余数，只保留对应的最小 $X$。

于是可以将 $0\sim N-1$ 的每个余数看作一个节点，建立转移：

$$
r\longrightarrow
\begin{cases}
10r\bmod N, &d=0,\\
(10r+1)\bmod N, &d=1.
\end{cases}
$$

使用 BFS 优先扩展 $0$ 再扩展 $1$，即可保证 $X$ 小的先被访问。

BFS 时记录每个节点的前驱及对应添加的数字，最后从余数 $0$ 倒推，还原 $X$。

求 $M$ 需要高精度除法。

### 有解性证明

隐隐感觉是不存在无解的情况的，请教了一下 G 老师，确实如此，可以用鸽巢原理证明。

考虑 $N$ 个整数：

$$
1,11,111,\ldots,\underbrace{111\cdots111}_{N\text{ 个 }1}.
$$

若其中存在一个数模 $N$ 为 $0$，则直接有解。

否则，这 $N$ 个数的余数均属于 $1\sim N-1$。根据鸽巢原理，必有两个数模 $N$ 同余。

由于两数模 $N$ 同余，因此它们的差是 $N$ 的倍数，且只包含 $0,1$。

所以对于任意正整数 $N$，一定存在合法解，且不超过 $N$ 位。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int n;
    cin >> n;

    vector<int> pre(n, -1), dig(n);
    queue<int> q;
    int s = 1 % n;
    pre[s] = -2;
    dig[s] = 1;
    q.push(s);

    while (!q.empty() and pre[0] == -1)
    {
        int u = q.front();
        q.pop();

        for (int d = 0; d <= 1; d++)
        {
            int v = (u * 10 + d) % n;
            if (pre[v] != -1)
                continue;

            pre[v] = u;
            dig[v] = d;
            q.push(v);
        }
    }

    string x;
    int u = 0;
    while (u != -2)
    {
        x += char(dig[u] + '0');
        u = pre[u];
    }
    reverse(x.begin(), x.end());

    string ans;
    int r = 0;
    for (char c : x)
    {
        r = r * 10 + c - '0';
        int d = r / n;
        r %= n;
        if (!ans.empty() or d)
            ans += char(d + '0');
    }
    cout << ans;
    return 0;
}
```
