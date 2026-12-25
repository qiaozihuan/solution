20261102 模拟赛考了这个题，决定重新公开。

首先我们考虑这个东西大概长啥样，发现它长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/ierj5aa3.png)

具体来说将 $a$ 分段，其中每一段 $[l,r]$ 满足 $a_l=\dots=a_{r-1}=l,a_r\neq l$，此时 $t_r=l,\forall l\le i<r,t_i=i+1$。对于最后一段情况略有特殊。

不等于这种限制是难以处理的，考虑容斥掉它，变为每个数被一个连续段钦定等于。

设 $i$ 有 $c_i$ 个被钦定了 $d_i$ 个，则总方案数为 $\frac{(n-\sum d_i)!\prod(c_i!)}{\prod(c_i-d_i)!}$，可以忽略 $d_i=0$ 的项。

考虑 dp，设 $f_{i,j}$ 为前 $i$ 个数完整分了若干段并钦定了 $j$ 个等于时的权值和，转移直接枚举下一段并分讨末尾是否钦定，容易统计答案。

最里面一层循环范围是 $l$ 的出现次数，总共是 $O(n)$，因此时间复杂度 $O(n^2)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
namespace c0dE1ng{
constexpr int mod=998244353;
constexpr int N=5005;
void inc(int &x,int y){x+=y,x-=x>=mod?mod:0;}
void dec(int &x,int y){x-=y,x+=x<0?mod:0;}
int ksm(int a,int b,int p){a%=p;int r=1;while(b){if(b&1)r=r*1ll*a%p;a=a*1ll*a%p,b>>=1;}return r%p;}
int inv(int x){return ksm(x,mod-2,mod);}
int fac[N],finv[N];
void Init(int n){
    fac[0]=1;rep(i,1,n)fac[i]=fac[i-1]*1ll*i%mod;
    finv[n]=inv(fac[n]);per(i,n,1)finv[i-1]=finv[i]*1ll*i%mod;
}
int n,cnt[N],ta[N],tb[N],f[N][N];
void main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n,Init(n);rep(i,1,n){int x;cin>>x;cnt[min(x,n+2)]++;}
    rep(i,1,n)cin>>ta[i];rep(i,1,n)cin>>tb[i];
    f[0][0]=1;rep(l,1,n)rep(i,0,l)if(f[l-1][i]){
        int pw=1;rep(r,l,min(n,l+cnt[l])){
            int t=(ta[r]*1ll*l+tb[r])%mod*pw%mod;
            inc(f[r][i+r-l],f[l-1][i]*1ll*fac[cnt[l]]%mod*finv[cnt[l]-(r-l)]%mod*t%mod);
            if(r-l+1<=cnt[l])
            dec(f[r][i+r-l+1],f[l-1][i]*1ll*fac[cnt[l]]%mod*finv[cnt[l]-(r-l+1)]%mod*t%mod);
            pw=(ta[r]*1ll*(r+1)+tb[r])%mod*pw%mod;
            if(r==n&&r-l+1<=cnt[l])
            inc(f[n+1][i+r-l+1],f[l-1][i]*1ll*fac[cnt[l]]%mod*finv[cnt[l]-(r-l+1)]%mod*pw%mod);
        }
    }
    int ans=0;rep(i,0,n)inc(ans,(f[n+1][i]+f[n][i])*1ll*fac[n-i]%mod);
    cout<<ans<<'\n';
}
}
int main(){
    auto _Tbe=TIME;c0dE1ng::main();auto _Ted=TIME;
    return cerr<<"\nTIME:"<<_Ted-_Tbe<<"ms\n",0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;./% < A.in > A.out
*/
```
:::
