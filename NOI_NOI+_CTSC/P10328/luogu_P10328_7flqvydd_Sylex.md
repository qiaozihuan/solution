## [题解] 卡牌游戏

[P10328 [UESTCPC 2024] 卡牌游戏 - 洛谷](https://www.luogu.com.cn/problem/P10328)

## 题意

每张牌有颜色和数字，它们都是 $[1,n]$ 的整数，定义一张牌的编号为：$(\text{颜色}-1)\times n+\text{数字}$。

编号为 $i$ 的牌有 $a_i$ 张，价值为 $b_i$。

进行 $k$ 轮游戏，每轮游戏都会从剩余牌中**等概率随机**抽取一张牌 $A$，然后将 $A$ **以及**手牌中与 $A$ 颜色或数字相同的牌放回牌堆（如果不存在，保留 $A$）。

累计每轮手牌的价值，问 $k$ 轮后的期望累计和是多少。

$n\le 4$，$k\le 10^9$。

## 思路

形式化一下，设随机变量 $V_i$ 表示第 $i$ 轮的价值和，问题即：$E[V_1+V_2+\cdots+V_k]$。

根据期望的线性性，这等价于 $E[V_1]+E[V_2]+\cdots+E[V_k]$。

考虑如何求 $E[V_t]$。设 $p_t[S]$ 表示第 $t$ 轮手牌为 $S$ 的概率，$v[S]$ 表示手牌 $S$ 的价值和，那么 $E[V_t]=\sum\limits_S p_t[S]v[S]$。

> 关键观察：$S$ 的情况其实很少，最多 $209$ 种。

:::info[证明]

手牌中不能出现相同颜色或相同数字的牌，这等价于在一个 $n\times n$ 的网格上约束每一行每一列只能放一个子。

设放了 $m$ 个子，总共的方案数就是：$\sum C^n_mA^n_m$。组合意义一下，$A^n_m=C^n_m\times m!$，即 $\sum {C^n_m}^2m!$，代入算一下得到 $209$。

:::

此时直接概率 dp 推 $p_t[S]$ 的话能得到一个 $O(cn^3k)$ 的做法，$c$ 表示 $S$ 的种类数。

不难想到使用矩阵快速幂加速 dp。令 $P_{S,T}$ 表示一轮从 $S$ 变为 $T$ 的概率是多少，枚举 $S$ 可以 $O(cn^3)$ 求出矩阵。

记 $A_t$ 表示第 $t$ 轮的累计期望和，那么有：$A_t=A_{t-1}+\sum\limits_S p_t[S]v[S]$。

注意到，期望的计算公式和矩阵乘法有代数相似。所以我们添加一维，把 $A$ 当作状态。

在矩阵中，只能用 $p_{t-1}[S]$ 来转移。也就是 $A_t=A_{t-1}+\sum\limits_S\sum\limits_T p_{t-1}[S]P_{S,T}v[T]$，转移系数为：$\sum\limits_T P_{S,T}v[T]$。

总时间复杂度 $O(2^{n^2}+cn^3+c^2+c^3\log k)$。

## 实现

用二进制处理牌集合会容易很多。

用 $S[i]$ 表示第 $i$ 种合法手牌集合，$ban[i]$ 表示与第 $i$ 种牌冲突的有哪些牌。

:::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;

using vi = vector<int>;
using M = vector<vi>;

const int mod=998244353;
const int c=209;

M operator * (M a, M b) 
{
    M res(c+5,vi(c+5));
    for(int i=0;i<=c;i++)
    {
        for(int k=0;k<=c;k++)
        {
            for(int j=0;j<=c;j++)
            {
                res[i][j]=(res[i][j]+1ll*a[i][k]*b[k][j]%mod)%mod;
            }
        }
    }
    return res;
}

vi operator * (vi v, M a)
{
    vi res(c+5);
    for(int i=0;i<=c;i++)
    {
        for(int j=0;j<=c;j++)
        {
            res[j]=(res[j]+1ll*v[i]*a[i][j]%mod)%mod;
        }
    }
    return res;
}

int inv(int x)
{
    int a=x,b=mod-2,res=1;
    while(b)
    {
        if(b&1) res=1ll*res*a%mod;
        b>>=1;
        a=1ll*a*a%mod;
    }
    return res;
}

M qpow(M a,int b)
{
    M res(c+5,vi(c+5));
    for(int i=0;i<=c;i++) res[i][i]=1;
    while(b)
    {
        if(b&1) res=res*a;
        a=a*a;
        b>>=1;
    }
    return res;
}

int main()
{
    ios::sync_with_stdio(0),cin.tie(0);
    int n,k,tot=0; cin>>n>>k;
    vi a(n*n),b(n*n); // 0-index
    for(int i=0;i<n*n;i++) cin>>a[i],tot+=a[i];
    for(int i=0;i<n*n;i++) cin>>b[i];

    // 处理出 ban[i]
    vi ban(n*n);
    for(int i=0;i<n*n;i++)
    {
        int x=i/n,y=i%n; 
        for(int j=0;j<n;j++) ban[i]|=(1<<j+x*n); // 同一行
        for(int j=0;j<n;j++) ban[i]|=(1<<y+j*n); // 同一列
    }

    // 处理出合法手牌集合和合法手牌集合价值
    int cnt=0,m=1<<n*n;
    vi S(c),v(c),ref(m+5);
    for(int i=0;i<m;i++)
    {
        int s=0,flag=1;
        for(int j=0;j<n*n;j++)
        {
            if(!(i>>j&1)) continue ;
            if(a[j]==0|| (i&ban[j]) != (1<<j) ) flag=0;
            s=(s+b[j])%mod;
        }
        if(!flag) continue ;
        S[cnt]=i; v[cnt]=s; ref[i]=cnt;
        cnt++;
    }

    // 处理出转移矩阵
    M mat(c+5,vi(c+5));
    mat[c][c]=1;
    for(int i=0;i<c;i++)
    {
        int s=S[i],sum=tot-__builtin_popcount(s);// 自由的牌数
        for(int j=0;j<n*n;j++)
        {
            int p=1ll*(a[j]-(s>>j&1))*inv(sum)%mod; // 抽出第 j 种牌的概率

            int t=s-(s&ban[j]);
            if(!(s&ban[j])) t|=(1<<j); // 无冲突，保留

            mat[i][ref[t]]=(mat[i][ref[t]]+p)%mod;
            mat[i][c]=(mat[i][c]+1ll*p*v[ref[t]]%mod)%mod;
        }
    }

    // 矩阵快速幂
    vi ans(c+5); ans[0]=1;
    ans=ans*qpow(mat,k);
    cout<<ans[c];
}
```

:::
