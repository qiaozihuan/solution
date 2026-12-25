# 题解

VP 赛时看到这题的数据范围 $n \le 2000$，尝试 dfs 乱搞 + 大力剪枝，得到了 $34\text{pts}$ 的高分。

~~其实这题乱搞是可过的，至少机房是有犇犇这么过了~~

很疑惑为什么这题不改成交互形式，因为这题的正解 $O(n^2)$ 瓶颈在于读入？？？其他部分都是 $O(n)$。

进入正题，其实这是一道很好的 Ad-hoc。

## 思路分析

首先，可以找到 B 第一次和最后一次出现的位置 $L, R$。

分类讨论判断 $s_i$ 是否为 B，令 $\textit{cnt}$ 为 B 在区间 $[L, i)$ 的出现次数。

### 情况 1：B 在 $[L, i)$ 或 $[i, R]$ 为绝对众数

即 $M_{l,i-1}$ 或 $M_{i,R}$ 是否一定指 B 的出现次数。

这里以前者举例讲解。

显然判定条件有 $M_{L,i-1} = \textit{cnt}$，保证 B 在这个区间是众数，同时还有 $M_{L+1,i-1} = \textit{cnt} - 1$，保证是绝对的，接着就好判断了。

### 情况 2：B 在这两个区间都不是绝对众数

那么 O、I 各为一个区间的众数（两个区间的众数不可能同时是 O/I，这样就与 B 是全局绝对众数矛盾了）。

但 O、I 也不一定为区间的绝对众数，考虑去掉端点 $L, R$，这样 B 的个数在两个区间各减少一个，于是就存在绝对众数了。

此时如果 $M_{L+1,i} = M_{L+1,i-1} + 1$，那么 $s_i$ 就不是 B 了，令一个区间同理。

## 代码实现

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2025;
int n, mx[N][N], sum, L, R;

int main()
{
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++)
        for (int j = i; j <= n; j++)
            cin >> mx[i][j];
    sum = mx[1][n];
    for (int i = 1; i <= n; i++)
    {
        if (mx[i][n] == sum)
            L = i;
        else
            break;
    }
    for (int i = n; i >= 1; i--)
    {
        if (mx[1][i] == sum)
            R = i;
        else
            break;
    }
    // mx=max{numB,numO,numI}
    cout << L << " ";
    int cnt = 1;
    //[L,i)中B的数量
    for (int i = L + 1; i <= R - 1; i++)
    {
        // 验证mx[L,i-1]是否一定指numB 等价于是否为绝对众数
        if (mx[L][i - 1] == cnt && mx[L + 1][i - 1] == cnt - 1)
        {
            if (mx[L][i - 1] + 1 == mx[L][i])
            {
                cout << i << " ";
                cnt++;
            }
            continue;
        }
        // 验证mx[i,R]是否一定指numB
        if (mx[i][R] == sum - cnt && mx[i][R - 1] == sum - cnt - 1)
        {
            if (mx[i][R] == mx[i + 1][R] + 1)
            {
                cout << i << " ";
                cnt++;
            }
            continue;
        }
        if (!(mx[L + 1][i] == mx[L + 1][i - 1] + 1 || mx[i][R - 1] == mx[i + 1][R - 1] + 1))
        {
            cout << i << " ";
            cnt++;
            continue;
        }
    }
    if (L < R)
        cout << R;
    return 0;
}
```
