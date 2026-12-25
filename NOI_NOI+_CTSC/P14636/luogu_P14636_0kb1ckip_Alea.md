给定 $n$ 颗糖果的原价值 $a_i$，存在 $2^n$ 种方法将其定价为 $w_i=1$ 或者 $w_i=2$。现在，你需要求出，在按照 $a_i/w_i$ 进行排序后用 $m$ 块钱买糖，买到 $a_i$ 和最大的糖的方案总数。结果对 $998\,244\,353$ 取模。

~~如果这个题承接了上一个题，小 C 是如何将无限颗糖卖到有限颗糖的，他的顾客违背了数学规律。~~

---

:::info[特殊性质 A]{close}

特殊性质 A 太稀有了，所以我们看一看。

它的意思是：对于所有的 $i,a_i=C$。

:::

:::success[特殊性质 A 的解]{close}

这个性质意味着，无论我们怎么定价，都可以达到相同的价格。故而输出 $2^n$。

:::


::::info[$m=2$]{close}
对于所有情况，$m=2$。

:::info[提示 1]{close}
考虑将买东西的 $w$ 分类。
:::

:::info[提示 2]{close}
考虑什么时候不合法。
:::

:::info[提示 3]{close}
考虑贡献和统计方法。
:::

::::

::::success[$m=2$]{close}
这个时候，我们买东西仅有两种可能：用两个 $w_i=1$ 拼一个东西，或者直接用 $w_i=2$ 买。而，题目告诉我们，我们需要按照性价比购买。

由于将合法的方案计数非常恶心，因此我们计算不合法的情况。下文的答案都指的是**不合法的情况**，请读者注意。

