非常神的状态设计，非常神的优化。

设 $S$ 的长度为 $k$，需要构造的长度为 $n$，字符集大小为 $m$。

我们设 $dp_i$ 代表 $[i-k+1,i]$ 是第一个 $S$ 的方案数。

直接统计是困难的，我们直接正难则反，用总状态减去不合法状态。

因为我们钦定了 $[i-k+1,i]$ 是 $S$，所以总状态就是 $m^{i-k}$。

考虑不合法状态有哪些：

- $S$ 完整出现在 $i-k+1$ 左侧。

  对于一个 $dp_j$，其在 $[j,i-k]$ 是随便选的，即单个 $j$ 有 $dp_j \times m^{i-k-j}$ 个不合法状态。

- $S$ 的右端点在 $[i-k+1,i-1]$ 中。

  那么就是这种情况：

  ![](https://cdn.luogu.com.cn/upload/image_hosting/ao6cme4z.png)

  红色长方体和黄色长方体是两个 $S$。

  那么，重合的白色部分是原字符串的一个 $\text{border}$。

  假设重合部分的长度为 $len$，那么这一部分就有 $dp_{i-k+len}$ 种不合法情况。

那么我们就可以推出一个转移式：$dp_i=m^{i-k}-\sum\limits_{j=k}^{i-k} dp_j \times m^{i-k-j}-\sum\limits_{j \in \text{border}} dp_{i-k+j}$。

直接转移是 $O(n^2)$ 的，我们想想怎么优化。

$\sum\limits_{j=k}^{i-k} dp_j \times m^{i-k-j}$ 这一部分是简单的，有很多种方式可以维护，我这里使用的是一个变量维护，每一次乘上 $m$，再加上 $dp_{i-k}$ 即可，这里不过多赘述。

而 $\text{border}$ 可以被分为至多 $\log k$ 个连续的等差数列。

$i-k+j$ 不是很好看，我们不妨将其变为 $i-(k-j)$，然后在等差数列中记录 $k-j$。

设首项为 $l_t$，末项为 $r_t$，公差为 $d_t$，那么第二部分等价于求 $\log k$ 个 $\sum\limits_{x \in [l_t,r_t],x \equiv l_t \pmod d_t} dp_{i-x}$。 

而这本质就是 $\log k$ 个模 $d_t$ 意义下的前缀和。

优化后可以把复杂度做到 $O(n \log k)$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
// #define int long long
using namespace std;

const int N=2e5+5,M=25,Mod=998244353;
int lx[N],rx[N],dx[N],tot,now,ans;
int a[N],f[N],dp[N],sum[M][N],ne[N];
/*
ne 是 border
f 是预处理的次幂
now 记录前面有完整 S 的不合法方案数
lx rx dx 记录前缀和的首相、末项、公差
dp[i] 代表 [i-k+1,i] 是第一个 S 的方案数
sum[i][j] 是第 i 个模 d 意义下的前缀和在 j 位置的值
*/

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

inline int ksm(int a,int b){
    int res=1;
    while(b){
        if(b&1) res=1ll*res*a%Mod;
        a=1ll*a*a%Mod,b>>=1;
    }
    return res;
}

signed main(){
    int n,m,k;cin>>n>>m>>k;f[0]=1;
    for(int i=1;i<=k;i++) a[i]=read();
    //先预处理次幂和 border
    for(int i=1;i<=n;i++) f[i]=(1ll*f[i-1]*m)%Mod;
    for(int i=2,j=0;i<=k;i++){
        while(a[i]!=a[j+1] && j) j=ne[j];
        if(a[i]==a[j+1]) j++;
        ne[i]=j; 
    }
    //将 border 分为 log 个等差序列
    for(int i=ne[k];i;i=ne[i]){
        dx[++tot]=i-ne[i];lx[tot]=k-i;
        while(ne[i] && i-ne[i]==dx[tot]) i=ne[i];
        rx[tot]=k-i;
    }
    //容斥原理，总方案数-前面就有-中间夹着
    for(int i=k;i<=n;i++){
        now=((1ll*now*m)%Mod+dp[i-k])%Mod;dp[i]=(f[i-k]-now+Mod)%Mod;//先排除掉前面就有的
        //使用 log k 个前缀和减去不合法方案
        for(int j=1;j<=tot;j++) dp[i]=((dp[i]-(sum[j][max(0,i-lx[j])]-sum[j][max(0,i-rx[j]-dx[j])]))%Mod+Mod)%Mod;//减去前缀和中的信息
        for(int j=1;j<=tot;j++) sum[j][i]=(sum[j][max(0,i-dx[j])]+dp[i])%Mod;//累计前缀和
    }
    //第一个 S 出现后，后面都可以随便选，显然这样不会重复
    for(int i=k;i<=n;i++) ans=(ans+((1ll*f[n-i]*dp[i])%Mod))%Mod;//后面随便选
    cout<<1ll*ans*ksm(f[n],Mod-2)%Mod;//因为是概率，所以还需要求逆元
    return 0;  
}
```
:::
