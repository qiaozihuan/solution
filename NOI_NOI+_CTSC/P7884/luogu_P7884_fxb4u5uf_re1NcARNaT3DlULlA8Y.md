这是一篇 Meissel-Lehmer 题解。

首先，对于一个数 $x$，必须满足四种情况中的一种：
* $x=1$。
* $x$ 为质数。
* $x$ 为 $[2,n^{\frac{1}{3}}]$ 内的一个质数的倍数。
* $x$ 为 $(n^{\frac{1}{3}},n^{\frac{1}{2}}]$ 之间的两个质数的乘积。

其中第二种是我们要求的答案，于是考虑筛掉其它三种。

-------

对于一三种情况，我们考虑经典 dp（min25 筛的前半部分）：

我们设 $g(n,k)$ 为前 $n$ 个数筛掉 $1$ 以及前 $k$ 个质数的倍数（不筛去质数本身），剩下的数的个数。

边界为：$g(n,0)=n-1$。

递归公式有：$g(n,k)=g(n,k-1)-g(\lfloor\frac{n}{p_k}\rfloor,k-1)+g(p_{k-1},k-1)$。

其中 $g(p_{k-1},k-1)$ 即为 $\pi(p_{k-1})$。

我们预处理一部分 $k$ 比较小的部分，剩下部分暴力递归。

-------

接下来考虑 dp 筛去第四种情况。

我们对于 $x\le n^{\frac{1}{2}}$ 直接预处理，筛出对应的 $\pi(x)$。

对于更大的部分，有：

$\pi(n)=g(n,\pi({n^{\frac{1}{3}}}))-\sum\limits_{p\in(n^{\frac{1}{3}},n^{\frac{1}{2}}]}(\pi(\dfrac{n}{p})-\pi(p)+1)$。

式子中的 $\pi(\dfrac{n}{p})$ 在 $[n^{\frac{1}{2}},n^{\frac{2}{3}})$ 范围内，但在之前并未预处理这部分，此时递归计算即可。

------

关于时间复杂度：

Meissel-Lehmer 算法的时间复杂度最优可以做到 $O(\dfrac{n^{\frac{2}{3}}}{\log^2n})$，具体取决于代码的实现优化。但因为这道题的空间限制并不充足，且 $n$ 并没有达到更适合该算法的大小，过分优化反而会导致常数增大从而无法通过本题，但总体来说，无论代码实现优化如何，因为 Meissel 提出的初始算法时间复杂度为 $O(n^{\frac{2}{3}})$，基本可以放心使用。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e7;
int pri[10000010],cntpri;bool flg[10000010];
int pi[10000010],g[1800010][60];
long long n,ans;
int limn,limk,cntw;
unordered_map<long long,long long>lpi,lg;
void init(){
    pri[0]=1;
    int sum=0;
    for(int i=2;i<=N;i++){
        if(!flg[i]){
            pri[++cntpri]=i;
            ++sum;
            if(1ll*i*i<=n/i)++cntw;
        }
        pi[i]=sum;
        for(int j=1;j<=cntpri&&pri[j]*i<=N;j++){
            flg[pri[j]*i]=1;
            if(i%pri[j]==0)break;
        }
    }
}
long long getg(long long x,long long k){
    if(x==0)return 0;
    if(k==0)return x-1;
    if(1ll*pri[k]*pri[k]>x){
        if(x<=N)return pi[x];
        k=pi[(int)sqrtl(x)];
    }
    if(x<=limn&&k<=limk)return g[x][k];
    return getg(x,k-1)-getg(x/pri[k],k-1)+pi[pri[k-1]];
}
long long getpi(long long x){
    if(x<=N)return pi[x];
    long long ans=getg(x,cntw);
    for(int i=cntw+1;i<=cntpri&&1ll*pri[i]*pri[i]<=x;i++)
        ans-=getpi(x/pri[i])-getpi(pri[i])+1;
    return ans;
}
int main(){
    cin>>n;
    init();
    limn=min(n,(long long)1.8e6);
    limk=min(cntw,59);
    for(int i=1;i<=limn;i++){
        g[i][0]=i-1;
        for(int j=1;j<=limk;j++){
            if(1ll*pri[j]*pri[j]<=i)g[i][j]=g[i][j-1]-g[i/pri[j]][j-1]+pi[pri[j-1]];
            else g[i][j]=g[i][j-1];
        }
    }
    cout<<getpi(n)<<'\n';
    return 0;
}
```
