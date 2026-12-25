首先至少有 $M=\max_i b_i$ 只海鸥，其次如果第 $i$ 天多来了一些海鸥，一定会分别累加到答案里，即 $S=\sum_i \max(b_i-b_{i-1},0)$（$0$ 下标、模 $n$ 循环）。

我们猜测 $m=\max(M,S)$ 即答案。下文给出达到这一下界的一构造方式。

初始假设所有海鸥全年在岛。找到一个下标 $p\ \mathrm{s.t.}\ b_p=i$，建立存有在岛海鸥编号的一个循环队列，大小为 $m$，初始存有 $[0,M)$。

指针 $i$ 从 $p+1$ 开始循环后移至 $p$ 结束，对于一个 $i$ 和其前继 $i-1$，我们考察 $b_i-b_{i-1}$：

- 若为正，我们在第 $i$ 天早晨让相应数量的海鸥来岛，即右移循环队列右指针。
- 若为负，我们在第 $i-1$ 天傍晚让相应数量的海鸥离岛，即右移循环队列左指针。
- 若为 $0$ 忽略。

证明：首先第 $i$ 天队列总有 $b_i$ 个连续编号，不会出现在岛海鸥重复到来。其次，首尾指针移动总距离相同，易得其为 $S$，注意 $m=\max(M,S)$。

- 若 $S=m$，则相当于绕了一圈，最终状态相等，且元素恰好出队、入队各一次。
- 若 $S<m$，则此时 $m=M$，这相当于初始时全部海鸥在岛，所以最终指针所代表的也是全体海鸥，状态相等。由于移动了 $S$ 次，所以只有 $S$ 只海鸥离岛、来岛。剩余的 $m-S$ 只全年在岛，即初始假设的状态。

$O(n)$，代码很短。

```cpp
#include<iostream>
#define int long long
using namespace std;
const int N=2e5;
int ms,mx,n,m,a[N],p,l,r,u[N],v[N];
signed main()
{
    cin>>n;
    for(int i=0;i<n;i++)cin>>a[i];
    for(int i=0;i<n;i++)
        ms+=max(a[(i+1)%n]-a[i],0ll),mx=max(mx,a[i]);
    cout<<(m=max(ms,mx))<<'\n';
    if(m>N)return 0;
    for(int i=0;i<n;i++)if(a[i]==mx)p=i;
    l=0,r=mx%m;
    for(int i=0;i<m;i++)u[i]=0,v[i]=n-1;
    for(int d=0;d<n;d++)
    {
        int pr=(d+p)%n,nw=(d+p+1)%n;
        int x=a[nw]-a[pr];
        if(x>=0)for(int i=0;i<x;i++)
            u[r]=nw,r=(r+1)%m;
        else for(int i=0;i<-x;i++)
            v[l]=pr,l=(l+1)%m;
    }
    for(int i=0;i<m;i++)
        cout<<u[i]+1<<' '<<v[i]+1<<'\n';
}
```
