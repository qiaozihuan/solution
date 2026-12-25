首先有结论 $a\oplus b+b\oplus c \geq a\oplus c$，所以如果要改一个数一定会改成他旁边两个中的一个，这样显然最优，并且相当于花 $C$ 的代价把这个数删掉。为了方便处理，把开头和结尾加上一个 $0$。

考虑先把所有数删掉，然后变成一个加数的过程，加一个数有 $-C$ 的代价。这个东西容易 dp。定义 $dp1_i$ 表示最后一个数为 $a_i$ 时的最小代价。转移显然是

$$dp1_i=\min_{j=0}^{j<i} dp1_j+(a_i\oplus a_j)-C$$

考虑如何优化。异或操作可以把位拆开来算，所以先把每个 $a_i$ 拆成 $b_i$ 和 $c_i$ 表示二进制下低 $9$ 位和高 $9$ 位。定义 $dp2_{i,j}$ 表示 $c_k=j$ 时最小的 $dp1_k+(b_k\oplus i)$。在转移 $dp1_i$ 时，转移代价为

$$\min_{j=0}^{j<2^9} dp2_{b_i,j}+(j\oplus c_i)\times 2^9$$

在转移完 $dp1$ 之后再按照定义更新一下 $dp2$。答案显然为 $dp1_{n}+C\times (n-1)$。这里的 $n$ 是加了首位两个 $0$ 之后的长度。

:::success[代码]
```cpp
#include <iostream>
#include <cstring>
using namespace std;

typedef long long LL;

LL T,n,m;
LL a[100010];
LL b[100010];
LL c[100010];
LL dp1[100010];
LL dp2[520][520];

void update(LL id){
    for(LL i=0;i<512;i++){
        dp2[i][c[id]]=min(dp2[i][c[id]],dp1[id]+(i^b[id]));
    }
}

LL query(LL id){
    LL ans=1e18;
    for(LL i=0;i<512;i++){
        ans=min(ans,dp2[b[id]][i]+(i^c[id])*512);
    }
    return ans-m;
}

int main(){
    cin>>T;
    while(T--){
        memset(dp2,0x3f,sizeof(dp2));
        cin>>n>>m;
        for(LL i=1;i<=n;i++){
            cin>>a[i];
            b[i]=a[i]&0b111111111;
            c[i]=a[i]>>9;
        }
        a[n+1]=b[n+1]=c[n+1]=0;
        dp1[0]=0;
        update(0);
        for(LL i=1;i<=n+1;i++){
            dp1[i]=query(i);
            update(i);
        }
        cout<<dp1[n+1]+m*(n+1)<<'\n';
    }
    return 0;
}
```
:::
