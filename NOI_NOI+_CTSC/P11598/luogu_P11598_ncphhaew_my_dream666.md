## 前言

Slope trick 经典题型。

[题目传送门](https://www.luogu.com.cn/problem/P11598)。

## 题意简述

给出一个长为 $n$ 的序列 $a_i$ 和一个非负整数 $H$，要求一个序列 $b_i\ge 0$，满足对于 $i<n$，有 $\lvert b_i-b_{i+1}\rvert\le H$，求出 $\sum_{i=1}^n\lvert a_i-b_i\rvert$ 的最小值。

$1\le n\le 2\times 10^5$，$0\le H\le 10^9$，$0\le a_i\le 10^9$。

## 做法

先考虑一些小的限制。

它要满足 $b_i\ge 0$，但是 $a_i\ge 0$，所以 $b_i<0$ 时一定不优，所以不用考虑它。

可以 DP 了，令 $f_{i,j}$ 为前 $i$ 个，$b_i=j$ 的最小代价。

转移方程为：

$$
f_{i,j}=\lvert a_i-j\rvert+\min_{k=j-H}^{j+H} f_{i-1,k}
$$

若 $f_i$ 为凸函数，那么转移分别对应凸函数相加，以及自身区间取 $\min$，显然得到的仍然是下凸函数，故可以使用 Slope trick。

因为绝对值斜率变化很小，考虑维护拐点。

$\min_{k=j-H}^{j+H} f_{i-1,k}$ 有两种考虑方法，令斜率为 $K$：

- 直接在凸包上想，肯定有一个平台 $[L,R]$（$K=0$），对于平台左边，如果 $j+H\le L$，那么取 $f_{i-1,j+H}$ 最小，若 $j+H\ge L$，则可以取到全局最小值。
  
  能取到最小值的也会变成平台，所以转移相当于把平台往左平移 $H$ 个单位，斜率也相应平移。平台右边同理。这就是经典的平台拉伸操作。

- 也可以直接考虑闵可夫斯基和，相当于对 $h_x=0,x\in[-H,H]$ 做闵可夫斯基和，斜率归并后就是插入一个长为 $2H$ 且为 $0$ 的斜率段，即平台增加 $2H$，但是具体的平台操作需要用第一种方法稍加考虑。


### 维护

根据刚才分析，用两个堆维护平台左右两边拐点，堆顶分别为平台左右端点。

平移操作在上面打 $tag$，弹出时记得加上。

对于 $\lvert a_i-j\rvert$ 分类讨论：

- $a_i\in [L,R]$，即左边斜率 $-1$，右边 $+1$，分别在左右两个堆加入 $a_i$ 即可。

- $a_i<L$，在左堆插入两次 $a_i$，再把左堆顶弹入右堆。因为平台斜率会变成 $1$，斜率为 $-1$ 的会变成平台，所以平台左右端点均要往左跳一个，即在右堆插入左堆顶。

- $a_i>L$，在右堆插入两次 $a_i$，再把右堆顶弹入左堆。与第二种情况同理。

### 计算答案

可以求出凸包的左右端点高度，即把所有 $a_i$ 变为最小/大值的代价，然后推到平台。

但是更方便地，可以直接维护平台高度，它只受 $\lvert a_i-j\rvert$ 影响，还是分类讨论：

- $a_i\in [L,R]$，平台高度不变。

- $a_i<L$，平台升高 $a_i-L$。相当于直接在值上考虑，即 $\lvert a_i-j\rvert$，带入 $j=L$ 可得 $a_i-L$。

- $a_i>R$，平台升高 $R-a_i$。与第二种同理。

代码非常好写：

:::info[code]

```cpp
#include<cstdio>
#include<queue>
#include<vector>
using namespace std;
typedef long long LL;
const int N=2e5+10;
const int inf=0x3f3f3f3f;

int a[N];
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
    int n,m;
    read(n,m);
    for(int i=1;i<=n;i++) read(a[i]);
    LL L,R,ans,l,r;
    L=R=ans=0;
    ql.push(-1);  qr.push(inf);
    for(int i=1;i<=n;i++)
    {
        L-=m;  R+=m;
        l=ql.top()+L;  r=qr.top()+R;
        if(l<=a[i]&&a[i]<=r) ql.push(a[i]-L),qr.push(a[i]-R);
        else if(a[i]<l)
        {
            ans+=l-a[i];
            ql.push(a[i]-L);  ql.push(a[i]-L);
            qr.push(ql.top()+L-R);  ql.pop();
        }
        else
        {
            ans+=a[i]-r;
            qr.push(a[i]-R);  qr.push(a[i]-R);
            ql.push(qr.top()+R-L);  qr.pop();
        }
    }
    printf("%lld\n",ans);
    return 0;
}
```
:::
