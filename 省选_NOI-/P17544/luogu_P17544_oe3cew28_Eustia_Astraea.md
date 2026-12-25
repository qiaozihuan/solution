# P17544 【JAG 2026 Summer Camp ＃2】 Two Greedy Customers 题解
## 题意简述
给定 $n$ 个物品和两个人的预算 $A,B$ ，第 $i$ 个物品有三个属性 $(c_i,u_i,v_i)$ ，分别表示该物品的花费、对 $A$ 的收益、对 $B$ 的收益。我们可以指定一种选择顺序；对于每个人，按顺序**独立地**考虑所有物品，如果剩余预算足够，那么就**一定**选择该物品并扣除相应花费，获得对应收益。目标是最大化两个人的收益之和。

$n \le 200$ ，$A,B,c_i \le 120$ 。

## 算法设计
首先观察性质：存在一种最优选择方案，可以将其排序成三段。
（1） $A,B$ 都选的物品。
（2） $A,B$ 中只有一个人选的物品。
（3） 两人都不选的物品。

这样的排序显然是存在的。把不选的物品扔到末尾不会影响答案；把都选的物品扔到开头，相当于提前扣除了都选物品的花费。对于一个只有一个人选的物品，如果提前扣除公共花费后买不起，而扣除前买得起，那么对称地，扣除前理应买不起两个都选的物品，矛盾。因此，剩下的部分可以安排为只有一个人选的物品。

先考虑一个人。假设一个人的最优选择集合是 $S=\{i_1,i_2,\dots,i_{|S|}\}$ ，那么我们可以把选中的物品按花费降序排列，把不选的物品放在后面，这样一定可以取到。证明如下：设 $W=\sum_{i\in S}a_i$ ，第一个物品显然取得到；对于后面的第 $i$ 个物品，只需证明 $W-\sum_{k=0}^{i-1}a_k\ge a_i$ ，移项即可证明。由于按花费降序排列，前 $i$ 个物品的总花费不超过 $W$ ，故剩余预算仍足够取第 $i$ 个物品。

推广到两个人的情况。我们依旧按花费降序排列，发现：**只有按花费降序排列，相邻物品才可能同时被 $A,B$ 选择**。证明：反设 $a_i<a_{i+1}$ ，不妨设 $A$ 选了 $a_i$ ，$B$ 选了 $a_{i+1}$ ，而 $a_{i+1}>a_i$ ，因此 $B$ 可以改选靠前且更小的 $a_i$ ，矛盾。因此，只有当 $a_i\ge a_{i+1}$ 时，$a_i$ 和 $a_{i+1}$ 才有可能被同时选择。这样保证了我们不会遗漏任何情况。

由以上分析，设 $dp_{i,j,k}$ 表示公共预算还剩 $i$ ，$A$ 的私有预算还剩 $j$ ，$B$ 的私有预算还剩 $k$ 时的最大总收益。记 $V=\min(A,B)$ 。初始化时枚举公共预算 $i$ ，令 $dp_{i,A-i,B-i}=0 \text{\;} (i \le V)$ 。

不把已经花费的预算作为状态，是因为直接枚举初始分配给两人的公共预算是很多的；但这些公共预算最终都会花完，即对应 $i=0$ 的状态。统一初始化可以省去枚举，最终状态也更简洁。

转移形式如下。
$dp_{i,j,k}=\max_{p=1}^n\begin{cases}
dp_{i+c_p,j,k}+u_p+v_p &\text{if\;} i+c_p \le V \\
dp_{i,j+c_p,k}+u_p  & \text{if\;} j+c_p \le A \text{\;and\;} k < c_p  \\
dp_{i,j,k+c_p}+v_p  & \text{if\;} k+c_p \le B \text{\;and\;} j < c_p
\end{cases}$

注意这些都是从不考虑第 $p-1$ 个物品的基础上转移过来的，本质是滚动数组，而不考虑当前物品相当于把当前物品扔到后面去了。

最后答案为 $ans=\max_{i\le A,j\le B}dp_{0,i,j}$ 。

时间复杂度为 $O(nV^3)$ ，空间复杂度为 $O(V^3)$ ，其中 $V=\min(A,B)\le 120$ 。
## 代码实现
~~~cpp
#include<bits/stdc++.h>
using namespace std;
#define i64 long long
const int N=210;
int n,A,B,c[N],p[N];
i64 u[N],v[N],ans=0,dp[N][N][N];
bool vis[N];
inline bool cmp(int x,int y){return c[x]>c[y];}
int main()
{
    cin>>n>>A>>B;
    for(int i=1;i<=n;i++) cin>>c[i]>>u[i]>>v[i];
    for(int i=1;i<=n;i++) p[i]=i;
    sort(p+1,p+1+n,cmp);
    memset(dp,-0x3f,sizeof(dp));
    for(int i=0;i<=min(A,B);i++) dp[i][A-i][B-i]=0;
    for(int x=1;x<=n;x++)
    {
        int i=p[x];
        i64 w=c[i];
        for(int W=0;W<=min(A,B);W++)
            for(int a=0;a+W<=A;a++)
                for(int b=0;b+W<=B;b++)
                {
                    if(W>=w) dp[W-w][a][b]=max(dp[W-w][a][b],dp[W][a][b]+u[i]+v[i]);
                    if(a>=w&&b<w) dp[W][a-w][b]=max(dp[W][a-w][b],dp[W][a][b]+u[i]);
                    if(b>=w&&a<w) dp[W][a][b-w]=max(dp[W][a][b-w],dp[W][a][b]+v[i]);
                }
    }
    i64 ans=0;
    for(int i=0;i<=A;i++)
        for(int j=0;j<=B;j++)
            ans=max(ans,dp[0][i][j]);
    cout<<ans;
    return 0;
}
~~~
