完全不会交互题的套路。非常有必要学习。

首先操作二肯定有用，因为我们永远无法通过操作一问出最小值。

然后发现如果问出最小值后一直往外将当前区间长度拓展，可以获得整个序列。这是显然的因为无论如何 $\min$ 都固定了。

然后看起来不可能在 $1000$ 次询问内问出最小值，所以肯定要部分信息和最小值一起问。

结果到这里就不会了（~~也许是因为我 perm 不是别的题解那样说的做法~~）。考虑递归获取整个序列，假设当前确定最小值的范围是 $[l,r]$，且在 $[l,r]$ 外的数都已经知道。

考虑一个非常难以想到的问法（$f(l,r)$ 表示询问区间 $[l,r]$ 在操作一下的答案）：令 $x=\max\{a_r,\min_{j=1}^{r-1}a_j\},y=\max\{a_l,\min_{j=l+1}^n a_j\}$。

如果 $y<x$，那么 $a_r$ 不是最小值，否则你会得到 $y\ge x$，与假设矛盾。那么这时直接排除 $r$ 继续。$y>x$ 同理。

如果 $x=y$，那么最小值就一定在 $l,r$ 中，直接使用询问二问出来即可，然后我们知道了最小值就可以推出所有了。

注意不要重复问，总共只会问 $n+1$ 次。代码基本没什么差别。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
int a[N];
ll pre[N], suf[N];
int get(int x);
ll query(int l, int r);
vector<int> recover(int n)
{
    for(int i = 1; i <= n; a[i] = 0, pre[i] = suf[i] = -1, i++);
    auto getpre = [&](int x) -> ll
    {
        if(x == 1) return 0;
        if(pre[x] != -1) return pre[x];
        return pre[x] = query(1, x);
    };
    auto getsuf = [&](int x) -> ll
    {
        if(x == n) return 0;
        if(suf[x] != -1) return suf[x];
        return suf[x] = query(x, n);
    };
    int l = 1, r = n;
    while(l < r)
    {
        ll x = getpre(r) - getpre(r - 1), y = getsuf(l) - getsuf(l + 1);
        if(x > y) a[r--] = x;
        else if(x < y) a[l++] = y;
        else
        {
            a[l] = get(l), a[r] = get(r);
            if(a[l] < a[r]) for(int i = l + 1; i < r; a[i] = getpre(i) - getpre(i - 1), i++);
            else for(int i = l + 1; i < r; a[i] = getsuf(i) - getsuf(i + 1), i++);
            break;
        }
    }
    vector<int> vec;
    for(int i = 1; i <= n; i++) vec.push_back(a[i]);
    return vec;
}
```
:::
