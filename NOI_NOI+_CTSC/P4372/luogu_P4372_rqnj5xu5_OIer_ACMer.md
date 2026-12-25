~~牛之进化~~。

------------
注：本题笔者用的方法比较简单，因此不会过多阐述证明和原理，望周知！

------------
## 大致思路：
首先，我们很容易就想到冒泡排序这一~~毒瘤~~暴力算法。但，为了得满分，我们先来观察一下题目细节，发现 $\operatorname{workcounter}$ 函数每次加的是当前的长度，也就是说当前每个元素会对答案产生加 $1$ 的贡献。一个元素会一直产生贡献直到它两边都有分隔点。如果我们**求出了每个分隔点出现的时间**，那么每个点的贡献就是两边分割点出现时间的较大值。

考虑怎么算 $i$ 和 $i+1$ 间出现分隔点的时间：出现分隔点当且仅当前前 $i$ 小的数全部在分隔点之前。一轮冒泡过后前 $i$ 个数中**最靠右的数一定会向左移一位**，所以出现的时间就是 $r - i$。具体实现的话，我们可以先把所有元素排序（先按大小，**再按原序列中的位置，因为冒泡排序是稳定排序**，用 $\operatorname{cmp}$ 函数实现），从左往右求出现时间，同时用第 $i$ 小的元素的初始位置维护当前最靠右的位置。最后用上文提到的方法求出答案就好了。

然而，我们还要注意一件事：当 $n=1$ 的时候要特殊处理，因为**根本不会进入循环**，会漏掉；而且如果一个位置两边一开始就有分隔点，**它也会产生 $1$ 的贡献**，因为这相当于是个 do 和 while 循环。复杂度瓶颈在于排序，总复杂度为 $O(N \log{N})$。

------------
## 代码如下：

```c++
#include <bits/stdc++.h>
using namespace std;
inline int read()
{
    register int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-')
        {
            f = -1;
        }
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}
struct node
{
    int x, id;
} a[100010];
bool cmp(node x, node y)
{
    if (x.x == y.x)
    {
        return x.id < y.id;
    }
    else
    {
        return x.x < y.x;
    }
}
int t[100010];
int main()
{
    int n;
    n = read();
    for (int i = 1; i <= n; i++)
    {
        a[i].x = read();
        a[i].id = i;
    }
    if (n == 1)
    {
        cout << 0;
        return 0;
    }
    sort(a + 1, a + n + 1, cmp);
    int maxx = 0;
    for (int i = 1; i < n; i++)
    {
        maxx = max(maxx, a[i].id);
        t[i] = maxx - i;
    }
    long long ans = 0;
    for (int i = 1; i <= n; i++)
    {
        int tmp = 0;
        if (i >= 1)
        {
            tmp = max(tmp, t[i - 1]);
        }
        if (i < n)
        {
            tmp = max(tmp, t[i]);
        }
        if (tmp == 0)
        {
            tmp = 1;
        }
        ans += tmp;
    }
    cout << ans << endl;
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/122988971)
