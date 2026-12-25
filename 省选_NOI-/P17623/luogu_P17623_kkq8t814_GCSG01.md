验题人题解。

这题应该没有 F 难吧。
 
## Solution

下面讨论普遍情况，当 $n$ 较小时产生的一些 corner case 还请自行推导。

记 $P=2^{\lfloor\log_2 n\rfloor}$。

我们构造出的 $\operatorname{mex}$ 肯定在 $[0,n]$ 中。

若 $k\ge 2P$，显然无解。

令答案序列 $a$ 有且仅有 $a_1=0$，则只有前缀的 $\operatorname{mex}$ 才能产生贡献。

记取前 $P$ 个前缀 $\operatorname{mex}$ 所构成的序列为 $p$。

初始令 $p_i=i$，则 $S=\bigoplus_{i=1}^{P}p_i=P$。

我们的目标是使 $S=k$。

考虑将某一位 $j$ 改为 $1$ 所带来的影响：
- $S \gets S \oplus (j \oplus 1)$。

所有的 $(j \oplus 1)$ 构成的集合为 $\{1,2,3,4,\dots,P-1,P+1\}$。

问题转化为从该集合中选取若干个数，使得 $S$ 按位异或上这些数后等于 $k$。

这个问题是好做的，实现方法也比较多，不一一赘述。

由于 $\operatorname{mex}$ 的性质，我们需要将 $p$ 重新排序。

我们现在知道了最终序列的前 $P$ 个数的前缀 $\operatorname{mex}$，如何构造出序列 $a$？

对于最后的 $n-P$ 位：
- 若 $n$ 为偶数，全部填相同的数不会对 $S$ 造成影响。
- 若 $n$ 为奇数，在前文构造时构造 $k\oplus (P+1)$，并将 $p$ 的第 $P+1$ 位设为 $P+1$，之后套用为偶数的方法。

对于前面的 $P$ 位，只知道 $a_1=0$，以及它们的前缀 $\operatorname{mex}$ 值。

猜你想搜：[P15652 [省选联考 2026] 排列游戏](https://www.luogu.com.cn/problem/P15652)。

我们仅需长为 $P$ 的排列就能将前 $P$ 位构造出来。

具体来说，如果相邻两项 $i,i+1$ 的 $p_i$ 与 $p_{i+1}$ 不同，说明 $i+1$ 处必须填入 $p_i$。

将还没有填的数按照从小到大的顺序依次填入空位即可。

容易证明这样能满足条件。

## Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5;
int n,k,P=1,tot,cnt,sum;
int p[N],a[N],f[N];
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>k;

    if(!k){for(int i=1;i<=n;i++)cout<<"1 ";return 0;}
    if(n==2&&k==1)return cout<<"0 0",0;
    if(n==2&&k==2)return cout<<-1,0;

    while((P<<1)<=n)P<<=1;
    if(k>=P*2)return cout<<-1,0;

    if(n&1)k^=P+1;
    for(int i=1;i<=P;i++)p[i]=1,cnt++,tot++;
    for(int i=P;i>=1;i--)
        if((i^1^k)<k)k^=i^1,p[i]=i,cnt--;
    if(n&1)p[P+1]=P+1,tot++;

    sort(p+1,p+tot+1);
    if(k)p[1]=2,p[2]=3;
    sort(p+1,p+tot+1);

    cnt=0,a[0]=0,f[p[tot]]=1;
    for(int i=1;i<tot;i++)
        if(p[i]!=p[i+1])
            a[i+1]=p[i],f[p[i]]=1;
    for(int i=1;i<=tot;i++)
        if(!a[i]){
            while(f[cnt])cnt++;
            a[i]=cnt,f[cnt]=1;
        }

    for(int i=1;i<=min(n,tot);i++)cout<<a[i]<<" ";
    for(int i=tot+1;i<=n;i++)cout<<n<<" ";
}
```

## Extension

思考如何做字典序最小。

将序列转为方阵后如何做。

以及方阵下的字典序最小。
