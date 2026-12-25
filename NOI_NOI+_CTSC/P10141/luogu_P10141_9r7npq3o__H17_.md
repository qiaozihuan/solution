## 题目分析

由于只能相邻的合并，所以最后一步一定是 $[1,x]+[x+1,n]$ 合并而来。再继续往前拆可以拆分成好多个区间拼起来的形式。而初始时 $[1,1]+[2,2]+\dots+[n,n]$。

其实一种非常朴素的 DP 就出现了 $[l,r]$ 区间拼合成 $x$ 的概率，带上转移时间复杂度 $O(n^4)$。

后来不容易发现可以优化状态为：最终合成细胞编号再 $[l,r]$ 的概率。为什么这个状态正确？你最后 $[l,r]$ 这个区间一定时由 $[l,k],[k+1,r]$ 合起来组成的，直接从 $[l,r]\to[l,k],[l,r]\to[k+1,r]$ 转移即可。

方程的话是 $f_{i,k}\gets f_{i,j}\times\frac{1}{j-i}\times[(\sum\limits_{t=i}^{k}a_t)>(\sum\limits_{t=k+1}^{j}a_t)]$ 和 $f_{k+1,j}\gets f_{i,j}\times\frac{1}{j-i}\times[(\sum\limits_{t=i}^{k}a_t)\le(\sum\limits_{t=k+1}^{j}a_t)]$（这个是从长区间转移到短区间，初始状态是 $f_{1,n}=1$）。时间复杂度 $O(n^3)$。

我们考虑直接存储 $f_{i,j}\times\frac{1}{j-i}$（$i=j$ 时不变），也就是下文 $f_{i,j}$ 表示的含义与上文不同。同时这个转移就是一个区间和的形式，肯定是 $f_{i,j}=\sum f_{i,k}+\sum f_{k,j}$。

考虑这个 $k$ 的范围其实可以双指针，但是问题变成了需要设计一个新的适合双指针的转移顺序，而不是按照区间长度来。考虑固定 $i$ 按照 $1\to n$，$j$ 从 $n\to i$ 的顺序来转移。这样每个区间 $[i,j]$ 显然 $i$ 更小的转移过了，同时 $j$ 是倒序的所以 $j$ 更大的也转移过了。同时这个顺序就很适合双指针，因为这样固定端点 $i$ 之后转移的 $k$ 就具有单调性了，前缀和优化即可。

时间复杂度降到 $O(n^2)$。

## 代码

::anti-ai[本文完全由自己编写，这里只是记录一些做题过程。一开始读错题了，没看见相邻，然后虚空思考很久。后面看题解不对劲，发现了问题所在，所以 $O(n^4)\to O(n^3)$ 是怎么想出来的我并不太清楚。后来问了问 AI https://chatgpt.com/c/6ab2378d-f6cc-83e8-bb68-c19573ce9a0f 发现确实时我因为不得不不小心看题解之后就没仔细思考 $O(n^4)$ 导致的。显然最后一维用处不是很大，因为其实转移关心的只是左右区间哪个更优秀，所以转移的时候其实不需要知道这个数具体是什么，只需要知道这个数时 $[l,r]$ 之中的一个数即可。]

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=5001,p=1e9+7;
int n,a[N],sum[N],inv[N],f[N][N],s[N][N];
string program(){
    inv[1]=1;
    for(int i=2;i<N;i++)
        (inv[i]=-(p/i)*inv[p%i])%=p;
    inv[0]=1;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        sum[i]=sum[i-1]+a[i];
    }
    f[1][n]=inv[n-1];
    for(int i=1;i<=n;i++){
        for(int j=i,k=i;j<=n;j++){//[i,j]<-[k,j] s_j-s_{i-1}>=s_{i-1}-s_{k-1}
            while(k>1&&sum[j]-sum[i-1]>=sum[i-1]-sum[k-2])
                k--;
            (f[i][j]+=(s[i-1][j]-s[k-1][j])*inv[j-i])%=p;
        }
        for(int j=n-1,k=n,cursum=f[i][n];j>=i;j--){//[i,j]<-[i,k] k>j s_j-s_{i-1}>s_k-s_j
            while(k>j&&sum[k]-sum[j]>=sum[j]-sum[i-1])
                (cursum-=f[i][k--])%=p;
            (f[i][j]+=cursum*inv[j-i])%=p,(cursum+=f[i][j])%=p;
        }
        for(int j=i;j<=n;j++)
            (s[i][j]=s[i-1][j]+f[i][j])%=p;
    }
    for(int i=1;i<=n;i++)
        println("{}",(f[i][i]+p)%p);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
