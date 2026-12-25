## 前言

比较复杂的 Slope trick，涉及到一些 Slope trick 的本质/性质。

[题目传送门](https://www.luogu.com.cn/problem/P4272)。

## 做法

简要概括一下，$X_i$ 单调不减，并且 $X_i\in[1,Q]$，第三个限制的意思实际上是一定存在合法的 $Y$ 序列，因此不用管。

重点显然在于 $Y$ 的限制，先不考虑 $Y_i\in [1,Q]$。

令 $f_{i,j}$ 为前 $i$ 个，$Y_i=j$ 的最小代价。

转移方程为：

$$
f_{i,j}=\lvert X_i-j\rvert+\min_{j-B}^{j-A}f_{i,j}
$$

转移方程和 [这题](https://www.luogu.com.cn/problem/P11598) 非常类似，可以看 [我的题解](https://www.luogu.com.cn/article/ncphhaew)。发现是凸函数，采用 Slope trick，仅简要概括方法。

维护拐点，用两个堆维护平台左右两边，取 $\min$ 操作就是将平台左端向右平移 $A$，右端向右平移 $B$，打 $tag$ 即可。

绝对值操作分类讨论：

- $a_i\in [L,R]$，分别在左右两个堆加入 $a_i$。

- $a_i<L$，在左堆插入两次 $a_i$，再把左堆顶弹入右堆。

- $a_i>L$，在右堆插入两次 $a_i$，再把右堆顶弹入左堆。

### 计算答案

对于 $Y_i\in[1,Q]$ 的限制，可以在计算答案时完成，先考虑 $Y_i\le Q$。

令 $a_i$ 为前 $i$ 个 $Y_i=a_i$ 时取到最小值，维护时取平台右端点。

从后往前考虑，因为越后面，越全局更优。如果 $a_i>Q$，直接调整 $a_i\gets Q$ 即可，这样调整的代价是最小的，满足正确性。

考虑 $Y_i>1$，本题重点在于这个。

可能存在一种情况，$Y_i$ 取到 $a_i$ 后，后面无论怎样都无法满足限制 $[A,B]$，所以 $Y_i$ 实际上有一个隐藏下界，即 $b_i=1+(i-1)\times A$。

#### 错误解法

1. 有人可能说：和上面一样进行调整不就行了吗，如果 $a_i<b_i$，那么 $a_i\gets b_i$，但是这样是错的。

   Slope trick 有个很重要的一点：**对于所有限制，都应在转移时考虑，不然求出来的最优值，是不考虑该限制的最优值，最后进行调整无法得到满足该限制的最优值**。

   例如 $f_{i-1,x}\;(x<b_{i-1})$ 可能转移到 $f_{i,x+B}\;(x+B\ge b_i)$。

2. 有人可能又问：满足了 $Y_i\le Q$ 的限制吗，这个还不是最后调整的，凭什么它能最后调整。
   
   因为 $f_{i,Q}$ 不可能从 $f_{i-1,x},x>Q$ 的地方转移过来，所以隐式满足了这个限制。

根据上面的转移，$a_i<Q$ 是容易满足的，$a_i>1$ 不是很好处理，所以对于 $Q$ 限制，采取调整，对于 $1$ 限制，另想它法。

#### 正确解法 1

既然转移无法满足条件，那么使它满足条件就行。具体地，不从 $<b_{i-1}$ 的部分转移。

则左堆需要用 `set` 维护，弹出首节点直到 $\ge b_{i-1}$。

但是这样会有种种不便之处，例如平台可能会被弹没，再次出现平台怎么办，$tagl$ 应该怎么变，左堆可能为空等一堆分类讨论，稍不留神就错了，因此不推荐强硬维护。

#### 正确解法 2

每次通过 $X_i$ 更新时，都对 $X_i\gets \max(X_i,b_i)$，这样一定是对的，因为 $X_i$ 无论如何都要到达下界，提前到达绝对是正确的。

现在看一下转移是否能自动满足条件，~~想了半天，终于会证了~~，我们只需要证合法状态的值一定由合法状态转移过来。

感性证明：因为 $X_i\ge b_i$，所以减少 $X_i$ 只会使答案更劣（姑且不考虑是否可行）。全部到达下界的 $X_i$ 已经是一组合法解，为了缩小代价，仅会在此基础上增加，因为实际值不会比下界小，所以不合法的 $f_{i,j}$ 一定更劣，相当于已经弹出。

:::success[严谨证明]

先根据凸包的转移来分类讨论，平台一定处于合法区间，即左端点 $\ge X_i$：

- $X_i<L$，平台一定在 $X_i$ 右边，

- $X_i\in[L,R]$，平台就在 $X_i$，合法。

- $X_i>R$，考虑平台一共进行了那些操作，左端点先往右平移 $A$，再往右跳一次。

  因为平移前在合法区间，合法区间也是往右平移 $A$，所以平移后它就已经在合法区间内，往右跳一次更在合法区间内。

新平台一定由旧平台转移过来，我们只需关心平台以及其右部分，因为平台只会往右移，不会往左。平台已经合法，其右边肯定合法。

实际代码中就不需要将 $a_i$ 对 $b_i$ 取 $\max$ 了，因为保证了平台合法。

:::

最后再根据 $[A,B]$ 的限制进行最小调整即可。

代码非常好写：

:::info[code]
```cpp
#include<cstdio>
#include<queue>
#include<algorithm>
using namespace std;
typedef long long LL;
const int N=5e5+10;

int a[N],f[N];
priority_queue <LL> ql;
priority_queue <LL,vector<LL>,greater<LL>> qr;

void read(){}

template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    read(args...);
}

int main()
{
    int n,m,liml,limr,x;
    LL tagl,tagr,l,r;
    read(n,m,liml,limr,a[1]);
    ql.emplace(a[1]);  qr.emplace(a[1]);
    f[1]=a[1];  tagl=tagr=0;
    for(int i=2;i<=n;i++)
    {
        read(a[i]); tagl+=liml;  tagr+=limr;
        x=max(a[i]+0ll,1+tagl);
        l=ql.top()+tagl;  r=qr.top()+tagr;
        if(x>=l&&x<=r) ql.emplace(x-tagl),qr.emplace(x-tagr);
        else if(x<l)
        {
            ql.emplace(x-tagl);  ql.emplace(x-tagl);
            qr.emplace(ql.top()+tagl-tagr);
            ql.pop();
        }
        else
        {
            qr.emplace(x-tagr);  qr.emplace(x-tagr);
            ql.emplace(qr.top()+tagr-tagl);
            qr.pop();
        }
        f[i]=min(ql.top()+tagl,m+0ll);
    }
    for(int i=n-1;i>=1;i--)
    {
        if(f[i+1]-f[i]>limr) f[i]=f[i+1]-limr;
        else if(f[i+1]-f[i]<liml) f[i]=f[i+1]-liml;
    }
    LL ans=0;
    for(int i=1;i<=n;i++) ans+=f[i]>a[i]?f[i]-a[i]:a[i]-f[i];
    printf("%lld\n",ans);
    return 0;
}
```
:::
