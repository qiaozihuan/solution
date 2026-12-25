## P16366 [OOI 2026] Anxiety Before the Olympiad

### 题意

给定长度为 $n$ 的序列 $a_1, a_2, \dots, a_n$ 与 $b_1, b_2, \dots, b_n$，以及一个计划限制数组 $p_1, p_2, \dots, p_n$。

你需要选择一个前缀长度 $k \in [1, n]$，并为前 $k$ 个人分配一个非负整数的时间序列 $t_1, t_2, \dots, t_k$，在满足以下所有条件的前提下，最大化总收益：

1. 时间单调性：分配的时间必须非降，即 $0 \le t_1 \le t_2 \le \dots \le t_k$。

2. 入场限制：所有人必须在入场前完成谈话，即对于所有的 $1 \le i \le k$，有 $t_i < i$。

3. 计划限制：如果 $p_x \neq -1$，则表示在第 $x$ 分钟必须恰好谈完前 $p_x$ 个人。形式化要求 $t_{p_x} < x$，且如果 $p_x < k$，还需满足 $t_{p_x + 1} \ge x$。

最大化目标：$\sum_{i=1}^k (a_i + t_i \cdot b_i)$。

$1 \leq n \leq 10^6$，剩下的不重要。

### 题解

如果确定了 $p$，答案可以写成：

$$\sum_{i=1}^n\sum_{j=p_{i-1}+1}^{p_i} (a_j+i \cdot b_j)$$

并且 $p$ 的限制条件有：

- 存在一个前缀，这个前缀必须满足 $p_i \geq i$，并且这个前缀以后 $p$ 必须不变。
- 题目所给的限制（也就是一些 $p$ 的取值给你了）。

把式子拆掉。令 $S$ 为 $a$ 的前缀和，$T$ 为 $b$ 的前缀和：

$$\begin{aligned}
& \sum_{i=1}^n\sum_{j=p_{i-1}+1}^{p_i} (a_j+i \cdot b_j)
\\=& \sum_{i=1}^n\sum_{j=p_{i-1}+1}^{p_i}a_j+\sum_{i=1}^n i \sum_{j=p_{i-1}+1}^{p_i}b_j
\\=& S_{p_n}+\sum_{i=1}^n i (T_{p_i}-T_{p_{i-1}})
\\=& S_{p_n}+\sum_{i=1}^n\sum_{j=1}^i (T_{p_i}-T_{p_{i-1}})
\\=& S_{p_n}+\sum_{j=1}^n\sum_{i=j}^{n}(T_{p_i} - T_{p_{i-1}})
\\=& S_{p_n}+\sum_{j=1}^n (T_{p_n} - T_{p_{j-1}})
\\=& S_{p_n}+ nT_{p_n} -\sum_{j=0}^{n-1} T_{p_j}
\end{aligned}$$

相当于按照 $p$ 的限制选择 $T$，最大化以上的式子。

首先可以找到 $p$ 最后一个不是 $-1$ 的位置 $pos$，按照在这个位置之前以及这个位置之后分类讨论：

- 如果在 $pos$ 之前的 $p_i=-1$，需要找到在 $i$ 之后第一个 $p_i$ 非 $1$ 的位置 $r$，相当于查询 $[i,r]$ 中 $T$ 的最小值。

    在 $i$ 逐渐变大的过程中相当于是一个滑动窗口，可以使用单调队列维护。

- 如果在 $pos$ 之前的 $p_i$ 不是 $-1$，需要把队列中的所有元素弹出。

接下来所有的数字都是 $-1$，可以发现：

如果确定 $p_n$ 之后，$S_{p_n}+ nT_{p_n} $ 是常数，而 $\sum_{j=0}^{n-1} T_{p_j}$ 的最小化与前缀和数组 $T$ 从 $pos$（$p$ 最后一个不是 $-1$ 的位置）到 $p_n$ 的**后缀最小值**相关。

设 $T$ 在这段区间的后缀最小值下标为 $id_1,id_2,\cdots,id_v$，相当于在 $[pos,id_1]$ 的贡献为 $p_{id_1}$，在 $(id_1,id_2]$ 的贡献为 $p_{id_2}$，以此类推。

而这个不难使用单调栈维护，具体实现可以看代码。

时间复杂度线性。代码实际上很简洁。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
constexpr ll N=1e6+5,inf=8e18;
ll n,a[N],b[N],p[N],qu[N],head,tail;
struct opr{
    ll pos,val;
};
vector<opr> ve;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i]>>b[i];
        a[i]+=a[i-1];
        b[i]+=b[i-1];
    }
    for(int i=1;i<=n;i++){
        cin>>p[i];
        if(p[i]!=-1){
            ve.push_back({i,p[i]});
        }
    }
    int pos=0,val=0;
    ll sum=0,ans=-inf;
    for(auto &i:ve){
        for(ll k=val+1;k<=i.val;k++){
            while(head<tail && b[qu[tail]]>b[k])tail--;
            qu[++tail]=k;
        }
        for(ll k=pos+1;k<i.pos;k++){
            while(head<tail && qu[head+1]<k)head++;
            sum+=b[qu[head+1]];
        }
        while(head<tail && qu[head+1]<i.val)head++;
        sum+=b[qu[head+1]];
        val=i.val;
        pos=i.pos;
    }
    ll allsum=(val-pos)*b[qu[head+1]];
    ans=max(ans,a[val]+val*b[val]-allsum-sum);
    qu[head]=pos;
    for(val++;val<=n;val++){
        while(head<tail && b[qu[tail]]>b[val]){
            allsum-=(qu[tail]-qu[tail-1])*b[qu[tail]];
            tail--;
        }
        qu[++tail]=val;
        allsum+=(qu[tail]-qu[tail-1])*b[val];
        ans=max(ans,a[val]+val*b[val]-allsum-sum);
    }
    cout<<ans<<"\n";
    return 0;
}
```
