我声称这是卡常题，但是纯粹是我写炸了。

如果所有数字都不相同，那么期望是 $n!$ 的。如果有相同的数字，那么相同数字之间的顺序可以变化，则期望为 $\displaystyle\frac{n!}{\prod_{i=1}^{V}cnt_i!}$，其中 $cnt_i$ 是数字 $i$ 的数量。

接下来我们考虑新增部分的数字。由于添加数字 $i$ 相当于给答案乘一个 $cnt_i+1$，所以我们要先选择 $cnt_i$ 较小的 $i$。

于是我们从小到大枚举一下 $cnt_i$，但是这样最多可能枚举 $m$ 次，显然不对。考虑如果枚举到没有任何 $cnt_i$ 大于目前枚举的 $cnt$，那么所有的 $cnt_i$ 在添加目前的数字之后一定相等，可以直接计算，期望会乘上 $\displaystyle\frac{j!}{((j+\lfloor\frac{m}{r-l+1}\rfloor)!)^{r-l+1}\cdot(j+\lfloor\frac{m}{r-l+1}\rfloor+1)^{m \bmod (r-l+1)}}$，其中 $j$ 是当前枚举的 $cnt$。

于是就结束了，时间复杂度是 $O(m+n \log n)$。

下为代码：

::::info[代码]
```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
#include<unordered_map>
#include<map>
#define int long long
using namespace std;
const int mod=998244353;
int t,n,m,l,r,a[200005];
signed fac[10200005],invfac[10200005],cnt[10200005];
#define gc getchar
#define pc putchar
inline void read(int &x){int ret=0,f=0;char ch=gc();while(!isdigit(ch)){if(ch=='-')f=1;ch=gc();}while(isdigit(ch)){ret=(ret<<1)+(ret<<3)+(ch^48);ch=gc();}x=(f?-ret:ret);}
inline void write(int x){if(x<0)pc('-'),x=-x;if(x>9)write(x/10);pc(x%10+48);}
inline void writeln(int x){write(x),pc('\n');}
inline int f_pow(long long a,long long b){
    long long res=1;
    while(b>0){
        if(b&1) res*=a,res%=mod;
        a*=a,a%=mod;b>>=1;
    }
    return res;
}
signed main(){
    freopen("sort.in","r",stdin);
    freopen("sort.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);
    read(t);
    fac[0]=1;for(int i=1;i<=10200000;i++) fac[i]=1ll*fac[i-1]*i%mod;
    invfac[10200000]=f_pow(fac[10200000],mod-2);
    for(int i=10199999;i>=0;i--) invfac[i]=1ll*invfac[i+1]*(i+1)%mod;
    while(t--){
        read(n);read(m);read(l);read(r);
        long long ans=fac[n+m];
        for(int i=1;i<=n+1;i++) cnt[i]=0;
        cnt[0]=r-l+1;
        unordered_map<long long, signed> mp;
        mp.reserve(n*2);
        for(int i=1;i<=n;i++){
            read(a[i]),mp[a[i]]++;
            ans*=1ll*invfac[mp[a[i]]]*fac[mp[a[i]]-1]%mod,ans%=mod;
            if(a[i]>=l&&a[i]<=r) cnt[mp[a[i]]]++;
        }
        for(int i=0;i<=n;i++){
            if(cnt[i+1]==0){
                ans*=f_pow(1ll*invfac[i+m/cnt[0]]*fac[i]%mod,cnt[0]);ans%=mod;
                ans*=f_pow(i+m/cnt[0]+1,1ll*(mod-2)*(m%cnt[0])%(mod-1));ans%=mod;
                break;
            }
            if(m<=(cnt[0]-cnt[i+1])){
                ans*=f_pow(i+1,(mod-2)*m%(mod-1));ans%=mod;
                m=0;break;
            }else{
                ans*=f_pow(i+1,1ll*(mod-2)*(cnt[0]-cnt[i+1])%(mod-1));ans%=mod;
                m-=(cnt[0]-cnt[i+1]);
            }
        }
        writeln(ans);
    }
    return 0;
}
```

::::
