首先考虑概率转计数，考虑用类似区间 dp 的方式拆解问题，具体地，如果你把区间 $[l,r]$ 拆为 $[l,k]$ 与 $[k+1,r]$，那么方案数贡献就是区间 $[l,k]$ 与 $[k+1,r]$ 的贡献再乘上合并两个区间内的操作序列的方案，也就是 ${r-l-1} \choose {k-l}$。

直接合并区间，计算每个数作为一个区间最后剩下的数的概率的做法复杂度太高了。

考虑转置整个过程，不难发现当你把区间 $[l,r]$ 拆为 $[l,k]$ 与 $[k+1,r]$ 后，区间 $[l,r]$ 最后剩下的数到底是从哪个区间转移而来是确定的，所以设计状态 $dp_{l,r}$ 表示最后剩下的数由区间 $[l,r]$ 转移而来，区间 $[l,r]$ 内的合并方式还未确定的前提下的方案数。

注意到 $dp_{l,r}$ 转移到 $dp_{l,k}$ 的系数为 ${{r-l-1} \choose {k-l} }\times (r-k-1)!$，化简后发现就是 $\frac{(r-l-1)!}{(k-l)!}$，不妨先认为转移系数是 $(r-l-1)!$ 等考虑到区间 $[l,k]$ 时再让 $dp_{l,k} \gets dp_{l,k} \times \frac{1}{(k-l)!}$，对于 $dp_{l,r}$ 转移到 $dp_{k+1,r}$ 的情形可以类似地处理，又注意到 $[l,r]$ 究竟是转移到 $[l,k]$ 还是 $[k+1,r]$ 只与 $k$ 和某一个分界点的大小关系有关，所以贡献到的区间形如一个端点固定，另一个端点在一个区间内，因此可以用差分优化贡献过程，将差分数组贡献到 dp 数组的顺序恰好与 dp 的转移顺序一致，因此可以一同完成，求出分界点我写的是直接二分，时间复杂度 $O(n^2 \log n)$，常数很小所以过了。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod = 1e9+7;
const int maxn = 5e3+114;
int qpow(int a,int b){
    if(b==0) return 1;
    if(b==1) return a;
    int res=qpow(a,b>>1);
    res=1ll*res*res%mod;
    if(b&1) res=1ll*res*a%mod;
    return res;
}
int dp[maxn][maxn],fac[maxn],inv[maxn];
int C(int n,int m){
    return 1ll*fac[n]*inv[m]%mod*inv[n-m]%mod;
}
int addl[maxn][maxn];//l=i,r<=j 的加法
int addr[maxn][maxn];//l>=i,r=j 的加法
int n,pre[maxn];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    fac[0]=inv[0]=1;
    for(int i=1;i<=n;i++) fac[i]=1ll*fac[i-1]*i%mod,inv[i]=qpow(fac[i],mod-2);
    for(int i=1;i<=n;i++) cin>>pre[i],pre[i]+=pre[i-1];
    dp[1][n]=fac[n-1];
    for(int len=n;len>1;len--){
        for(int l=1;l+len-1<=n;l++){
            int r=l+len-1;
            dp[l][r]=(1ll*dp[l][r]+1ll*addl[l][r])%mod;
            addl[l][r-1]=(1ll*addl[l][r-1]+1ll*addl[l][r])%mod;
            dp[l][r]=(1ll*dp[l][r]+1ll*addr[l][r])%mod;
            addr[l+1][r]=(1ll*addr[l+1][r]+1ll*addr[l][r])%mod;
            dp[l][r]=1ll*dp[l][r]*inv[r-l]%mod;
            int k=l-1;
            if(pre[l]-pre[l-1]<=pre[r]-pre[l]){
                int lt=l,rt=r;
                while(lt+1<rt){
                    int mid=(lt+rt)>>1;
                    if(pre[mid]-pre[l-1]<=pre[r]-pre[mid]) lt=mid;
                    else rt=mid;
                }
                k=lt;                
            }
            //[l,K] [K+1,r]
            //l<=K<=k 时划分到右区间
            if(k>=l){
                //K+1 \in [l+1,k+1]
                addr[l+1][r]=(1ll*addr[l+1][r]+1ll*dp[l][r]*fac[r-l-1]%mod)%mod;
                addr[k+2][r]=(1ll*addr[k+2][r]+mod-1ll*dp[l][r]*fac[r-l-1]%mod)%mod;
            }
            //k+1<=K<=r-1 时划分到右区间
            if(k+1<=r-1){
                //K \in [k+1,r]
                addl[l][r-1]=(1ll*addl[l][r-1]+1ll*dp[l][r]*fac[r-l-1]%mod)%mod;
                addl[l][k]=(1ll*addl[l][k]+mod-1ll*dp[l][r]*fac[r-l-1]%mod)%mod;
            }
        }
    }
    for(int i=1;i<=n;i++) dp[i][i]=(1ll*dp[i][i]+1ll*addl[i][i]+1ll*addr[i][i])%mod;
    for(int i=1;i<=n;i++) cout<<1ll*dp[i][i]*inv[n-1]%mod<<"\n";
    return 0;
}
```
