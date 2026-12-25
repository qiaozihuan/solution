## [P9837](https://www.luogu.com.cn/problem/P9837)

比赛时仅差一步想出正解……zig-zag pattern 都画出来了……

## 思路

我们可以把这道题抽象成一个图论模型。

注意到，原题中有 $\frac{n(n-1)}{2}$ 对无序二元组，互补相同，而 $n$ 个数能组成的无序二元组最多也就这么多。所以，我们把无序二元组看成一条无向边，将每一行看成一条链，那么这几条链会组成一个完全图。

我们要考虑如何构造 $n$ 条符合要求的链。

这题可以使用 zig-zag pattern。zig-zag pattern 可以理解为“一左一右”。利用 zig-zag pattern，我们可以轻松地解决本题。具体来讲，对于每一个节点 $i$，我们可以构造一个链：

$$i - (i+1)-(i-1)-(i+2)-(i-2)-\cdots-(i+k)-(i-k)-\cdots$$

这样做可能会越界。怎么处理？就暴力地把越界之后的删掉即可。ducati 大佬讲的是把它调整（给越界的数加上或减去一个 $n$，而且还要判 $n$ 的奇偶性），然后再断掉，事实上这样断会更加简洁。

这样，假设这条链是从 $i$ 开始的，那么它的长度 $len$ 满足（懒得写就直接写桶排吧，我也这么写的）：

$$
len_i = \begin{cases}
2i-1 & i \le \frac{n}{2}\\
2(n-i) & \text{otherwise}
\end{cases}
$$

把它们相加刚好得到 $\frac{n(n-1)}{2}$。

那么，为什么不会重复呢？因为，我们也能够简单地知道一条边的链头（$head_{<u, v>}$）是哪一个：

$$
head_{<u, v>}=\lfloor\frac{u+v}{2}\rfloor
$$

代码也就非常的好写。

## 代码

```cpp
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 4005

vector<int> row[MAXN]; // 最好不要开 4000*4000，虽然不会 MLE，
                       // 但是某人在某次考试中某题开稍微大了一点，
                       // 喜提 0 分。
int rn[MAXN];

int main()
{
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        row[i].push_back(i);
        for (int j = 1; j <= n; j++)
        {
            if (i + j > n)
            {
                break;
            }
            row[i].push_back(i + j);
            if (i - j < 1)
            {
                break;
            }
            row[i].push_back(i - j);
        }
        rn[row[i].size()] = i; // 桶
    }
    for (int i = 1; i <= n; i++)
    {
        int j = rn[i];
        for (int v : row[j])
        {
            cout << v << ' ';
        }
        cout << endl;
    }
    return 0;
}

```
