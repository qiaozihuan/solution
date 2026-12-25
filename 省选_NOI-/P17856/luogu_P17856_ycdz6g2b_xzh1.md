## 题解

题目看成将奶龙划分为两个集合，从小到大决定将奶龙放到哪个集合中。容易想到赋值法，具体来说，对放入 Alice 的奶龙记为 $+1$，对放入 Bob 的奶龙记为 $-1$，记 $s_i$ 为前缀和，则对于一个放法满足能做到恰好赢 $k$ 局，当且仅当 $\forall 1\le i\le2n$，有 $-k\le s_i\le n-k$。

### 证明

记 $A_i$ 表示前 $i$ 个奶龙属于 Alice 的个数，$B_i$ 表示前 $i$ 个奶龙属于 Bob 的个数，则 $s_i=A_i-B_i$。两者的奶龙一一配对。

#### 充分条件。

对于某个 $i$，Bob 拥有的不大于 $i$ 的奶龙有 $B_i$ 个，Alice 有 $A_i$ 个。故 $B_i$ 个奶龙中至少 $B_i-A_i$ 个与 Alice 手上大于 $i$ 的奶龙配对。故 $k\ge \max_{i=1}^{2n}(B_i-A_i)=\max_{i=1}^{2n}-s_i$，即 $k\ge -\min_{i=1}^{2n}s_i$。

同理，Alice 中不大于 $i$ 的奶龙有 $A_i$ 个，它们不可能赢 Bob 中大于 $i$ 的奶龙共 $n-B_i$ 个，故最多赢 $(n-A_i)+(n-(n-B_i))=n-(A_i-B_i)=n-s_i$ 次，故 $k\le n-\max_{i=1}^{2n}s_i$。

证毕。

#### 必要条件

显然对于每个 $k$ 可以构造出极端条件的划分。

考虑对于某个匹配，交换 Alice 的任意两个奶龙，那么胜利次数变化量的绝对值不超过 $1$，则由连续性有两者一一对应。

证毕。

有了这个结论，我们将分奶龙的过程拍到平面直角坐标系上，变成从 $(0,0)$ 走到 $(n,n)$，奶龙给 Alice 的时候横坐标加一，给 Bob 的时候纵坐标加一，且不能越过直线 $y=x+k$ 和 $y=x-n+k$（可以在线上），然后算方案数。这里推法很像卡特兰数，即反射容斥。读者自推不难~其实是我懒~。

最后赢 $k$ 局的胜率为 $C_{2n}^{n}-C_{2n}^{k-1}-C_{2n}^{n+k+1}$，然后再除以总局数 $C_{2n}^{n}$ 即可。

## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=4e6+5,mod=998244353;int n,fac[N],inv[N],Inv;
int C(int a,int b){return fac[a]*inv[b]%mod*inv[a-b]%mod;}

int qpow(int a,int b,int res=1){
    for(;b;b>>=1,a=a*a%mod)
        if(b&1) res=res*a%mod;
    return res;
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> n,fac[0]=inv[0]=inv[1]=1;
    for(int i=1;i<=2*n;i++) fac[i]=fac[i-1]*i%mod;
    for(int i=2;i<=2*n;i++) inv[i]=mod-(mod/i)*inv[mod%i]%mod;
    for(int i=2;i<=2*n;i++) inv[i]=inv[i]*inv[i-1]%mod;
    Inv=qpow(C(2*n,n),mod-2);
    for(int i=0;i<=n;i++)
        cout << ((C(2*n,n)-C(2*n,n-i-1)-C(2*n,i-1))%mod*Inv%mod+mod)%mod <<"\n";
    return 0;
}
