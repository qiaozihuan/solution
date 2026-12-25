首先根据裴蜀定理，在已知 $a,b$ 且 $x,y$ 任意的情况下， $ax+by$ 的最小正整数值为 $\gcd(a,b)$。所以在模 $P$ 意义下，$kx$ 的值为 $\gcd(x,P)$ 的倍数（$x$ 为定值，$k\ge 0$）。

首先将 $V_i$ 改为 $\gcd(V_i,P)$，即可以表示的最小整数，我们发现 $V_i$ 不同的情况最多只有 $\sqrt{P}$ 个（在该数据范围下最多只有 1344 个而已）。

设 $f_{i,j}$ 表示考虑了前 $i$ 个因数，当前可以表示的最小整数为 $V_j$ 的方案数，根据裴蜀定理转移即可。dp 的时间复杂度为 $O(d(P)^2\log P)$。

统计答案时，仍然将 $q$ 改为 $\gcd(q,P)$，则答案为 $\sum_{V_j|q} f_{d(P),j}$，这个可以预处理，$O(\log P)$ 查询（$\gcd$ 的时间复杂度）。

```cpp
// qwq
#include <bits/stdc++.h>
#define RG register
#define R RG int
#define inl inline
using namespace std;
using ll=long long;
constexpr int N=1e6+1;
constexpr ll mo=1e9+7;
int gcd(R x,R y){return !y?x:gcd(y,x%y);}
unordered_map<int,int>Map;
ll f[3000][3000];
int n,q,P,a[N],c[N],m;
ll ksm(ll x,ll y){
    ll cur=1;
    for(;y;y>>=1,x=x*x%mo)
        if(y&1)cur=cur*x%mo;
    return cur;
}
int main(){
    cin>>n>>q>>P;
    for(R i=1;i*i<=P;i++)if(P%i==0)
        c[++m]=i,(i*i!=P)&&(c[++m]=P/i);
    sort(c+1,c+m+1);m=unique(c+1,c+m+1)-c-1;
    for(R i=1;i<=m;i++)Map[c[i]]=i;
    for(R i=1,x;i<=n;i++)cin>>x,a[Map[gcd(x,P)]]++;
    f[0][Map[P]]=1;
    for(R i=1;i<=m;i++){
        memcpy(f[i],f[i-1],sizeof f[i-1]);
        if(a[i])for(R j=1;j<=m;j++){
            int nx=Map[gcd(c[j],c[i])];
            (f[i][nx]+=f[i-1][j]*(ksm(2,a[i])-1))%=mo;
            f[i][nx]=(f[i][nx]%mo+mo)%mo;
        }
    }
    for(R i=m;i;i--)
        for(R j=i+1;j<=m;j++)
            if(c[j]%c[i]==0)
                (f[m][j]+=f[m][i])%=mo;
    while(q--){
        R x;cin>>x;
        cout<<f[m][Map[gcd(x,P)]]<<'\n';
    }
    return 0;
}
```
