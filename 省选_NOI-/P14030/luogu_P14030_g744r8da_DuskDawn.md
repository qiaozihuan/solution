~~我太唐了，卡死在特殊性质 B。~~

称负后缀为一个只包含负数的后缀。

处理序列 $a$ 的负后缀是这道题唯一需要深入思考的地方，要不然这就是一道黄题。那么我们可以直接思考如何处理特殊性质 B。**注意，以下所有思路及构造方法都基于特殊性质 B。**

对于 $a$ 全负的情况，保证边权和最大显然就是升序排列，但这么做会导致图不连通。保证图连通，每个点 $i$ 要么向后连一条边，要么向前连一条边，它对答案的贡献即为 $\max_{j=i}^{n}a_j$。考虑将序列按照后缀最大值划分，每个 $a_i$ 如果是当前后缀最大值就作为一段区间的末尾：
$$[a_1,a_2,\cdots,a_{k_1}],[a_{k_1+1},\cdots,a_{k_2}],\cdots$$

其中 $a_{k_1}=\max_{i=1}^{n}a_i$，$a_{k_2}=\max_{i={k_1}+1}^{n}a_i$，以此类推。

考虑上面序列的第二段，也就是由点 $p \sim k_2(p=k_1+1)$ 组成的子图。在保证图连通的基础上让边权和最小，显然是每个点向最后一个点 $k_2$ 连边。构造就是 $p \sim k_2-1$ 升序编号，然后让 $k_2$ 的编号小于 $p$ 的编号。例如 $[6,7,8,5]$（注意这里因为不是整个序列所以没有从 $1$ 开始）。

对于每一段都这么处理即可，现在的问题就是将这些子图连接起来。还是以刚才的序列为例，令 $k_1=4$，$k_2=8$，假设当前是 $[2,3,4,1],[6,7,8,5]$，要将前后两段“连接”。由于第一段中的数均小于第二段，只需要在两段分别选一个数，交换即可。

最优方案显然是交换 $a_{k_1-1}$ 和 $a_{k_2}$，序列变成 $[2,3,5,1],[6,7,8,4]$。可以发现这么做只花费了 $a_{k_2}$ 的代价“连接”两段，又遵循了每一段的构造规则。这显然是最优的，因为 $a_{k_2}$ 是当前后缀最大值，这么做保证了损失最小。

总结：将序列按后缀最大值分段，构造使得每一段段头到段尾的**前一个**位置保持升序，段尾小于段头。然后将每个段段尾的**前一个**位置与**下一段**段尾交换。

补充：如果当前段只有一个数就把这个数交换过去。

至此我们得到了特殊性质 B 的构造方案。对于其他数据，先将负后缀按如上构造处理，对于其他部分采用如下方案：

- 将每个正数和负数分别提出来，**不包括第一个数**。
- 将每个负数**从后往前**编号。
- 将第一个数编号。
- 将每个正数**从前往后**编号。

编号时按照顺序递减编号。

例如对于序列 $[1,\color{blue}-1,\color{red}2,3,\color{blue}-1-2,-4,\color{red}5\color{black}]$，最优构造为 $[4,\color{blue}5,\color{red}3,2,\color{blue}6,7,\color{red}1\color{black}]$。蓝色表示负数及其编号，红色表示正数及其编号。

这么做保证了负数向后连边，正数向前连边，显然最优。

但是目前负后缀与负后缀之前的部分仍是独立的。连接也很简单，参考负后缀中连接两段的思路，直接取出序列从后往前**第一个**负数（注意这里跳过负后缀）和负后缀的第一段末尾，将这两个数的编号交换即可。

至此，我们成功得到了整体的构造方法。至于如何计算 $f(p)$，~~我也懒得多想~~，直接扔一颗树状数组上去就好了。
```cpp
#include <bits/stdc++.h>
#define N 200001
#define int long long
using namespace std;
int t,n,k,ans,lst;
int a[N],p[N],c[N];
bool vis[N];
void add(int k,int x){for (;k<N;k+=k&(-k))c[k]+=x;}
int ask(int k){
    int res=0;
    for (;k;k-=k&(-k))res+=c[k];
    return res;
}
void sol2(int pos){
    memset(vis,0,sizeof vis);
    int mx=LONG_LONG_MIN;
    for (int i=n;i>=pos;i--)
        if (mx<=a[i]){
            mx=a[i],lst=i;//lst：记录负后缀第一段末尾（其实就是第一个最大值）
            vis[i]=1;
        }
    for (int i=n,pre;i>=pos;i--){
        if (!vis[i])continue;
        int j=i;
        while (j>pos&&!vis[j-1])p[--j]=k--;
        p[i]=k--;
        if (i<n)
            if (j==i)swap(p[i],p[pre]);
            else swap(p[i-1],p[pre]);
        pre=i;
    }
}
void sol(){
    memset(c,0,sizeof c);
    cin>>n;k=n;
    for (int i=1;i<=n;i++)cin>>a[i];
    if (n==1){cout<<"0\n1\n";return;}//注意特判
    int pos=n,pos2=n;
    while (pos>1&&a[pos]<=0)pos--,pos2--;
    if (pos<n)sol2(pos+1);//处理负后缀
    while (pos2>1&&a[pos2]>0)pos2--;//找到第一个负数（跳过负后缀）
    for (int i=pos2;i>1;i--)if (a[i]<=0)p[i]=k--;
    p[1]=k--;
    for (int i=2;i<=n;i++)if (a[i]>0)p[i]=k--;
    if (pos<n)swap(p[pos2],p[lst]);//连接负后缀和前半部分
    ans=0;
    for (int i=n;i;i--)ans+=ask(p[i]-1),add(p[i],a[i]);
    cout<<ans<<endl;
    for (int i=1;i<=n;i++)cout<<p[i]<<" ";
    cout<<endl;
}
signed main(){
    // freopen("data.txt","r",stdin);
    // freopen("code.txt","w",stdout);
    for (cin>>t;t;t--)sol();
    return 0;
}
```
