/ll /oh [rating](https://www.zhengruioi.com/problem/3723) 掉光光，如此水平何以 noip？？

---

注意到，一定存在一个最优解所有同色边一定是一个连通块。

证明，考虑某最优解同色边是两个连通块，那么选一个连通块不动，另一个连通块和周围的颜色融合在一起，显然不会影响合法性也不会减少颜色种数。

于是剩下的我们可以考虑树形 dp，设 $dp_{x,i}$ 为只考虑以 $x$ 为根的子树然后以 $x$ 为一端可以向下延展的最长坏路径不超过 $i$ 的最优答案。

转移的话，枚举当前点的 $i$，显然所有满足向下延展的 $i'$ 超过了 $k-i$ 那么就必须和达到 $i$ 的 $i'$ 向上的这个父边同色，然后 $i'$ 不能超过枚举的 $i$。这个可能会对不满足条件但算进来的解（也就是所有点的 $i'$ 都不足 $i$）判的过严，不过显然不影响整体的答案。

不妨先讨论如果令父边和子树内颜色均不同的情况，那么我们对儿子也进行一轮 dp，每次处理前缀存在要求同色点和不存在同色点的最优解，这个可以简单的递推处理，然后把是否有同色点写进状态是因为同色点的贡献要扣掉 $1$ 个计入进去，但是总共贡献还要加回来 $1$ 个颜色，这样才可以方便判断这个贡献。

然后是讨论如果允许父边和子树内颜色相同的情况，此时最优解肯定是 ban 掉最大深度的那个颜色，原先转移的时候直接把考虑了这种情况的贡献到状态里就可以了，前面的转移并不依赖这俩不同。不过前面的转移是存的包括了父边贡献的结果，所以这里其实一样做就是对的，前面的父边相同的 dp 这里是可以沿用的。

于是问题就变成加上这个父边 ban 的功能以后咋做，显然的这个 ban 一定会 ban 到同色的那一批东西头上，于是我们相当于要在 dp 状态里再塞一个低于 $i-k$ 的东西表示 ban 了以后的最深点，在枚举 $i$ 的同时枚举这个东西，记为 $j$，然后再枚举儿子以及儿子的取值即可。

转移的话，依然是做一个 dp，和上面的东西是同理的，多的这一轴限制只是让低于 $i-k$ 的部分可选的候选砍掉了一些，除了关于父边贡献的统计没有啥实际改变，然后得到的结果贡献到 $dp_{x,j}$ 里。

然后你发现这个东西复杂度是 $O(nk^3)$ 的，不可能通过了。不过实际上每个儿子的枚举取值本质是求前后缀 $\max$，优化一下就是 $O(nk^2)$ 的，于是做完了。

空间复杂度的话每个点只有 $k$ 个信息，然后 dfs 里面辅助转移的那个递推可以滚动数组，于是是 $O(nk)$ 的。

---

写挂调一百万年的是铝砼。

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 100005
using namespace std;
vector<int>ve[N];
int dp[N][35];
int n,k;
int ret;
void dfs(int x,int fa){
    for(int i:ve[x])
    if(i!=fa)dfs(i,x);
    for(int op=0;op<k;op++){
        int dp0=0,dp1=-1;
        for(int i:ve[x])
        if(i!=fa){
            int mx0=dp0,mx1=dp1;
            for(int op2=0;op2<=op;op2++)
            if(op2+op>=k)mx1=max(mx1,max(dp0,dp1)+dp[i][op2]-1);
            else mx0=max(mx0,dp0+dp[i][op2]),mx1=max(mx1,dp1+dp[i][op2]);
            dp0=mx0;
            dp1=mx1;
        }
        dp[x][op+1]=max(dp[x][op+1],max(dp0,dp1+1)+(fa!=0));
        for(int j=0;j<op;j++){
            dp0=0,dp1=-1;
            for(int i:ve[x])
            if(i!=fa){
                int mx0=dp0,mx1=dp1;
                mx0=dp0+dp[i][min({op,k-op-1,j})];
                mx1=max(max(dp0,dp1)+dp[i][op]-1,dp1+dp[i][min({op,k-op-1,j})]);
                dp0=mx0;
                dp1=mx1;
            }
            dp[x][j+1]=max(dp[x][j+1],max(dp0,dp1+1));
        }
    }
    for(int op=1;op<=k;op++)
    dp[x][op]=max(dp[x][op],dp[x][op-1]);
}
signed main(){
    cin>>n>>k;
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        ve[u].push_back(v);
        ve[v].push_back(u);
    }
    dfs(1,0);
    cout<<dp[1][k];
    return 0;
}
// 最上階に君が一人
// 揺れる影がずっとずっと
//「ずっと　僕らの愛はもう
// 見つかりはしないでしょう」
```
