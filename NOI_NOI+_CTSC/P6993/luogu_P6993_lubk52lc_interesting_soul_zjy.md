# 题解：P6993
听说 NOIP 考前写题解可以涨 RP。

这是一道很好的思维题，但是肯定没有紫难度。

## 题意
你有 $n(1 \le n \le 2 \times 10^5)$ 艘游艇。第 $i$ 艘游艇停泊的位置为 $x_i(1 \le x_i \le n)$。将编号相邻的游艇都连上一条绳索。第一艘游艇还通过绳索连接位置 $0$。

但你不希望绳索出现交叉的情况。不交叉指两条绳子没有交集，或者一条绳子完全包含另一条（绳子端点可以重合）。所以你决定调整游艇的位置，使得绳索都不交叉。求：输出最多可以有多少游艇留在原位。

## 思路
首先可以证明，对于符合题意的游艇位置方案，如果把游艇按照位置排序，那么他们的编号一定是一个单峰序列。可以画图举例子。

![](https://cdn.luogu.com.cn/upload/image_hosting/576g4ng4.webp)

于是，我们直接枚举置 $i$ 作为单峰序列的峰值，计算 $i$ 左边（包括 $i$）的最长上升子序列长度 $l_i$，和 $i$ 右边（包括 $i$）的最长下降子序列 $r_i$，那么留在原位的游艇数量就是 $l_i + r_i - 1$，取最大值即可（因为 $l_i$ 和 $r_i$ 中都包括 $i$，所以最终答案要减一）。

我们可以用树状数组维护最长上升（下降）子序列。

## 代码
```cpp
#include <iostream>
using namespace std;

int n;
int a[200002], l[200002], r[200002];

struct bit // 树状数组板子，注意此处是要求最大值而不是求和
{
    int c[200002];
    void init() // 清空
    {
        for (int i = 1; i <= n; ++i)
        {
            c[i] = 0;
        }
    }
    int lowbit(int x)
    {
        return x & (-x);
    }
    int query(int x)
    {
        int ans = 0;
        for (int i = x; i > 0; i -= lowbit(i))
        {
            ans = max(ans, c[i]);
        }
        return ans;
    }
    void update(int x, int y)
    {
        for (int i = x; i <= n; i += lowbit(i))
        {
            c[i] = max(c[i], y);
        }
    }
};
bit b;

int main() 
{
    cin >> n;
    for (int i = 1; i <= n; ++i) 
    {
        cin >> a[i];
    }
    for (int i = 1; i <= n; ++i)
    {
        l[i] = b.query(a[i]) + 1; // l[i] = max{l[j]} + 1 (1 <= j <= a[i])
        b.update(a[i], l[i]); // 把新的 dp 值记录进树状数组
    }
    b.init(); // 两次调用树状数组，要清空
    for (int i = 1; i <= n; ++i)
    {
        r[i] = b.query(n - a[i] + 1) + 1; // 这里是最长下降子序列，就相当于把 a[i] 值反转的最长上升子序列
        b.update(n - a[i] + 1, r[i]);
    }
    int ans = 0;
    for (int i = 1; i <= n; ++i)
    {
        ans = max(ans, l[i] + r[i] - 1); // 计算答案，记得减一
    }
    cout << ans;
        
    return 0; // 完结撒花！
}
```

:::success[你可以]
如果看懂了，就点个赞吧！
:::

:::warning[注意]
不要直接复制题解，会棕名的！
:::
