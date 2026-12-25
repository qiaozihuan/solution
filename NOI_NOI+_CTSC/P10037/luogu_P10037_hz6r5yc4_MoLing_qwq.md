## 题目大意

为了更好地理解题意，稍微改写一下题面。

有一棵以 $1$ 为根的 $n$ 个结点的梨树。初始根结点有 $k$ 点热量，其余结点的热量为 $0$。环境有一个「严寒值」 $\color{red}-b$。记结点 $i$ 的热量为 $a_i$。另有一个长为 $t$ 的整数序列 $\{v_i\}$，满足对任意 $i$，$v_i\in[-m,m]$。

接下来的 $t$ 个时刻，以下三个事件依次发生：

1. 所有结点可以同时向自己的任意个子结点分别传递任意正整数点热量，但是需保证传递热量后自己的热量非负。「同时」意味着一个时刻从 $u\to v$ 的热量，不能再从 $v\to w$。
2. 「严寒值」发生变化，$-b\gets -b-v_i$。
3. 对于每个结点 $p$，若此结点的热量小于「严寒值」，即 $a_i<-b$，则以此结点为根的子树从树上脱落。

序列 $\{v_i\}$ 的权值为最优策略下 $t$ 个时刻过去后树的剩余结点个数。求所有可能的序列的权值和。

$n\le 2\times 10^5$，$m\le 50$，$t\le 500$，$k\le 3\times 10^5$。

~~话说热量不是过程量吗，为什么每个结点可以有热量？~~

## 策略

考虑固定 $\{v_i\}$ 怎么求权值。

首先要注意到热量只能**自上而下**流，并且热量过低会导致**整棵子树**脱落。

当「严寒值」第一次来到正数（即 $b$ 第一次 $<0$）时，所有热量为 $0$ 的结点都会脱落。设这个时刻是 $x_0$，在这之前只能传 $x_0$ 次热，那么最终存留的结点的深度一定 $\le x_0+1$。（我们规定根节点的深度为 $1$。）

这里有一个特殊情况：若 $x_0$ 不存在，则「严寒值」始终非正，那么所有结点不可能脱落，于是权值为 $n$。接下来设 $x_0$ 存在。

考虑环境最恶劣的时候——设在时刻 $x$，环境的「严寒值」达到最大值 $y$。由定义知 $x\ge x_0$。为了熬过这个时刻，未脱落的结点都需要至少 $y$ 点热量。并且，所有结点全程不刚需超过 $y$ 点热量以保持不脱落。

因此可以贪心：时刻 $1$，根节点向所有子结点传热，只给自己留 $y$ 点热量，之后不再传热；时刻 $i$，所有深度为 $i$ 的结点向深度为 $i+1$ 的结点传热，只给自己留 $y$ 点热量，之后不再传热。

这样，由于总热量守恒，恒为 $k$，因此至多有 $\lfloor\frac{k}{y}\rfloor$ 个结点最终不脱落，且只有深度 $\le x_0+1$ 的结点不脱落。

记深度 $\le d$ 的结点有 $cnt_d$ 个，则权值为

$$
\min\{\lfloor\frac{k}{y}\rfloor,cnt_{x_0+1}\}
$$

## 计数 DP

权值只和 $x_0,y$ 有关。需要求出 $c_{x,y}$ 表示「严寒值」在时刻 $x$ 第一次成为正数，且「严寒值」的最大值为 $y$，这样的序列 $\{v_i\}$ 的个数。由于共有 $t$ 个时刻，每个时刻「严寒值」的变化量 $-v_i\in [-m,m]$，因此 $x\in [1,t]$，$y\in [1,mt]$。状态数是 $O(mt^2)$ 的。

考虑将「严寒值」的变化分成 $x$ 时刻及以前与 $x$ 时刻后两个阶段。需要枚举 $x$ 时刻的「严寒值」。设 $f_{i,j}$ 为 $i$ 时刻「严寒值」第一次成为正数，且这个正数为 $j$，这样的序列 $\{v_i\}$ 的个数。这里 $i\in [1,t]$，$j\in [1,m]$，因此状态数是 $O(mt)$ 的。

