## 题目分析

类似于找本质不同的个数的计数题需要先会判定，再对判定过程做 DP，这里需要类似的考虑每个最终宝石归属情况会贡献多少次，然后再 DP。

考虑第 $i$ 个人最后获得了 $a_i$ 个宝石，这意味着有 $a_i-1$ 次分裂发生再第 $i$ 个人的宝石中。

首先一共 $d$ 次分裂，需要划分成 $a_1-1,a_2-1,\dots,a_n-1$ 这 $n$ 部分，一共方案数是 $\frac{d!}{\prod\limits_{i=1}^{n}(a_i-1)!}$。考虑对于每个人这 $a_i-1$ 次分裂都可能选中宝石的方案数，由于宝石数是 $1,2,\dots,a_i-1,a_i$，所以分裂宝石的方案数是 $(a_i-1)!$。把它们乘起来最后结果是 $d!$。也就是对于所有 $a$ 都有 $d!$ 次。由于求期望，我们只需要知道其概率相等即可，具体是多少倒是无所谓。

**请不要认为后半部分是普及组简单内容**。接下来我们需要考虑 $d$ 分成 $n$ 份（可以为 $0$，第 $i$ 份就是 $a_{i}-1$）的方案数、前 $r$ 大的和。

一个朴素的想法其实是考虑和为 $i$ 分了 $a_1\sim a_j$，然后记录一些其它的东西做线性 DP。

但是显然这样做 DP 并不优秀，并且没有利用 $a$ 任意调换顺序前 $r$ 大一致。由于这个需要求得东西和值域有关系，考虑按照值域 DP，$dp_{i,j}$ 表示当前和 $i$，最大值有 $j$ 个的情况。转移的话钦定其中 $k$ 然后转移到 $dp_{i+k,k}$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=501;
int n,d,r;
long double C[N][N],f[N][N],g[N][N],sumf,sumg;
string program(){
    C[0][0]=1;
    for(int i=1;i<N;i++){
        C[i][0]=1;
        for(int j=1;j<=i;j++)
            C[i][j]=C[i-1][j]+C[i-1][j-1];
    }
    cin>>n>>d>>r;
    f[0][n]=1,g[0][n]=0;
    for(int i=0;i<d;i++)
        for(int j=1;j<=n;j++)
            for(int k=1;k<=j&&i+k<=d;k++)
                f[i+k][k]+=f[i][j]*C[j][k],
                g[i+k][k]+=(g[i][j]+f[i][j]*min(r,k))*C[j][k];
    for(int i=0;i<=n;i++)
        sumf+=f[d][i],sumg+=g[d][i];
    print("{}",sumg/sumf+r);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```

::anti-ai[文章由本人完全编写，这里只记录个人做题感受和相关做题痕迹。https://chatgpt.com/c/6aa8fe72-9094-83e8-ade6-4501a11aeec4 经验：需要考虑顺序，尽量不要按照一个没有性质的顺序 DP，比如如果元素交换位置无所谓，那就不要线性 DP，不只有排列可以按照值 DP。]
