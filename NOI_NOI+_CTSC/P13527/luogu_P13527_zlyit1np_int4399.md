题意：给你序列 $a_{1\sim n}$，求 $\max \prod\limits_{i=1}^n \lfloor \frac{a_i}{b_i}\rfloor$，满足 $ \prod\limits_{i=1}^n b_i\ge k,1\le b_i\le a_i$。

我们考虑最暴力的暴力，设 $f_{i,j}$ 表示枚举到 $a_i$，$\prod\limits_{k=1}^i a_k=j$ 的答案，转移枚举 $b_{i+1}$ 即可，复杂度 $O(nk^2)$。

我们考虑怎么优化，这样做连状态都是 $O(nk)$ 的，根本做不了，我们发现过程中很可能会乘爆 $k$，这样很浪费，我们设 $f_{i,j}$ 表示枚举到 $a_i$，要求后续 $\prod\limits_{k=i+1}^n b_k\ge j$ 的答案，那么最终答案就是 $f_{n,1}$。

这样做有什么好处？你考虑状态数，变成 $\lceil \frac k i\rceil$，这是 $O(\sqrt k)$ 的，这样我们转移时枚举 $b_i$，因为要转移的位置是 $f_{i+1,\lceil \frac {\lceil \frac k i\rceil}{b_i}\rceil} $ 的，这样转移是 $O(\sqrt{\lceil \frac k i\rceil})$ 的，而且对于相同的 $\lceil \frac {\lceil \frac k i\rceil}{b_i}\rceil$，你发现 $b_i$ 越小答案越大，所以整除分块时取左端点最优。

这样总复杂度是 $O(n\sum\limits_{j=1}^{\sqrt k }\sum\limits_{i=1}^j \sqrt{\lceil \frac j i\rceil})$ 的，我们写个程序算一下，差不多是 $10^7$ 级别的，可以通过。当然也可以参考杜教筛的复杂度。

注意精度，我的代码在 CF 上必须开 O2，还有就是注意边界，我这里是把上取整的 $1$ 都减掉了。

```
#include<bits/stdc++.h>
using namespace std;
const int N=105,B=7065,K=1e7+5;
int n,k,a[N],v[B],b,id[K];
double f[N][B];
int main(){
    cin>>n>>k;
    for(int i=1;i<=n;i++) cin>>a[i];
    if(k==1) return cout<<"1.000000000",0;
    for(int l=1,r;l<k;l=r+1) v[++b]=(k-1)/l,r=(k-1)/((k-1)/l),id[v[b]]=b;
    v[++b]=0,id[0]=b,f[0][1]=1;
    for(int i=1;i<=n;i++)for(int j=1;j<=b;j++)if(f[i-1][j]){
        for(int l=1,r;l<=v[j];l=r+1){
            r=v[j]/(v[j]/l);
            f[i][id[v[j]/r]]=max(f[i][id[v[j]/r]],(a[i]/l)*f[i-1][j]/a[i]);
        }f[i][b]=max(f[i][b],(a[i]/(v[j]+1))*f[i-1][j]/a[i]);
    }
    return printf("%.10lf",f[n][b]*k),0;
}
```