$i$ 时刻后，对 $\{v_i\}$ 的限制是，不能使「严寒值」升到 $y$ 以上，但又必须有一个时刻「严寒值」为 $y$。这很麻烦，于是我们**重定义** $c_{x,y}$ 为表示「严寒值」在时刻 $x$ 第一次成为正数，且「严寒值」全程 $\le y$ 时，序列 $\{v_i\}$ 的个数。

这时，设 $g_{i,j}$ 表示每个时刻「严寒值」的变化量 $\in [-m,m]$，经过 $i$ 个时刻后「严寒值」从不超过初始值 $+j$ 的方案数。（当然，如果 $j<0$，则 $g_{i,j}=0$。）有效状态满足 $i\in [1,t]$，$j\in [1,mt]$，有 $O(mt^2)$ 个。于是

$$
c_{x,y}=\sum_{i=1}^m f_{x,i}g_{t-x,y-i}
$$

现在计算 $f_{i,j}$ 与 $g_{i,j}$。

### $f$

考虑 DP，设 $dp_{i,j}$ 表示初始「严寒值」为 $0$，经过 $i$ 个时刻后「严寒值」为 $-j$，且全程「严寒值」非正的方案数。于是 $dp_{0,0}=1$，$dp_{0,i}=0$（$i\neq 0$），$dp_{i,j}=0$（$j<0$）。这里 $i\in [1,t]$，$j\in [1,mt]$，故状态数为 $O(mt^2)$。有转移：

$$
dp_{i,j}=\sum_{j_0=j-m}^{j+m}dp_{i-1,j_0}
$$

显然可以前缀和优化至 $O(mt^2)$。

第 $i$ 个时刻后「严寒值」为 $j$，意味着第 $i-1$ 个时刻的「严寒值」$\ge j-m$。于是

$$
f_{i,j}=\sum_{j_0=0}^{m-j}dp_{i-1,j_0}
$$

也可以前缀和优化至 $O(mt)$。

### $g$

直接对 $g$ DP。$g_{0,j}=[j\ge 0]$，$g_{i,j}=0$（$j<0$），转移为

$$
g_{i,j}=\sum_{j_0=j-m}^{j+m}g_{i-1,j_0}
$$

前缀和优化至 $O(mt^2)$。

## 统计答案

现在我们用 $O(mt^2)$ 的时间复杂度求出了 $f_{i,j},g_{i,j}$。

$$
c_{x,y}=\sum_{i=1}^m f_{x,i}g_{t-x,y-i}
$$

$c_{x,y}$ 有 $O(mt^2)$ 个，因此可以在 $O(m^2t^2)$ 的时间内计算出所有 $c_{x,y}$。并且，根据修改的定义，「严寒值」在时刻 $x$ 第一次成为正数，且「严寒值」的最大值为 $y$，这样的序列 $\{v_i\}$ 的个数为 $c_{x,y}-c_{x,y-1}$。还记得吗？每个这样的序列的权值为

$$
\min\{\lfloor\frac{k}{y}\rfloor,cnt_{x+1}\}
$$

因此答案为

$$
\sum_{x=1}^t\sum_{y=1}^{mt}\min\{\lfloor\frac{k}{y}\rfloor,cnt_{x+1}\}(c_{x,y}-c_{x,y-1})
$$

