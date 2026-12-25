显然任意时刻的 $S$ 形态都是一段 $[0,i)$ 和一段 $[i+1,i+k]$ 拼起来。考虑转移过程：我们填入一个 $c \not = i$ 的位置就会让 $S$ 连成一段，否则就会让 $k \gets k+1$。

考虑根据转移过程回填 $c$ 的系数，转移过程中的要求形如一个由 $c \not = x_i$ 和 $c = x_i$ 构成的序列，并且 $x_i$ 是不降的。 

如果你想直接做延迟钦定会遇到一些奇奇怪怪的系数计算上的困难，虽然也许可以做但是这样太繁琐了，**我们不妨考虑此时一个经常更简单的办法：容斥。**

考虑把 $c \not = x$ 容斥为 $c=x$ 和没有限制，虽然看上去多了一维需要记录前面被限制的位置数量 $j$ ，但是我们看看后面能不能把一些维度消掉。

注意到只有填入 $c=i$ 的位置才会让 $k$ 增加，所以一定有 $k \leq cnt_i$，由于 $\sum cnt_i=n$ 所以现在的状态数依然是 $O(n^2)$。

现在的回填系数限制形如处理第 $i$ 轮时有一些 $c=i$ 的限制（显然前面轮次的限制不会对这一轮造成干扰），由于我们通过 $k$ 记录下了限制数量所以可以很容易地计算出来，那么容易做到 $O(1)$ 转移也就是直接做到 $O(n^2)$ 复杂度。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;
const int maxn = 5e3+114;
int f[maxn][maxn];
int dp[maxn][maxn];
int n,c[maxn];
int a[maxn],b[maxn];
int pre[maxn];
int cnt[maxn];
int fac[maxn],inv[maxn];
int C(int x,int y){
    if(x<y) return 0;
    return fac[x]*inv[y]%mod*inv[x-y]%mod;
}
int qpow(int a,int b){
    if(b==0) return 1;
    if(b==1) return a;
    int res=qpow(a,b>>1);
    res=res*res%mod;
    if(b&1) res=res*a%mod;
    return res;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    fac[0]=inv[0]=1;
    for(int i=1;i<maxn;i++) fac[i]=fac[i-1]*i%mod,inv[i]=qpow(fac[i],mod-2);
    for(int i=1;i<=n;i++){
        cin>>c[i];
        c[i]--;
        if(c[i]<=n) cnt[c[i]]++,pre[c[i]]++;
    }
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) cin>>b[i],b[i]=(b[i]+a[i])%mod;
    for(int i=1;i<=n;i++) pre[i]+=pre[i-1];
    f[0][0]=1;
    int ans=0;
    for(int i=0;i<n;i++){
        for(int j=0;j<=i;j++) dp[j][0]=f[i][j];
        for(int j=0;j<=i;j++){
            for(int k=0;k+1<=cnt[i]&&i+k+1<=n;k++){
                dp[j][k+1]=(dp[j][k+1]+dp[j][k]*(cnt[i]-k)%mod*((a[i+k+1]*(i+k+1)%mod+b[i+k+1])%mod))%mod;
            }
        }
        for(int j=0;j<=i;j++){
            int k=n-i;
            if(k<=cnt[i]) ans=(ans+dp[j][k]*fac[i-j])%mod;
        }
        for(int j=0;j<=i;j++){
            for(int k=0;k<=cnt[i]&&i+k+1<=n;k++){
                int c=(a[i+k+1]*i+b[i+k+1])%mod;
                f[i+k+1][j+k]=(f[i+k+1][j+k]+dp[j][k]*c)%mod;
                if(cnt[i]>k) f[i+k+1][j+k+1]=(f[i+k+1][j+k+1]+dp[j][k]*c%mod*(cnt[i]-k)%mod*(mod-1))%mod;
            }
        }
        for(int j=0;j<=i;j++){
            for(int k=0;k<=cnt[i];k++) dp[j][k]=0;
        }
    }
    for(int j=0;j<=n;j++){
        ans=(ans+f[n][j]*fac[n-j])%mod;
    }
    cout<<ans<<"\n";
    return 0;
}

```
