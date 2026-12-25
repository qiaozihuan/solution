## 前言

比较有意思的 Slope trick，思路细节比较多。

[题目传送门](https://www.luogu.com.cn/problem/P12074)。


## 做法

注意到每个 $x_i$ 的贡献是要么是 $-x_i$，要么是 $x_i$，而之前放的数可能会被后面的数影响而翻转符号，故从后往前考虑。

容易发现正号的数一定不小于负号的，故令 $f_{i,j}$ 为后 $i$ 个数，正号减负号的数的个数为 $j$。

转移方程为：

$$
f_{i,j}=\max\{f_{i-1,j-1}+x_i,f_{i-1,j+1}-x_i\}
$$

这个很像 Slope trick 的形式，但是缺了一项：$f_{i-1,j}+0$，无法直接做闵可夫斯基和。

考虑进一步化简式子，两遍都有 $x_i$ 不好处理，可以变为：

$$
f_{i,j}=\max\{f_{i-1,j-1}+2x_i,f_{i-1,j+1}\}-x_i
$$

下文把 $-x_i$ 省去。

### 挖掘性质

这里有一个非常奇妙的性质，$j-1$ 与 $j+1$ 的奇偶性相同，意味着可以按小标奇偶性把 $f_i$ 的函数图像分为两部分。

其中奇下标转移到偶下标，偶下标转移到奇下标。

那么我们对于 $j-1$ 和 $j+1$，就可以把它们视为相邻的，具体地，可以把 $2j$，$2j+1$ 视为一体。

所以转移方程变为这样，对于奇下标：

$$
f_{i,j}=\max\{f_{i-1,j}+2x_i,f_{i-1,j+1}\}
$$

对于偶下标：

$$
f_{i,j}=\max\{f_{i-1,j-1}+2x_i,f_{i-1,j}\}
$$

奇下标的转移就变成了对 $h_j$ 做闵可夫斯基和：

$$
h_j=
\begin{cases}
    0 &j=-1\\
    2x_i &j=0

\end{cases}
$$

偶下标则是对：

$$
h_j=
\begin{cases}
    0 &j=0\\
    2x_i &j=1
\end{cases}
$$

两种情况的 $h_j$ 斜率都为 $2x_i$。

故 $f_i$ 为凸函数，且闵可夫斯基和的结果是斜率归并，此题肯定是用堆维护每个长度为 $1$ 的斜率段，因此在堆中插入 $2x_i$ 即可。

### 细节

我们不需要维护两个凸函数，因为只有 $i,j$ 奇偶性相同的时候才有意义。$i\to i+1$ 后，$j$ 的奇偶性一定会发生变化（可以由分类讨论得出），初始状态是 $f_{1,1}$，因此结论可证。

在 $n$ 个格子中，$j$ 是有上界 $up$ 的，分类讨论一下：

1. $n$ 为奇数。

    - $i$ 为奇数，$up=\left\lceil \frac{n}{2}\right\rceil=\frac{n+1}{2}$。

    - $i$ 为偶数，$up=\left\lfloor \frac{n}{2}\right\rfloor+1=\left\lfloor \frac{n+2}{2}\right\rfloor$。

2. $n$ 为偶数

    - $i$ 为奇数，$up=\frac{n}{2}=\left\lfloor \frac{n+1}{2}\right\rfloor$。

    - $i$ 为偶数，$up=\frac{n}{2}+1=\frac{n+2}{2}$。

式子稍微模拟一下不难得出。$n$ 的两种情况在代码里都一样的。

$n/2$ 是因为把 $2j$，$2j+1$ 视为了整体，$i$ 为偶数时 $+1$ 是因为 $j$ 可以 $=0$。

在元素个数 $\ge up$ 时，需要不断弹出后面的斜率，注意 $up$ 是状态数，斜率段的个数是 $up-1$。

### 计算答案

考虑通过左端点求，这里需要清楚 $i$ 为奇/偶数时，凸函数的具体变化。

我们以斜率为 $2x_i$ 为平台。

- $i$ 为奇数时，平台左边取 $f_{i-1,j+1}$ 更优，整体向左平移一个单位，平台右边取 $f_{i-1,j}+2x_i$ 更优，整体向上平移 $2x_i$，平台也整体向上平移，所以实际上斜率为 $2x_i$ 的段是这样拉出来的。

  然而向左平移后会有一段斜率到第二象限去，所以要弹出，同时这一段抬高了左端点的高度，所以答案要加上它。通过图片直观感受。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/jz0uk719.png)

  在此图中，平台为 $2x_i=1$，新增的斜率为 $2x_i$ 的段就是 $CD$，左端点由 $0\to 4$。

- $i$ 为偶数时，平台左边取 $f_{i-1,j}$ 更优，整体不动，右边取 $f_{i-1,j-1}+2x_i$ 更优，整体向右移动 $1$ 单位，向上移动 $2x_i$，平台也不动，所以这种情况的斜率段是右边拉出来的，左边不会不合法，因此不用管。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/mci7i0eg.png)

  平台还是 $2x_i=1$，新增的斜率段为 $CG$。

所以用堆还不够，不仅要弹出后面的斜率，还要弹出前面的，因此要用 `multiset`。

答案就是左端点加上所有正斜率。别忘了开头省略掉的 $-\sum_{i=1}^n x_i$。

:::info[code]
```cpp
/*
思路细节比较多
*/

#include<cstdio>
#include<set>
#include<algorithm>
using namespace std;
typedef long long LL;
const int N=3e5+10;

int a[N];
multiset <int,greater<int>> mp;

void read(){}

template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;
    int f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    x*=f;
    read(args...);
}

void solve()
{
    int n,m,k;
    LL sum=0;
    read(n,m);
    for(int i=1;i<=m;i++) read(a[i]);
    reverse(a+1,a+1+m);
    mp.clear();
    for(int i=1;i<=m;i++)
    {
        sum-=a[i];  // 别忘了转化后的 dp 还有个 -a[i]
        mp.insert(a[i]<<1);
        if(i&1) sum+=*mp.begin(),mp.erase(mp.begin());  // 平移后减去第二象限的不合法斜率，同时左端点抬高。
        k=(i&1)?(n+1>>1):(n+2>>1);
        while(mp.size()>=k) mp.erase(prev(mp.end()));  // k 是状态数，但是斜率数等于状态数-1
    }
    /*
    从高度的角度来想：
    i&1==1 时，最左边的节点高度会增加最左边的斜率。
    i&1==0 时，左边一段是不动的，右边一段拉伸。
    */
    while(!mp.empty()&&*mp.begin()>=0) sum+=*mp.begin(),mp.erase(mp.begin());
    printf("%lld\n",sum);
}

int main()
{
    int t;
    read(t);
    while(t--) solve();
    return 0;
}
```
:::