参考 @[Xuan_tmp](https://www.luogu.com.cn/user/408557) 先生的[题解](https://www.luogu.com.cn/article/hqtoovwn)，我们将 $w_i=1$ 和 $w_i=2$ 的分类，分别将 $a_i$ **降序**塞进两个数组 $p_k$ 和 $q_k$ 之中。于是，我们有可能做到下面的两点：

1. 直接购买两个一块钱的糖果，总价格是 $p_1+p_2$。
2. 购买一个两块钱的糖果，总价格是 $q_1$。

那么当不合法时满足对于某个 $p$ 和 $q$，当且仅当 $q_1>p_1+p_2$ 且 $q_1<2p_1$。同时，倘若对 $a$ 排序并指定 $a_1=q_1$（显然当 $p_1=a_1$ 时可以满足一切情况），那么显然存在许多个 $a_i$ 满足 $a_1<2a_i$。对每个 $i$，我们考虑 $j>i$ 满足 $a_1>a_i+a_j$，这种情况对于答案的贡献是 $2^{n-j+1}$。把它们加起来就得到解。

:::warning[贡献为什么是这么大？]{close}
对于一个给定的 $i$ 已经满足了 $a_1<2a_i$，那么我们需要找到 $j>i$ 并且 $a_1>a_i+a_j$ 的个数。不难发现，对于可以满足上面条件的最小 $j$，$a_j$ 以后的所有 $j$ 都满足这个解。因此，可以被改动的变量个数是 $n-j+1$ 个，贡献即为 $2^{n-j+1}$。
:::

注意当 $a_i$ 变小时，$a_j$ 应当变大来得到解。这里可以应用一种类似于双指针的方式来得到解。

:::info[代码]{close}
这里仅保留单个求解部分。`pw[i]` 代表 $2^i$。
```cpp
ll solve(){
    cin>>n>>m;
    for(int i=1;i<=n;++i) cin>>a[i];
    sort(a+1,a+n+1,greater<int>());
    ll ans=0;
    int j=n+1;
    for(int i=2;i<=n;++i){
        if(a[1]==a[i]) continue;
        if(a[1]>=a[i]*2) break;
        while(j>1&&a[j-1]+a[i]<a[1]) --j;
        ans+=pw[n-j+1],ans%=Q;
    }
    return (pw[n]-ans+Q)%Q;
}
```
:::
::::

::::info[特殊性质 B]{close}

对于所有的 $i,a_i\geq 5\times 10^8$。**注意题目实际上给定了 $a_i\le 10^9$**。~~赛时没看见。~~

所以 $a_i$ 被限制在了 $(5\times 10^8,10^9]$ 之间。

:::info[提示 1]{close}
想想定价后会发生什么。策略会如何影响购买。
:::


:::info[提示 2]{close}
想想怎么分类。
:::

:::info[提示 3]{close}
想想怎么计数。
:::

::::

::::success[特殊性质 B 的解]{close}

我们考虑先将所有的 $w_i$ 设成 $1$，那么当我们把任意的某一件物品的 $w_i$ 设成 $2$ 时，它的性价比就跌成了 $(2.5\times 10^8,5\times 10^8]$ ，直接跑到了原序列的最后。（这里，我们仍然认为 $a_i$ 是**降序**的。）

我们仍然沿用 $m=2$ 时的 $p,q$，但是我们这次购买的范围不仅限于 $q_1$，我们设最后的可以买的 $w_i=2$ 糖果的价格为 $q_{i+1}$,且 $w_i=1$ 糖果是 $p_{j+1}$ 和 $p_{j+2}$，那么不合法的条件应当是 $q_i>p_{j+1}+p_{j+2}$ 且 $q_i<2p_{j+1}$。由于上面所述的原因，后面的条件永远都是成立的。因此，我们仅仅考虑怎么处理 $q_i>p_{j+1}+p_{j+2}$。

仿照 $m=2$ 时的性质，我们枚举所有的 $j>i$。此时，若使得 $k$ 最小，且满足 $a_i>a_j+a_k$，那么贡献就应当和 $2^{n-k+1}$ 有关。

你的预感是正确的，它应当是 $\binom{j-2}{m-i-1}2^{n-k+1}$。可是它是什么意思呢？

由于我们应当已经垄断了编号小于等于 $j$ 的糖果，同时
+ 对于 $1\leq h\leq i$ 的糖果，不论 $w_h$ 的值是多少都会买。
+ 对于 $w_i$，它一定等于 $2$，且必将被购买，因为这是我们假定的。
+ 对于 $i<h\leq j$ 的糖果，当 $w_h$ 的值是 $1$ 时才会买。

:::warning[为什么？]{close}
对于第三行，由于 $i<h\leq j$ 那么 $a_i>a_h\geq a_j$。由于 $a_i/2<a_j$，那么，当 $w_h=1$ 时 $a_h/w_h>a_i/2$，故性价比策略会让我们买 $w_h$。第一行类似。
:::
因此，我们一共有 $j$ 个糖果，我们可以令存在 $r$ 个糖果在 $1\leq h<i$ 的范围内，且贡献为 $2$，同时在 $i<h\leq j$ 的范围内，存在 $s$ 个糖果，满足各个的糖果的贡献为 $1$，那么
$$r+(i-1)+2+s=m$$
那么 $r+s=m-i-1$。现在，我们有 $j-2$ 颗糖果，在其中我们需要选择 $m-i-1$ 颗将贡献加上 $1$，那么它的结果就应当是 $\binom{j-2}{m-i-1}$。

:::info[代码]{close}
```cpp
ll solve(){
    cin>>n>>m;
    for(int i=1;i<=n;++i) cin>>a[i];
    sort(a+1,a+n+1,greater<int>());
    ll ans=0;
    for(int i=1;i<=n;++i){
        if(m-i-1<0) break;
        int k=n+1;
        for(int j=max(i+1,m-i+1);j<=n;++j){
            if(a[i]==a[j]) continue;
            while(k>1&&a[k-1]+a[j]<a[i]) --k;
            ans+=C[j-2][m-i-1]*pw[n-k+1]%Q,ans%=Q;
        }
    }
    return (pw[n]-ans+Q)%Q;
}
```
:::

::::

::::success[正解]

把 $a_i<2a_j$ 的条件加回来，这题就 A 了。

因此，对 $a$ 降序排序后，最终解应当是
$$\sum_{1\le i\le n}\sum_{\substack{i<j\le n\\a_i<2a_j}}\binom{j-2}{m-i-1}2^{n-k(i,j)-1}$$
其中函数 $k(i,j)$ 满足它是 $a_i-a_j>a_k$ 的最小 $k$。

:::info[代码]
```cpp
// 洛谷 p14636 - [NOIP2025] 清仓甩卖
// Alea
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll Q=998'244'353;
const int N=5e3+5;
ll C[N][N],pw[N];
void init(){
    C[0][0]=1,pw[0]=1;
    for(int i=1;i<N;++i){
        C[i][0]=C[i][i]=1;
        for(int j=1;j<i;++j){
            C[i][j]=(C[i-1][j]+C[i-1][j-1]);
            if(C[i][j]>Q) C[i][j]-=Q;
        }
        pw[i]=pw[i-1]*2;
        if(pw[i]>Q) pw[i]-=Q;
    }
}
int c,t,n,m,a[N],w[N];
ll solve(){
    cin>>n>>m;
    for(int i=1;i<=n;++i) cin>>a[i];
    sort(a+1,a+n+1,greater<int>());
    ll ans=0;
    for(int i=1;i<=n;++i){
        if(m-i-1<0) break;
        int k=n+1;
        for(int j=max(i+1,m-i+1);j<=n;++j){
            if(a[i]==a[j]) continue;
            if(a[i]>=a[j]*2) break;
            while(k>1&&a[k-1]+a[j]<a[i]) --k;
            ans+=C[j-2][m-i-1]*pw[n-k+1]%Q,ans%=Q;
            assert(i<=j&&j<=k);
        }
    }
    return (pw[n]-ans+Q)%Q;
}
int main(){
    init(),cin>>c>>t;
    while(t--) cout<<solve()<<endl;
    return 0;
}
```
:::
::::
