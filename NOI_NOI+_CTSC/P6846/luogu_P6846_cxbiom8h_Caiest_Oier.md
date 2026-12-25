# [P6846](https://www.luogu.com.cn/problem/P6846)    

首先，对于一个 DAG，将所有边反转能得到另一个 DAG，所以可以将 DAG 之间建立对应关系，最终答案就是 DAG 数 $\times \frac{m}{2}$。          

对于求 DAG 数，考虑 DP，令 $dp_S$ 表示将 $S$ 的导出子图定为 DAG 的方案数。考虑枚举按拓扑序，最外面一层的集合，则 $dp_S=\sum_{T\subseteq S}check(T)dp_{S-T}$，$check(T)$ 表示 $T$ 是否为独立集。    

发现这样会算重，原因在于我们没有钦定在剩下的 $S-T$ 中不能再剥离出与 $T$ 没有连边的独立集作为同一层的点。于是为其加上一个容斥系数。考虑将其拓扑序第一层的点全部去掉后，点集为 $X$，则对于每个 $dp_X$，都只应贡献一次。其贡献的计算式为 $\sum_{T\subseteq (S-X)}check(T)\times v_{|T|}=1$，当 $check(S-X)=0$ 的时候，按原来的算法就是对的，贡献为 0，否则 $check(T)$ 必定等于 1，于是贡献可以变为 $\sum_{T\subseteq (S-X)}\times v_{|T|}=\sum_{i=1}^{|S-X|}{C^{i}_{|S-X|}v_i}=1$，令 $v_i=(-1)^{i+1}$ 即可。      

于是最后的式子就是： 

$$dp_S=\sum_{T\subseteq S}check(T)dp_{S-T}(-1)^{|T|+1}$$     

用子集卷积可以做到 $O(2^n\times n^2)$，不过 $O(3^n)$ 也可以过。

代码：    

```cpp
#include<bits/stdc++.h>
#define int long long
#define MOD 998244353
using namespace std;
int n,m,G[23],dp[(1<<19)],f[(1<<19)],lg[1000003],cnt[1000003],k1,k2,k3,k4,k5,k6,k7,k8,k9;
int lowbit(int X){return (X&(-X));}
signed main(){
    ios::sync_with_stdio(false);
    for(int i=1;i<=1000000;i++)cnt[i]=cnt[i-lowbit(i)]+1;
    for(int i=2;i<=1000000;i++)lg[i]=lg[i>>1]+1;
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        cin>>k1>>k2;
        G[k1]|=(1<<(k2-1));
        G[k2]|=(1<<(k1-1));
    }
    f[0]=1;
    for(int i=1;i<(1<<n);i++){
        f[i]=f[i-lowbit(i)];
        if((G[lg[lowbit(i)]+1]&(i-lowbit(i)))!=0)f[i]=0;
    }
    dp[0]=1;
    for(int i=1;i<(1<<n);i++){
        for(int j=i;j;j=((j-1)&i)){
            if(f[j]==0)continue;
            if(cnt[j]%2==1)dp[i]=(dp[i]+dp[i-j])%MOD;
            else dp[i]=(dp[i]-dp[i-j])%MOD;
        }
    }
    k1=(dp[(1<<n)-1]*m%MOD)*((MOD+1)/2)%MOD;
    k1+=MOD;
    k1%=MOD;
    cout<<k1;
    return 0;
}
```
