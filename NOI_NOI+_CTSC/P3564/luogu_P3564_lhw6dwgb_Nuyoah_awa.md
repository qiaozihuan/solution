看没有人讲 set 加二分的解法，来补一篇题解。

### 题目大意

给定一个字符串，从中找出一个最长的子串，使得这个字符串从左往右扫和从右往左扫，始终保证 `p` 的个数不小于 `j` 的个数。

### 题目分析

先看数据范围，$n\le 10^6$。

大概时间复杂度就是 $\mathcal O(n) \sim \mathcal O(n \log n)$。

1. 我们先考虑从左往右扫，`p` 的个数不小于 `j` 的个数：

不妨将其变形为：一个子串区间 $l \sim r$，对于所有区间 $\sum\limits_{mid = l}^{mid \le r} mid \sim r$ 中，`p` 的个数不小于 `j` 的个数。

我们发现，对于每个区间，我们都可以通过前缀和判断是否合法，我们不妨将 `p` 看成 $1$，`j` 看成 $-1$，对于一个区间 $l \sim r$，如果 $s_r - s_l \ge 0$，那么就满足 `p` 的个数不小于 `j` 的个数。

所以一个子串需满足 $\sum\limits_{i = l}^{i \le r} s_r - s_i \ge 0$，即 $\sum\limits_{i = l}^{i \le r} s_i \le s_r$。

然后，我们容易发现，对于多个最长的合法区间（即左右界不可再延伸），它们有如下性质：

它们只可能像下图所示情况：

![P3564-1](https://z1.ax1x.com/2023/11/05/piQNfr4.png)

而不可能像下图的情况：

![P3564-2](https://z1.ax1x.com/2023/11/05/piQN2xU.png)

所以，我们很容易想到从左往右扫，用单调栈维护右界为 $r$，满足条件的最远左界 $g_i$。

2. 我们先考虑从右往左扫，`p` 的个数不小于 `j` 的个数：

思路同上，从右往左扫，求出 $f_i$。

3. 然后，我们就将问题转化为了区间覆盖问题。

我们观察如下图的情况（黄色表示 $f_i$，绿色表示 $g_i$，蓝色表示最长合法区间）：

![P3564-3](https://z1.ax1x.com/2023/11/05/piQNWMF.png)

我们不难发现，合法区间即为黄色和绿色都覆盖到的区间。

于是，我们可以枚举左界 $l$，然后看 $l \sim f_l$ 中被绿色覆盖的情况，对于答案有贡献的就是绿色区间右界在 $l \sim f_l$ 范围内，且左界在 $l$ 及其左边的情况，我们取最大值。

很明显，可以用 set 维护然后二分（具体见下面代码）。

看似上述情况可以用单调队列优化，但是我们发现 $f_i$ 显然不满足单调性，所以我们不能轻易地删除单调队列里的元素，这种情况下，单调队列退化成 $\mathcal O(n^2)$ 的。

时间复杂度是预处理 $\mathcal O(n)$，求答案枚举加二分 $\mathcal O(n \log n)$，总的时间复杂度也是 $\mathcal O(n \log n)$ 的。

PS：但是 set 自带的常数比较大，可能跑起来会比较慢，有可能会被轻微卡常（也可以写自己手写线段树）。

### code
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <set>
#include <stack>

using namespace std;

const int N = 1e6 + 5;
int n, sum[N], f[N], g[N], ans, m;
string str;
set <int> s;
vector <int> e[N];
stack <int> st;

int main()
{
    scanf("%d", &n);
    cin >> str;
    str = "#" + str;
    ans = 0;
    s.clear();
    for(register int i = 0;i <= n;i++)
        e[i].clear();
    for(register int i = 1;i <= n;i++)
        sum[i] = sum[i-1] + (str[i] == 'p' ? 1 : -1);
    while(!st.empty())  st.pop();
    for(register int i = n;i >= 1;i--)
    {
        st.push(i);
        while(!st.empty() && sum[st.top()] - sum[i-1] >= 0)
            st.pop();
        if(st.empty())
            f[i] = n;
        else
            f[i] = st.top() + 1;
    }
    while(!st.empty())  st.pop();
    for(register int i = 1;i <= n;i++)
    {
        st.push(i - 1);
        while(!st.empty() && sum[i] - sum[st.top()] >= 0)
            st.pop();
        if(st.empty())
            g[i] = 1;
        else
            g[i] = st.top() + 1;
        if(str[i] == 'p')
            e[g[i]].push_back(i);
    }
    for(register int i = 1;i <= n;i++)
    {
        for(register int j = 0;j < e[i].size();j++)
            s.insert(e[i][j]);
        if(str[i] == 'j') continue;
        set<int>::iterator it = s.upper_bound(f[i]);
        if(it != s.begin()) it--;
        //printf("%d %d\n", *it, i);
        if(it != s.end() && f[i] >= *it && g[*it] <= i)
            ans = max(ans, *it - i + 1);
    }
    printf("%d\n", ans);
    return 0;
}
```