时间复杂度 $O(n+m^2t^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200009
#define M 52
#define T 502
#define S 25002
#define pb push_back
#define ll long long
#define mod 998244353
int n,m,t,k,a,b,dep[N],cnt[N],dp[T][S*2],s[T][S*2],l,r,c[T][S],f[T][S],ans;
vector<int> v[N];
void dfs(int p,int f){
    ++cnt[dep[p]=dep[f]+1];
    for(int i:v[p])if(i!=f)dfs(i,p);
}
int main(){
    scanf("%d%d%d%d",&n,&m,&t,&k);
    for(int i=1;i<n;++i)scanf("%d%d",&a,&b),v[a].pb(b),v[b].pb(a);
    dfs(1,0);for(int i=1;i<=max(n,t+1);++i)cnt[i]+=cnt[i-1];
    dp[0][0]=1;for(int j=0;j<=m*t*2;++j)s[0][j]=1;
    for(int i=1;i<=t;++i){
        for(int j=0;j<=m*t*2;++j){
            l=max(j-m,0);r=min(j+m,m*t*2);
            dp[i][j]=s[i-1][r]-(l?s[i-1][l-1]:0);
            if(dp[i][j]<0)dp[i][j]+=mod;
            s[i][j]=(j?s[i][j-1]:0)+dp[i][j];
            if(s[i][j]>=mod)s[i][j]-=mod;
        }
        for(int j=1;j<=m;++j)f[i][j]=s[i-1][m-j];
    }
    for(int j=0;j<=m*t*2;++j)dp[0][j]=1,s[0][j]=j+1;
    for(int i=1;i<=t;++i)for(int j=0;j<=m*t*2;++j){
        l=max(j-m,0);r=min(j+m,m*t*2);
        dp[i][j]=s[i-1][r]-(l?s[i-1][l-1]:0);
        if(dp[i][j]<0)dp[i][j]+=mod;
        s[i][j]=(j?s[i][j-1]:0)+dp[i][j];
        if(s[i][j]>=mod)s[i][j]-=mod;
    }
    for(int x=1;x<=t;++x)for(int y=1;y<=m*t;++y)
        for(int i=1;i<=min(m,y);++i)
            c[x][y]=(c[x][y]+f[x][i]*(ll)dp[t-x][y-i])%mod;
    ans=((ll)dp[t][0])*n%mod;
    for(int x=1;x<=t;++x)for(int y=1;y<=m*t;++y)
        ans=(ans+min(cnt[x+1],k/y)*((ll)c[x][y]-c[x][y-1]+mod))%mod;
    printf("%d\n",ans);
    return 0;
}
```

稍微一算，$m^2t^2\le 50^2\times 500^2=6.25\times 10^8$。既然本题的时间限制为 $2$ 秒，那么常数较小或许可以通过……？但是瓶颈在计算 $c_{x,y}$ 上：

```cpp
for(int x=1;x<=t;++x)for(int y=1;y<=m*t;++y)
    for(int i=1;i<=min(m,y);++i)
        c[x][y]=(c[x][y]+f[x][i]*(ll)dp[t-x][y-i])%mod;
```

怎么这里必须要取模呀？！不妙不妙。不管了，先交一发试试。

[于是……](https://www.luogu.com.cn/record/223130160)

$$
\texttt{\color{darkblue}2.08s TLE}
$$

犹记得上次荣获 $1.04$ 倍时间限制还是[上次](https://www.luogu.com.cn/article/6m99bq62)，那么稍微卡卡不就过了？

可惜这次……快读没用了。怎么办呢？

$m^2t^2$ 次取模实在是太多，哪怕砍掉一半都可以使程序加速不少。

注意到每次 `c[x][y]` 的增量 `f[x][i]*(ll)dp[t-x][y-i]` 至多是 $(p-1)^2$（这里 $p=998244353$ 为模数），这样不取模地加 $8$ 次，再取一次模，`c[x][y]` 全程不超过 $p+8(p-1)^2=7971934291397443585<9223372036854775807=2^{63}-1$，没有溢出风险。这时，一个大幅优化常数的方法已经呼之欲出……

## 循环展开

举个例子：

```cpp
int calc(int n,int *x){
    int sum=0;
    for(int i=0;i<n;++i)sum+=x[i];
    return sum;
}
```

可以展开成这样：

```cpp
int calc(int n,int *x){
    int sum[4]={0,0,0,0},i;
    for(i=0;i<n-4;i+=4){
        sum[0]+=x[i];
        sum[1]+=x[i+1];
        sum[2]+=x[i+2];
        sum[3]+=x[i+3];
    }
    if(i<n)sum[0]+=x[i];
    if(i+1<n)sum[1]+=x[i+1];
    if(i+2<n)sum[2]+=x[i+2];
    if(i+3<n)sum[3]+=x[i+3];
    return sum[0]+sum[1]+sum[2]+sum[3];
}
```

为什么这样写会加速呢？因为这样 `sum[0...3]` 的计算是独立的，可以更好地激化 **CPU 并发**。更详细的解释可以参见 [[WC2017] 挑战](https://www.luogu.com.cn/problem/P4604) 的题解，以及 [OI-wiki](https://oi-wiki.org/lang/optimizations) 的一些讲解。

于是本题中我们可以类似地展开这段代码：

```cpp
for(int x=1;x<=t;++x)for(int y=1;y<=m*t;++y)
    for(int i=1;i<=min(m,y);++i)
        c[x][y]=(c[x][y]+f[x][i]*(ll)dp[t-x][y-i])%mod;
```

我们记 `sum[0...7]`，将 $i\bmod 8=j$ 的 $f_{x,i}g_{t-x,y-i}$ 记录在 `sum[j]` 里。（这里为了卡空间 `dp[i][j]` 即为 $g_{i,j}$。）

注意到 $m\le 50$，因此每个 `sum[j]` 至多被加 $\lceil\frac{m}{8}\rceil=7<8$ 次，因此累加 `sum[j]` 时**不用取模**。最后把 `sum[j]` 加在一起时，再对每个 `sum[j]` 取模即可。这样，不仅激化了 CPU 并发，并且总取模次数大大减少，于是可以[稳定通过](https://www.luogu.com.cn/record/223137543)。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200009
#define M 52
#define T 502
#define S 25002
#define pb push_back
#define ll long long
#define mod 998244353
int n,m,t,k,p,a,b,dep[N],cnt[N],dp[T][S*2],s[T][S*2],l,r,c[T][S],f[T][S],ans;
vector<int> v[N];
void dfs(int p,int f){
    ++cnt[dep[p]=dep[f]+1];
    for(int i:v[p])if(i!=f)dfs(i,p);
}
int main(){
    scanf("%d%d%d%d",&n,&m,&t,&k);p=m*t;
    for(int i=1;i<n;++i)scanf("%d%d",&a,&b),v[a].pb(b),v[b].pb(a);
    dfs(1,0);for(int i=1;i<=max(n,t+1);++i)cnt[i]+=cnt[i-1];
    dp[0][0]=1;for(int j=0;j<=p;++j)s[0][j]=1;
    for(int i=1;i<=t;++i){
        for(int j=0;j<=p;++j){
            l=max(j-m,0);r=min(j+m,p);
            dp[i][j]=s[i-1][r]-(l?s[i-1][l-1]:0);
            if(dp[i][j]<0)dp[i][j]+=mod;
            s[i][j]=(j?s[i][j-1]:0)+dp[i][j];
            if(s[i][j]>=mod)s[i][j]-=mod;
        }
        for(int j=1;j<=m;++j)f[i][j]=s[i-1][m-j];
    }
    for(int j=0;j<=(p<<1);++j)dp[0][j]=1,s[0][j]=j+1;
    for(int i=1;i<=t;++i)for(int j=0;j<=(p<<1);++j){
        l=max(j-m,0);r=min(j+m,p<<1);
        dp[i][j]=s[i-1][r]-(l?s[i-1][l-1]:0);
        if(dp[i][j]<0)dp[i][j]+=mod;
        s[i][j]=(j?s[i][j-1]:0)+dp[i][j];
        if(s[i][j]>=mod)s[i][j]-=mod;
    }
    for(int x=1;x<=t;++x)for(int y=1;y<=p;++y){
        r=min(m,y);static ll sum[8];
        sum[0]=sum[1]=sum[2]=sum[3]=sum[4]=sum[5]=sum[6]=sum[7]=0;
        for(int i=0;i<(r>>3);++i){
            sum[0]=sum[0]+f[x][i<<3|1]*(ll)dp[t-x][y-(i<<3|1)];
            sum[1]=sum[1]+f[x][i<<3|2]*(ll)dp[t-x][y-(i<<3|2)];
            sum[2]=sum[2]+f[x][i<<3|3]*(ll)dp[t-x][y-(i<<3|3)];
            sum[3]=sum[3]+f[x][i<<3|4]*(ll)dp[t-x][y-(i<<3|4)];
            sum[4]=sum[4]+f[x][i<<3|5]*(ll)dp[t-x][y-(i<<3|5)];
            sum[5]=sum[5]+f[x][i<<3|6]*(ll)dp[t-x][y-(i<<3|6)];
            sum[6]=sum[6]+f[x][i<<3|7]*(ll)dp[t-x][y-(i<<3|7)];
            sum[7]=sum[7]+f[x][(i+1)<<3]*(ll)dp[t-x][y-((i+1)<<3)];
        }
        for(int i=(r>>3<<3)+1;i<=r;++i)
            c[x][y]=(c[x][y]+f[x][i]*(ll)dp[t-x][y-i])%mod;
        for(int i=0;i<8;++i)c[x][y]=(c[x][y]+sum[i])%mod;
    }
    ans=((ll)dp[t][0])*n%mod;
    for(int x=1;x<=t;++x)for(int y=1;y<=p;++y)
        ans=(ans+min(cnt[x+1],k/y)*((ll)c[x][y]-c[x][y-1]+mod))%mod;
    printf("%d\n",ans);
    return 0;
}
```

## 卷积

$$
c_{x,y}=\sum_{i=1}^m f_{x,i}g_{t-x,y-i}
$$

这是一个卷积形式，可以写成

$$
c_{x,y}=\sum_{y=i+j} f_{x,i}g_{t-x,j}
$$

就是 $f_x$ 与 $g_{t-x}$ 的卷积了。使用 FFT 或 NTT 即可做到 $O(mt^2\log(mt))$。

虽然理论复杂度更优，但是由于 $m\le 50$，$t\le 500$，这个做法完全没有优势，不仅繁琐，而且常数大，还不易卡常，能不能过都成问题，配不上优美的题目名称。

## 整除分块

答案为

$$
\sum_{x=1}^t\sum_{y=1}^{mt}\min\{\lfloor\frac{k}{y}\rfloor,cnt_{x+1}\}(c_{x,y}-c_{x,y-1})
$$

突然注意到了 $\lfloor\frac{k}{y}\rfloor$ 并发现它至多只有 $O(\sqrt k)$ 种取值。又发现 $k\le 3\times 10^5$ 但是前面的推导中这个范围形同虚设（为什么不开到 $\ge 10^7$ 呢？），还发现 $mt\sqrt k$ 的复杂度应该挺对，看来整除分块的做法太真了。

但是直接整除分块好像不太行……

考虑代入 $c_{x,y}$。这个 $c_{x,y}-c_{x,y-1}$ 比较麻烦，我们只算前半：

$$
\sum_{x=1}^t\sum_{y=1}^{mt}\min\{\lfloor\frac{k}{y}\rfloor,cnt_{x+1}\}\sum_{i=1}^m f_{x,i}g_{t-x,y-i}
$$

交换和号：

$$
\sum_{i=1}^m\sum_{x=1}^t\sum_{y=1}^{mt}\min\{\lfloor\frac{k}{y}\rfloor,cnt_{x+1}\} f_{x,i}g_{t-x,y-i}
$$

现在令 $y-i=z$。

$$
\sum_{i=1}^m\sum_{x=1}^t\sum_{z=1-i}^{mt-i}\min\{\lfloor\frac{k}{z+i}\rfloor,cnt_{x+1}\} f_{x,i}g_{t-x,z}
$$

枚举 $i,x,\lfloor\frac{k}{z+i}\rfloor$。现在 $z$ 有两个区间限制，一个是自身的求和号，一个是 $\lfloor\frac{k}{z+i}\rfloor$ 的整除分块。前面的 $\min\{\lfloor\frac{k}{z+i}\rfloor,cnt_{x+1}\} f_{x,i}$ 全是定值，而 $\sum g_{t-x,z}$ 可以前缀和优化。

于是时间复杂度来到了 $O(n+mt^2+mt\sqrt k)$。

> 在这亭台回眸 千年后忆起你是谁  
> 只消月色隐约 便足以勾勒这是非  
> 待这回忆涌起 恍惚之间已下泪  
> 枫红十里长街 红帘后谁人蹙着眉  
> 遥梦桑竹桃源 轮回中曾道别的地点  
> 愿今生再相见 消融你眉间悲戚霜雪
