[P5492 [PKUWC2018] 随机算法](https://www.luogu.com.cn/problem/P5492)

考场降智了。

这里说明以下：选 $x$ 是指进行了检查 $x\cup S$ 操作，淘汰是指其检查结果不属于独立集。

## 30pts

即对于 $n\le13$，可以直接 $O(n3^n)$ 状压，状态为 $0$ 表示当前点没选，$1$ 表示当前点选了且在独立集，$2$ 表示当前点选了但被淘汰，具体 $O(n)$ 转移，没了。

## 100pts

考虑优化，发现在转移的时候只有状态 $0,1$ 是有实际作用的，状态 $2$ 只不过是为了区分，就算把 $2$ 设成 $0$ 再去选独立集也会被淘汰。这启发我们直接舍去 $2$ 这个状态，新增一维 $j$ 表示有 $j$ 个数被淘汰，发现是可以转移的，且十分好转移。

直接**正推**转移，设状态 $f_{i,j}$ 表示选出独立集为 $i$ 且淘汰了 $j$ 个的方案数。设 $a_i$ 是与 $i$ 相邻点的集合。

如果有 `!(i>>k&1)&&!(a[k]&i)`，则

$$f_{i\cup2^k,j}\gets f_{i\cup2^k,j}+f_{i,j}$$

而枚举到一个独立集 $i$ 时，要转移一下淘汰的方案，即

```cpp
for(int k=y;k;k--)//y是(a[j]&i)!=0的个数
    for(int j=0;j<k;j++)f[i][k]=(f[i][k]+1ll*f[i][j]*A(y-j,k-j)%mod)%mod;
```

注意是从大到小循环，原因类似 01 背包。

最后是完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=21,mod=998244353;
int n,m,a[N],f[1<<N][N],sum[N],pr[N],mx,ans;
int pow_(int x,int y){
    int s=1;
    while(y){
        if(y&1)s=1ll*s*x%mod;
        x=1ll*x*x%mod;
        y>>=1;
    }
    return s;
}
int A(int x,int y){
    return x<y?0:1ll*sum[x]*pr[x-y]%mod;
}
int main(){
    cin>>n>>m;
    for(int i=0;i<m;i++){
        int x,y;
        cin>>x>>y;
        x--;
        y--;
        a[x]|=(1<<y);
        a[y]|=(1<<x);
    }
    sum[0]=1;
    for(int i=1;i<=n;i++)sum[i]=1ll*sum[i-1]*i%mod;
    pr[n]=pow_(sum[n],mod-2);
    for(int i=n;i;i--)pr[i-1]=1ll*pr[i]*i%mod;
    f[0][0]=1;
    for(int i=0;i<(1<<n);i++){
        int y=0;
        bool fg=1;
        for(int j=0;j<n;j++)
            if(i>>j&1)fg&=((a[j]&i)==0);
            else y+=((a[j]&i)!=0);
        if(!fg)continue;
        mx=max(mx,__builtin_popcount(i));
        for(int k=y;k;k--)
            for(int j=0;j<k;j++)f[i][k]=(f[i][k]+1ll*f[i][j]*A(y-j,k-j)%mod)%mod;
        for(int j=0;j<=y;j++)
            for(int k=0;k<n;k++)
                if(!(i>>k&1)&&!(a[k]&i))(f[i|(1<<k)][j]+=f[i][j])%=mod;
    }
    for(int i=0;i<(1<<n);i++)
        if(__builtin_popcount(i)==mx)ans=(ans+f[i][n-mx])%mod;
    cout<<1ll*ans*pr[n]%mod;
    return 0;
}
```
