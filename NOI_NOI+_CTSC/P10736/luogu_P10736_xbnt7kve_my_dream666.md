## 前言

做的第一道维护斜率的题。此题题解基本上都用的反悔贪心，但是这里讲解 Slope trick 的方法。

[题目传送门](https://www.luogu.com.cn/problem/P10736)。

方法一的思路由 @[Wxb2010](luogu://user/1415227) 提供。

## 做法

考虑 DP，令 $f_{i,j}$ 为前 $i$ 个格子，第 $i$ 个格子挖的深度为 $j$ 的最大价值。

转移方程为：

$$
f_{i,j}=j\times p_i+\max_{k=j-1}^{j+1}f_{i-1,k}
$$

若 $f_i$ 为凸函数，对自身区间取 $\max$，再加上一个一次函数，得到的仍然是凸函数。因此 $f_i$ 是上凸函数，考虑 Slope trick。

### 方法一

此题斜率较大，维护拐点不可行，因此维护斜率。

对于 $\max_{k=j-1}^{j+1}f_{i-1,k}$，实际上是对 $h_x=0\; (x\in[-1,1])$ 做闵可夫斯基和。相当于插入一个长度为 $2$，斜率为 $0$ 的段，用堆维护，因为堆中维护的是长度为 $1$ 的段，所以要插入两次。

但是会面临一个问题，到最后会有 $2n$ 个斜率段，按理来说只有 $1\sim n$ 共 $n$ 个斜率段才对。

实际上多出来的 $n$ 个是 $-n\sim -1$ 的，转移时我们向右平移 $1$，也向左平移 $1$。然而 $<0$ 那部分是不合法的，为了正确维护，每次需要把向左平移的那部分弹出。

具体地，维护大根堆，插入两次 $0$ 后，弹出堆顶。

对于 $j\times p_i$，全局加上一个斜率，打 $tag$ 即可。

这样可以正确维护一个凸函数，考虑求出答案 $\max(f_{n,0},f_{n,1})$。

可以先求出凸函数右端点，再推到左边，右端点实际上是 $f_{n,n}$（假设右边能挖 $n$ 格），满足条件只有一种方案，即第 $i$ 格挖 $i$ 层，因此 $f_{n,n}=\sum_{i=1}^n i\times p_i$。

然后不断减去堆顶，就可以求出 $f_{n,0},f_{n,1}$。

:::info[code]
```cpp
#include<cstdio>
#include<queue>
using namespace std;
typedef long long LL;
const int N=2.5e5+10;

int a[N];
priority_queue <LL> q;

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

int main()
{
    int n;
    LL tag=0,sum=0,temp;
    read(n);
    for(int i=1;i<=n;i++) read(a[i]);
    for(int i=1;i<=n;i++)
    {
        q.push(-tag);  q.push(-tag);  tag+=a[i];
        q.pop();  sum+=1ll*a[i]*i;
    }
    temp=q.top()+tag;  // 0\sim 1 那段斜率
    for(int i=1;i<=n;i++) sum-=tag+q.top(),q.pop();
    printf("%lld\n",max(sum,sum+temp));
    return 0;
}
```
:::

### 方法二

还是维护拐点，但是堆中需要用 `pair` 存一下斜率。

对于 $\max_{k=j-1}^{j+1}f_{i-1,k}$，根据平台 $[L,R]$，分类讨论。

- $j<L-1$，取 $f_{i-1,j+1}$ 更大。

- $j\in [L-1,R+1]$，可以取全局最大值，成为新的平台。

- $j>R+1$，取 $f_{i-1,j-1}$ 更大。

因此这个操作实际上是将平台左端点以及左部分斜率向左平移 $1$，右端点和右部分斜率向右平移 $1$，打 $tag$ 即可。（这也解释了方法一出现的情况）

然后斜率全局加上 $p_i$，问题在于加上它后，平台的移动跨度比较大，会导致超时。

可以把堆改成 FHQ treap，找出需要移动的区间，$\operatorname{split}$ 出来，然后 $\operatorname{merge}$，就可以暴力维护。

具体代码看提交记录的最劣解。建议学一下方法一，因为好写程度远大于 FHQ，感兴趣可以写一下这个方法。
