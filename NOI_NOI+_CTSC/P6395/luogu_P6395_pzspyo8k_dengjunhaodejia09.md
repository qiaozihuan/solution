首先做这道题时，显然，设 $f_{i}$ 表示从选了多少个到最后期望要多少步。

显然可以列出转移方程式，其他题解已有，就不赘述了。

那么发现要 $f_{i+1}$ ，怎么办。

移项，让 $f_{i+1}$ 自己在一边就行了。

但这样我们不知道 $f_{0}$ 要二维记录数量不方便。

那么直接记录差分数组，因为 $f_{0}-f_{1}$ 一定等于一，那么 $chaifen_{0}$ 已知，通过上面的式子推出转移即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
int b[10005],f[10005],jc[10005],ni[10005],sumb[100005],mi1[100005],mi2[100005];
int kuai_mi(int x,int y){
    int ans=1;
    while(y){
        if(y&1){
            ans*=x;
            ans%=mod;
        }
        x*=x;
        x%=mod;
        y>>=1;
    }
    return ans;
}
int C(int x,int y){
    return jc[x]*ni[y]%mod*ni[x-y]%mod;
}
int qian(int x){
    if(x<0){
        return 0;
    }
    return sumb[x];
}
signed main(){
    int n,A,B;
    cin>>n>>A>>B;
    int p=A*kuai_mi(B,mod-2)%mod;
    jc[0]=1;
    ni[0]=1;
    mi1[0]=1;
    mi2[0]=1;
    for(int i=1;i<=n;i++){
        mi1[i]=mi1[i-1]*p%mod;
        mi2[i]=mi2[i-1]*(1-p)%mod;
        jc[i]=jc[i-1]*i%mod;
        ni[i]=kuai_mi(jc[i],mod-2);
    }
    b[0]=-1;
    sumb[0]=-1;
    int ni_n=kuai_mi(n,mod-2);
    for(int i=1;i<n;i++){
        b[i]=sumb[i-1]-1;
        sumb[i]=sumb[i-1];
        for(int j=0;j<=i;j++){
            b[i]-=C(i,j)*mi2[j]%mod*mi1[i-j]%mod*(j*ni_n%mod*qian(j-1)%mod+(n-j)*ni_n%mod*qian(j)%mod);
            b[i]%=mod;
        }
        b[i]*=kuai_mi(mi2[i]*(n-i)%mod*ni_n%mod,mod-2);
        b[i]%=mod;
        sumb[i]+=b[i];
        sumb[i]%=mod;
    }
    cout<<(-sumb[n-1]+mod)%mod;
    return 0;
}
```
