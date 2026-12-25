## 前言：

~~好久没写题解了，来水一发~~

可能对 dp 的理解不是太透彻，但还是希望能帮助到各位，求管理通过。

## 题意：

[题目传送门](https://www.luogu.com.cn/problem/P1415)

给定一个数串，要求用任意个逗号（可以为 $0$）将他们分割成一个数列，使得该数列严格递增，且满足：

1. 最后一个数最小。

2. 在满足 1 的条件下，字典序最大。

## 思路：
数据范围只有 $500$，加上一些经验（玄学），大致推测是一个 $O(n^3)$ 的 dp。

### 1.状态设计：

由于要让字典序最大，考虑求每个位置最长向后的延伸，即 **最大结束下标**。

且由于最后一个数要最小，可以先求出每位置最短向前的延伸，即**最小开始下标**，以此作为dp边界。

很明显，这种状态的设计是满足**最优子结构**和**无后效性**的，只是注意枚举顺序即可

### 2.状态转移公式：

为方便，下面称由 $i-j$ 组成的数为 $num(i,j)$。

#### (1)最小开始下标：
设这个东西为 $dp_i$。

那么 $i$ 位置前的序列中，最后一个数为 $num(dp_i,i)$。

那么对于一个位置 $j$，如何判断以 $j+1$ 为 $dp_i$ 的值是否合法呢？（即，前 $j$ 个划出去，$j$ 之后一直到 $i$ 组成一个数）

由于 $j$ 之前的序列中，最后一个数即为 $num(dp_j,j)$
所以，要满足严格递增，$num(j+1,i)$ 就要大于 $num(dp_j,j)$。

可以倒序枚举 $j$，第一个符合条件的位置即为 $dp_i$ 的值。

若没有找到合适的 $j$，即前 $i$ 个数无法在满足条件的情况下划分，换句话说，前 $i$ 个数组成单独一个数，显然 $dp_i=1$

#### (2)最小开始下标：
再设这个东西为 $f_i$（个人写 dp 的习惯）。

和上面一样，那么 $i$ 位置后的序列中，第一个数为 $num(i, f_i)$。

同理，对于位置 $j$, 为满足严格递增，只有在 $num(i,j-1) < num(j,f_j)$ 时，$j$ 作为 $dp_i$ 的值才合法。

同理，正序枚举，找到第一个符合条件的 $j$ 的值，设为 $f_i$，没有仍为 $1$。

对于边界，根据状态的定义，显然有 $f_{dp_n}=n$（满足最后一个数最小）。

但这样还不够。

考虑这样一个样例：$1234050$（第一篇题解的大佬给出的）

根据上面的方法，$dp_7=6$，所以 $f_6=7$，最终分割成：$1,2,3,40,50$

但显然可以将 $f_5=7$，方案为：$12,34,050$，最后一位实际仍是 $50$，但显然更优。

可见，在最后一位可以有前导零的情况下，应尽可能多的将前导零放到最后一位，这样在满足要求的情况下，会更优。

## 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 505;
int n;
string a;
int dp[N], f[N];
// dp[i] : min{sum(dp[i], i)}
// f[i] : max(sum(i, f[i]))

string num(int l, int r)
{
    string x = a.substr(l, r - l + 1);
    while (x.length() > 1 && x[0] == '0') x.erase(0, 1);
    return x;
}

bool cmp(string a1, string a2)
{
    if(a1.length() != a2.length()) return a1.length() < a2.length();
    return a1 < a2;
}

void work1()
{
    dp[1] = 1;
    for(int i = 2; i <= n; i++)
    {
        dp[i] = 1;
        for(int j = i - 1; j >= 1; j--)
        {
            if(cmp(num(dp[j], j), num(j + 1, i)))
            {
                dp[i] = j + 1;
                break;
            }
        }
    }
}

void work2()
{
    f[dp[n]] = n;
    int t = dp[n];
    //while(t > 1 && a[t - 1] == '0') f[dp[t]] = n, t--;
    for(int i = n - 1; i >= 1; i--)
    {
        for(int j = dp[n] - 1; j >= i; j--)
        {
            if(cmp(num(i, j), num(j + 1, f[j + 1])))
            {
                f[i] = j;
                break;
            }
        }
    }
}

void print()
{
    int x = 1;
    string ans;
    while(x <= n)
    {
        for(int i = x; i <= f[x]; i++) ans += a[i];
        x = f[x];
        if(x != n) ans += ',';
        x++;
    }
    cout << ans << "\n";
}

int main()
{
    std::ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> a;
    n = a.length();
    a = ' ' + a;
    work1();
    work2();
    print();
    return 0;
}
```
