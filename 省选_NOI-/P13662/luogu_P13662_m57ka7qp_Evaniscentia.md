[题目传送门](https://www.luogu.com.cn/problem/P13662)。

## 思路

不妨对于每个 $i$ 计算出有多少 $q$ 满足 $\mathrm{mex}\ge i$ 的数量 $f_i$，那么答案就是 $\sum f_i$，由于是排列，因此对于每个 $i$，我们求出长度最小使得 $\mathrm{mex}_{j\in [l,r]}q_j\ge i$ 的区间 $[l,r]$，那么它的贡献就是 $l\times (n-r+1)$。

我们可以从 $a,b$ 序列中推断出 $q$ 一些位置的值，对于数 $i$，如果我们无法从 $a,b$ 序列中推断出它的具体位置，假设 $f_{i-1}$ 对应的区间为 $[l,r]$，那么一定有 $pos_i\in[l,r]$（$pos_i$ 是 $i$ 的位置），也就是说这个数是无法拓展区间的。

根据上面的过程，我们可以得出每个合法排列 $q$ 的贡献是一定的，那么我们只需求出 $q$ 的数量以及 $q$ 对应的权值即可。

时间复杂度 $\mathcal O(n)$。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn=3e5+7;
const int Mod=998244353;
int T;
int n;
int a[Maxn],b[Maxn],val[Maxn];

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);

    cin>>T;
    while(T--){
        cin>>n;
        for(int i=0;i<=n;i++) val[i]=0;
        a[0]=-1,b[n+1]=-1;
        for(int i=1;i<=n;i++){
            cin>>a[i]; 
            if(a[i]!=a[i-1]) val[a[i]]=i;
        }
        bool tag=1;
        for(int i=1;i<=n;i++) cin>>b[i];
        for(int i=n;i;i--) if(b[i]!=b[i+1]) val[b[i]]=i;
        int l=0,r=n+1;
        ll ans=0,f=1;
        for(int i=0;i<n;i++){
            if(val[i]){
                if(i==0) l=r=val[i];
                else l=min(l,val[i]),r=max(r,val[i]);
            }
            else f=f*(r-l+1-i)%Mod;
            ans=(ans+1ll*l*(n-r+1))%Mod;
        }
        printf("%lld\n",ans*f%Mod);
    }

    return 0;
}
```
