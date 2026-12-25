无脑．

感谢 @[ldyldy](luogu://user/1421333) 的帮助．

等幂求和是什么？我才不优化呢，直接伯努利数做完了．

由于本人推导过程原因~~脑子过于笨~~，题目中的 $k$ 用 $K$ 表示．下文中的 $k$ 都是“下标” 的意义．

推导过程中的 $B_k$ 是第 $k$ 项伯努利数，使用 $B_1=-\frac{1}{2}$ 下的约定．

令 $f_i$ 表示第 $i$ 门课满足 B 神排名为 $R_i$ 的方案数，其余任意；并设 $B$ 神的第 $i$ 科得分为 $s_i$．有 $(R_i-1)$ 个人的得分在 $(s_i,U_i]$ 之间；除 B 神之外有 $(n-R_i)$ 个人的得分在 $[0,s_i]$ 之间．

那么显然有：

$$
\begin{aligned}
f_i &= \sum_{s_i=1}^{U_i} (U_i-s_i)^{R_i-1}s_i^{n-R_i}\\
&=\sum_{s_i=1}^{U_i}\sum_{j=0}^{R_i-1}(-1)^{R_i-j-1}\binom{R_i-1}{j}U_i^js_i^{R_i-1-j}s_i^{n-R_i}（二项式定理）\\
&=\sum_{j=0}^{R_i-1}(-1)^{R_i-j-1}\binom{R_i-1}{j}U_i^j\sum_{s_i=1}^{U_i}s_i^{n-j-1}（交换求和顺序）\\
&=\sum_{j=0}^{R_i-1}(-1)^{R_i-j-1}\binom{R_i-1}{j}U_i^j \cdot \frac{1}{n-j}\cdot \sum_{k=0}^{n-j-1} \binom{n-j}{k} B_k(U_i+1)^{n-j-k}（伯努利数展开）
\end{aligned}
$$

然后我们设 $F(t)$ 为：钦定 $t$ 个人被碾压，其余任意的方案数．

那么有：

$$
F(t) = \binom{n-1}{t} \prod_{i=1}^m \binom{n-1-t}{R_i-1}f_i
$$

其意义为：我在除了 B 神之外的 $(n-1)$ 个人中选出 $t$ 个人作为一定被碾压的人；然后在内层：在剩余的 $(n-1-t)$ 个人中，有 $(R_i-1)$ 个人的分数大于 B 神，然后我们根据 $f_i$ 的定义，就是对于其余的 $(n-1-t)$ 个人，随便排一种满足 B 神排名的方案就行．

然后根据容斥原理，有：

$$
\text{Ans} = \sum_{t=K}^{n-1}(-1)^{t-K}\binom{t}{K}F(t)
$$

这个东西的推导类似于二项式反演，有点抽象，读者自行理解．

直接计算即可．

我们考虑预处理一大堆东西，然后把 $f_i$ 脱离于 $\text{Ans}$ 算。这样就是 $O(mn^2)$ 的，可以通过此题．

line-66 的特判是必要的，但不加也能过（？）希望能有个管理员看到然后加个 corner case 吧．

:::info[最终式子]
$$
\text{Ans} = \sum_{t=K}^{n-1}(-1)^{t-K}\binom{t}{K}\binom{n-1}{t} \prod_{i=1}^m \binom{n-1-t}{R_i-1}\sum_{j=0}^{R_i-1}(-1)^{R_i-j-1}\binom{R_i-1}{j}U_i^j \cdot \frac{1}{n-j}\cdot \sum_{k=0}^{n-j-1} \binom{n-j}{k} B_k(U_i+1)^{n-j-k}
$$
:::

:::success[code]
```cpp line-numbers lines=66
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N = 102,mod = 1e9+7;
int n,m,K,U[N],R[N],fact[N],inv[N],f[N];
int powU[N][N],invnum[N],powU1[N][N],B[N];
inline int qpow(int base,int e){
    int res = 1;
    while(e){
        if(e&1){
            res = res*base%mod;
        }
        base = base*base%mod;
        e>>=1;
    }
    return res;
}
inline int C(const int &n,const int &m){
    if(n<0||m<0||n<m){
        return 0;
    }
    return fact[n]*inv[m]%mod*inv[n-m]%mod;
}
void init(){
    fact[0] = 1;
    for(int i = 1;i<=n+1;++i){
        fact[i] = fact[i-1]*i%mod;
    }
    inv[n+1] = qpow(fact[n+1],mod-2);
    for(int i = n;i>=0;--i){
        inv[i] = inv[i+1]*(i+1)%mod;
    }
    invnum[1] = 1;
    for(int i = 2;i<=n+1;++i){
        invnum[i] = (mod-mod/i)*invnum[mod%i]%mod;
    }
    B[0] = 1;
    for(int i = 1;i<=n;++i){
        int sum = 0;
        for(int k = 0;k<i;++k){
            sum = (sum+C(i+1,k)*B[k]%mod)%mod;
        }
        B[i] = ((-sum*invnum[i+1]%mod)+mod)%mod;
    }
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin >> n >> m >> K;
    for(int i = 1;i<=m;++i){
        cin >> U[i];
        powU[i][0] = powU1[i][0] = 1;
        for(int j = 1;j<=n;++j){
            powU[i][j] = powU[i][j-1]*U[i]%mod;
            powU1[i][j] = powU1[i][j-1]*(U[i]+1)%mod;
        }
    }
    for(int i = 1;i<=m;++i){
        cin >> R[i];
    }
    init();
    for(int i = 1;i<=m;++i){
        int sum1 = 0;
        for(int j = 0;j<R[i];++j){
            int sum2 = 0;
            if(n-j-1 == 0){
                sum2 = U[i];
            }else{
                for(int k = 0;k<=n-j-1;++k){
                    sum2 = (sum2+(C(n-j,k)*B[k]%mod*powU1[i][n-j-k]%mod+mod)%mod)%mod;
                }
            }
            sum1 = (sum1+((R[i]-j-1&1?-1:1)*C(R[i]-1,j)%mod+mod)%mod*powU[i][j]%mod*invnum[n-j]%mod*sum2%mod)%mod;
        }
        f[i] = sum1;
    }
    int ans = 0;
    for(int t = K;t<=n-1;++t){
        int res = ((t-K&1?-1:1)*C(t,K)%mod*C(n-1,t)%mod+mod)%mod;
        for(int i = 1;i<=m;++i){
            res = res*C(n-1-t,R[i]-1)%mod*f[i]%mod;
        }
        ans = (ans+res)%mod;
    }
    cout << ans;
    return 0;
}
```
:::
