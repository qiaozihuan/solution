好题，个人感觉有蓝，最近难度调整了，也可以是青。

使用单调栈加倍增，这是一个较为好写的做法。

## 方法

容易发现可以将队首和其他部分分开讨论。

### 队首部分

可以发现队首就是用打擂台的方式维护最大值，第一个插入到队首的元素是原序列的第一个元素，而后面的每一个插入到队首的元素都是原来的队首往后第一个比它大的元素。

可以通过单调栈很容易的找到每一个元素后面第一个比它大的元素。

可以通过倍增的方式来维护以每一个元素为开头，每次找到后面一个比它大的元素，找 $2^k$ 次会到哪里，于是可以维护 $[l,r]$ 区间内会有多少个元素插入到队首。

### 其他部分

再来讨论其他部分，我们定义新序列为把原序列去除会成为队首的元素后重新拼接的序列。

这里面的元素不可能成为队首，所以一定会插入到队尾，而队列的大小是否会增加只取决于这个元素是否不大于新序列中的上一个元素，只要不大于，就不会出现弹出队尾，然后再插入队尾就会造成队列长度增加。

但是会发现新序列在原序列中是被割裂开的，如何维护呢？

我们称将一个序列当做新序列插入队尾后最终剩余的元素个数为其大小权值。

可以先处理出 $h_i = i - \sum_{j = 2}^{i} [a_j > a_{j - 1}]$，这是区间 $[1,i]$ 的大小权值，于是对于任意一个区间 $[l,r]$，其大小权值就是 $h_r-h_l+1$，注意这里不能按照普通的前缀和方式减去 $h_{l - 1}$，因为第一个元素一定会造成队列长度增加。

然后我们观察插入队尾操作的性质，向队尾进行插入，似乎只需要知道队尾元素就能处理插入这个元素会不会使队列长度增加，而队尾元素一定是新序列的最后一个元素。

于是在维护一个区间的大小权值时，我们只需额外储存开头和结尾的元素就能轻松处理两个新序列合并时大小权值的变化。

具体的，对一个新序列 $A$，我们需要记录 $A_l,A_r,A_{siz}$ 分别表示其开头结尾元素以及大小权值。

对于两个新序列 $A,B$，我们定义其拼接后的新序列为 $C = A + B$，那么有

$$
\begin{cases}
C_l=A_l
\\
C_r=B_r
\\
C_{siz}=A_{siz}+B_{siz}-[A_r<B_l]
\end{cases}
$$

这样，我们可以极容易的使用结构体来进行新序列的合并。

然后顺便在倍增的时候顺便维护当前这一段对应的新序列的几个值就行。

时间复杂度 $\Theta((n + q) \log n)$，空间复杂度 $\Theta(n \log n)$。

常数可能有点大，实现细节见代码。

:::success[AC 代码]

当你把思路搞清楚后，会发现很好写。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace {} // 这里应该有一个 IO 模板

constexpr int N = 500007,LOG = 19,inf = 2e9;
int n,q,nl[N],ql[N],qtop,fl[N],hl[N];

struct emo // 新序列的维护
{
    int l,r,siz;
};

emo operator +(emo a,emo b) // 通过重载加法的方式实现合并
{
    // -1 表示空序列，需要单独讨论
    if(a.l == -1 || b.l == -1) return a.l == -1?b:a;
    return emo{a.l,b.r,a.siz + b.siz - (a.r < b.l)};
}

struct node
{
    int to;
    emo info;
}tl[LOG][N];

node operator +(node a,node b)
{
    return node{b.to,a.info + b.info};
}

emo make(int l,int r) // 把原序列的子区间当做新序列
{
    if(l > r) return emo{-1,-1,0};
    return emo{nl[l],nl[r],hl[r] - hl[l] + 1};
}

int main()
{
    read(n,q);
    for(int i = 1;i <= n;i++)
        read(nl[i]);
    nl[n + 1] = inf;
    for(int i = 1;i <= n + 1;i++) // 单调栈处理每个元素后面第一个比它大的
    {
        while(qtop && nl[i] > nl[ql[qtop]])
            fl[ql[qtop--]] = i;
        ql[++qtop] = i;
    }
    fl[n + 1] = n + 1;
    hl[1] = 1;
    for(int i = 2;i <= n;i++) 
        hl[i] = hl[i - 1] + (nl[i] <= nl[i - 1]);
    for(int i = 1;i <= n + 1;i++)
        tl[0][i] = node{fl[i],make(i + 1,fl[i] - 1)};
    for(int w = 0;w + 1 < LOG;w++)
        for(int i = 1;i <= n + 1;i++)
            tl[w + 1][i] = tl[w][i] + tl[w][tl[w][i].to];
    while(q--)
    {
        int l,r;
        read(l,r);
        emo ans{-1,-1,0};
        for(int w = LOG - 1;~w;w--)
            if(tl[w][l].to <= r)
                ans = ans + tl[w][l].info,l = tl[w][l].to;
        emo val = ans + make(l + 1,r); // 别忘了加上结尾的一段
        write(val.siz + 1),putc('\n');
    }
    return 0;
}
```

:::

### 后记

记得在讲前缀和的时候说要用 $h_r - h_l + 1$ 吗？实际上 $h_r - h_{l - 1}$ 并不会出错，至于为什么，留作读者思考（并不是数据水的问题）。

如有助，勿忘赞。
