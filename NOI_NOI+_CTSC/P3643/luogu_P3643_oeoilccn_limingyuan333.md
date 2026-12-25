### 题意：

给定 $n$ 个位置每个位置可以填 $[l_i,r_i]$ 的数字，求满足序列单增的方案数。$n \leq 500,1 \leq l_i \leq r_i \leq 10^9$。

### 思路：

有一个最朴素的状态是设 $dp_{i,j}$ 表示前 $i$ 个最大值为 $j$ 的方案。转移只需要枚举所在位置和最大值即可，这样的转移与值域强相关，而原题意的值域过大无法满足。

考虑如何优化上述过程，对于值域过大的东西我们会自然的想到离散化，所以我们考虑把区间离散化后在每一段做操作。

把原值域分为若干段后，有一个发现是设当前扫到第 $j$ 段的位置 $i$ 在前 $j-1$ 段中填了前 $i-1$ 个，此时若前面方案合法，则第 $i$ 个位置，在第 $j$ 个段填任何一个数都合法，因为当前段的数字一定比前 $i-1$ 段数字更大。所以只需考虑当前段即可，于是可以设 $sum_{i,j}$ 表示前 $i$ 段中，前 $j$ 个元素的所有方案。

我们可以把区间变为左闭右开，这样不用考虑端点的影响。设当前枚举段的值域为 $[L,R]$，对于所有满足$l_i \leq L \leq R \le r_i$ 的数都一定会在这个区间完全出现。

于是我们对于当前段考虑的实际上是对于所在该段范围内的一些数构成单调上升序列的方案数。

假设我们的值域为 $[1,V]$，当前选择 $k$ 个数使他们单调递增，设 $a_i$ 表示当前数与上一个数的差值，特别的 $a_0 = 0$，那么就是在求 $\forall i \in [1,k],a_i \geq 1$ 并且 $k \leq a_1 + a_2 + \cdots + a_k \leq V $ 的方案数，写成组合数是 $\sum\limits_{i=0}^{V-k} C_{i+k-1}^{k-1}$，实际上就是 $C_{V}^{k}$。

之后我们可以开始计数了，设 $dp_{i,j}$ 表示考虑了考虑了前 $i$ 个段，在第 $i$ 个段中第 $j$ 个元素必须选并且后 $n-j$ 个元素完全不选的方案。

考虑枚举前 $i$ 个段，枚举当前处于第 $j$ 个元素并且必须选当前元素。对于这个位置必须选，我们发现只要前面的某一个位置出现了属于第 $i$ 个段的数 $k$，那么在 $t \in [k,j]$ 中的所有数都不会是前面段的，因为这样一定无法单增。考虑枚举这个 $k$，再枚举在这两个数之间有 $l$ 个数，令两数中间有 $p$ 个数，则方案为 $C_{p}^{l} \times C_{V}^{l+2} \times sum_{i-1,k-1}$，最后在加上当前段只选择这一个前面段选其他的方案。

以上过程是 $O(n^4)$ 的。考虑优化，发现枚举上述方案的组合数时的计算 $C_{p}^{l} \times C_{V}^{l+2}$ 只和 $p,V$ 有关，$V$ 在第 $i$ 段固定，考虑预处理出 $p$ 的答案即可，注意 $V$ 很大，但是 $l+2$ 很小，所以暴力算组合数即可。复杂度 $O(n^3)$，可以通过。

### 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=5e2+10;
const int mod=1e9+7;
int dp[MAXN*4][MAXN],sum[MAXN],pre[MAXN],g[MAXN];
int l[MAXN],n,r[MAXN],c[MAXN<<1],a[MAXN],b[MAXN];
int inv[MAXN],fac[MAXN],in[MAXN];
int ksm(int a,int b){
    int num=1;
    while(b){
        if(b&1) num=1ll*num*a%mod;
        b>>=1;a=1ll*a*a%mod;
    }return num;
}
void prework(){
    inv[1]=1;fac[0]=in[0]=1;
    for(int i=2;i<=n;i++) inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
    for(int i=1;i<=n;i++) fac[i]=1ll*fac[i-1]*i%mod;
    in[n]=ksm(fac[n],mod-2);
    for(int i=n-1;i>=1;i--) in[i]=1ll*(i+1)*in[i+1]%mod;
}
void add(int &x,int y){
    x+=y;if(x>=mod) x-=mod;
}
int C(int a,int b){
    if(a<b||a<0||b<0) return 0;
    return 1ll*fac[a]*in[b]%mod*in[a-b]%mod;
}
void calc(int a,int b){
    int w=1,t=1;
     for(int i=1;i<=b+2;i++) g[i]=0;
    for(int i=1;i<=min(a,b);i++) {
        w=1ll*w*(a-i+1)%mod;t=1ll*t*inv[i]%mod;g[i]=1ll*w*t%mod;
    }
}
int ans,f[MAXN];
void solve(int i,int L,int R){
    int s=0;int len=R-L+1;int cnt=0;
     for(int j=1;j<=n;j++) if(l[j]<=L&&R<r[j]) ++cnt;
    calc(len,cnt);
    for(int j=1;j<=cnt;j++){
        f[j]=0;
        for(int k=0;k<j;k++) add(f[j],1ll*g[k+2]*C(j-1,k)%mod);
    }
    for(int j=1;j<=n;j++){
        if(l[j]<=L&&R<r[j]){
            ++s;int w=0;
            for(int k=1;k<j;k++){
                if(l[k]<=L&&R<r[k]){
                    ++w;
                    add(dp[i][j],1ll*sum[k-1]*f[s-w]%mod);
                }
            }
            add(dp[i][j],1ll*sum[j-1]*len%mod);add(ans,dp[i][j]);
        }pre[j]=dp[i][j];
    }
    for(int j=1;j<=n;j++) add(pre[j],pre[j-1]),add(sum[j],pre[j]);
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    cin>>n;prework();
    for(int i=1;i<=n;i++) cin>>l[i]>>r[i],r[i]++,c[i]=l[i],c[i+n]=r[i];
    sort(c+1,c+1+2*n);int m=unique(c+1,c+1+2*n)-c-1;int tmp=0;
    for(int i=0;i<=n;i++)  sum[i]=1;
    for(int i=1;i<m;i++){
        solve(++tmp,c[i],c[i+1]-1);
    }cout<<ans;
    return 0;
}
```
