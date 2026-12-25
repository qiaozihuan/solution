如果只考虑“向左跳”和“跳到因子”这两种情况，是一个非常简单的题。加入“向右跳”后，原本的直接使用 dp 算法会导致出现后效性，那么我们希望把这种情况归到前两种情况之一之中。

如图，把“跳到因子”操作跳之前的数叫做 $i$，把“跳到因子”操作跳之后的数（$i$ 的因子）叫做 $z$。

![](https://cdn.luogu.com.cn/upload/image_hosting/wzoag7cm.png)

注意到，**连续的“向右跳”操作只有可能发生在“跳到因子”操作后面**（如果是“向左跳”再“向右跳”，就违背题意：每个点只能到达一次），**且从 $z$ “向右跳”最多到达 $i$ 的前面一个数。**

![](https://cdn.luogu.com.cn/upload/image_hosting/mhnrt4xh.png)

**所以，把“跳到因子”和“连续向右跳”连在一起，当作一个操作。** 即 $i$ “跳到因子”操作后到 $z$ ，马上遍历所有“连续向右跳”跳到的位置（范围为 $[z,z+m]$，有 $z+m=i-1$），把贡献一并给到 $i$ 那里。

![](https://cdn.luogu.com.cn/upload/image_hosting/pbmi4bmq.png)

此时就有一个问题：$z$ “连续向右跳”跳到的位置可能与前面操作矛盾，或者 $z$ “连续向右跳”跳到的位置 $z'$ 的下一跳（向左跳）可能落到大于等于 $z$ 的数，都会导致结果出错 **（即有后效性）** 。**所以就新设 dp 的第二列对其有所约束：**

![](https://cdn.luogu.com.cn/upload/image_hosting/ka410744.png)

**设 $f(i,j)$ 为：当前是 $i$ 位置，且下一操作跳的位置在 $[1,j]$ 范围内的方案数 $(j<i)$。**（这里的**操作**有二：“跳到因子”和“连续向右跳”的合并操作、“向左跳”操作）**下面把 dp 的第二列 $j$ 称作约束范围**。

那么，前面提到的从 $z$ “连续向右跳”能到范围应该改为 $[z,j]$。答案取 $f(n,n-1)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/adzzg2u5.png)

那么便有以下 dp 式子：

$$
f(i,j) \gets f(i,j)+f(i-1,j-1)\text{，当 }i=j+1
$$
$$
f(i,j) \gets f(i,j)+\sum_{z|i}^{}\sum_{k=z}^{j}f(k,z-1)
$$

解释：

第一个式子：当 $i=j+1$ 时，才有 $i$ “向左跳”的机会。

第二个式子：考虑“跳到因子”操作，对于 $z$ 来说，“连续向右跳”**能**跳到的位置才有贡献（范围为 $[z,j]$）。约束范围取 $[1,z-1]$，保证下一跳落到的数小于 $z$。

以上方法时间复杂度为 $O(n^3 \log n)$。

优化比较简单，**使用前缀和优化。** 具体地，枚举位置范围 $[z,j]$ 的值时，即 $f(k,z-1)$ 时，有枚举的约束范围 $z-1$ 不变，**且其枚举的约束范围一定比原约束范围小**（即 $z-1<j$）。那么，就可以在先前循环提前处理好前缀和（边循环边处理即可），到要用时直接调用。

优化后时间复杂度为 $O(n^2 \log n)$。


```cpp
#include<bits/stdc++.h>

#define N 5010

using namespace std;

int n,mod,dp[N][N],qianz[N][N];//dp[i][j]表示在第i位置，上一步在(1-j)范围内的方案数，qianz是前缀和数组

int yinzi[N][N];

int main()
{
    cin>>n>>mod;

    //预先处理因子
    for(int i=1;i<=n;++i)
    {
        for(int j=2;j<i;++j)//因子1不处理，下面直接赋值
        {
            if(i%j==0)
            {
                yinzi[i][++yinzi[i][0]]=j;
            }
        }
    }
    //这里调换了循环的位置，目的是外部循环约束范围，使前缀和数组顺次处理
    for(int j=0;j<=n;++j)
    {
        for(int i=j+1;i<=n;++i)//这里从j+1开始，优化一部分时间
        {
            dp[i][j]=1;//直接赋值
            if(i-1==j)
            {
                dp[i][j]+=dp[i-1][j-1];
                if(dp[i][j]>=mod) dp[i][j]-=mod;//取模优化
            }
            for(int cnt=1;cnt<=yinzi[i][0];++cnt)
            {
                int yz=yinzi[i][cnt];
                int val=qianz[j][yz-1]-qianz[yz-1][yz-1];
                if(val<0) val+=mod;
                dp[i][j]+=val;
                if(dp[i][j]>=mod) dp[i][j]-=mod;
            }
            qianz[i][j]=qianz[i-1][j]+dp[i][j];
            if(qianz[i][j]>=mod) qianz[i][j]-=mod;
        }
    }
    cout<<dp[n][n-1];
    return 0;
}

```

总的来说，这道题不算很难。就是有一点卡常，$O(n^2 \log n)$ 的时间复杂度需要常数优化。
