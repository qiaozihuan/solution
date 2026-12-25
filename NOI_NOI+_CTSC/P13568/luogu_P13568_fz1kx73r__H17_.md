## 题目分析

根据 $\varphi$ 是积性函数，同时又由于 $\varphi(p^k)=p^{k}\times\frac{p-1}{p}$，考虑把 $a$ 按照质因数分解了。

一种暴力做法是直接状压 DP 表示质数集合 $S$ 出现过的权值和（权值没有乘上 $\frac{p-1}{p}$ 的系数）。但是这显然不太能通过这道题，不过使用经典的根号分治套路：小于 $\sqrt{3000}$ 的质数一共 $16$ 个，剩下的质因子不会出现多次。因此考虑状压这 $16$ 个是否出现过，剩下的考虑把这些数按照剩余的那个大质数分组，对于每一组可以正常转移或者直接全部跳过。

令 $t=\pi(\lfloor\sqrt{V}\rfloor)$，时间复杂度 $O(2^{t}(n+t)+V)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=2001,V=3001,p=998244353,pr[]={2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53};
int n,inv[V],g[1<<16],f[1<<16],ans;
array<int,3>a[N];
vector<array<int,3> >buc[V];
string program(){
    inv[1]=1;
    for(int i=2;i<V;i++)
        (inv[i]=-(p/i)*inv[p%i])%=p;;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i][0];
        a[i][2]=a[i][0];
        for(int j=0;j<16;j++){
            if(a[i][2]%pr[j]==0)
                a[i][1]+=(1<<j);
            while(a[i][2]%pr[j]==0)
                a[i][2]/=pr[j];
        }
        buc[a[i][2]].push_back(a[i]);
    }
    f[0]=1;
    for(int i=1;i<V;i++){
        if(buc[i].empty())
            continue;
        memcpy(g,f,sizeof(g));
        for(auto[val,nmsk,bp]:buc[i])
            for(int msk=(1<<16)-1;msk>=0;msk--)
                (g[msk|nmsk]+=g[msk]*val)%=p;
        for(int msk=0;msk<(1<<16);msk++)
            (g[msk]-=f[msk])%=p;
        for(int msk=0;msk<(1<<16);msk++)
            (f[msk]+=g[msk]*(i==1?1:(i-1)*inv[i]%p))%=p;
    }
    for(int msk=0,mul;msk<(1<<16);msk++){
        mul=1;
        for(int i=0;i<16;i++)
            if((msk>>i)&1)
                (mul*=(pr[i]-1)*inv[pr[i]]%p)%=p;
        (ans+=f[msk]*mul)%=p;
    }
    print("{}",(ans%p+p)%p);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
