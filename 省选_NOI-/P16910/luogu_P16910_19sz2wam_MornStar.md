## 鲜花

小份 [bloom](https://www.luogu.com.cn/problem/P16329)，几乎一样的思路。

## sol

考虑转化题意，我们先不管第一个操作，考察后两个操作的贡献，也就是 Sub5。

发现一个操作三会将最近一个操作二加入的数算入贡献，类似于括号匹配，于是题意转化为每个操作二加入一个带有权值的左括号，每个操作三加入一个右括号，于是总的贡献就是所有匹配的左括号的权值和。

这个时候我们可以把操作一也加进来，代表不加入括号序列，直接统计贡献。

于是有一个自然的想法，令 $dp_{i,j,k,l}$ 表示前 $i$ 个操作，弹出了 $j$ 个队列 $A$ 中的数，目前有 $k$ 个左括号，钦定其中**恰好**有 $l$ 个被匹配的方案权值和，提前计算贡献即可。

考虑到需要算贡献，所以还得维护一个 $cnt_{i,j,k,l}$ 代表此时的方案数。

但这个时候时间是 $O(n^4)$ 的，虽然常数比较小可能卡卡就过了，但我没试过。

考虑缩减状态，我们发现我们根本不在乎到底有几个左括号，我们在乎的是有没有钦定不能被匹配的左括号，所以改变状态为 $dp_{i,j,k,0/1}$ 代表前 $i$ 个操作，弹出了 $j$ 个队列 $A$ 中的数，有 $k$ 个左括号钦定被匹配，存不存在被钦定不匹配的左括号的方案权值和。

考虑转移：

对于操作一，我们可以直接加上贡献：

$$
dp_{i,j,k,x}\overset{+}\leftarrow dp_{i-1,j-1,k,x}+cnt_{i-1,j-1,k,x}\times a_j ,x\in\{0,1\}
$$

$$
cnt_{i,j,k,x}\overset{+}\leftarrow cnt_{i-1,j-1,k,x},x\in\{0,1\}
$$


对于操作三，因为贡献已经提前加上了，我们可以直接转移：

$$
dp_{i,j,k,x}\overset{+}\leftarrow dp_{i-1,j,k+1,x},x\in\{0,1\}
$$

$$
cnt_{i,j,k,x}\overset{+}\leftarrow cnt_{i-1,j,k+1,x},x\in\{0,1\}
$$

还要考虑到当前没有左括号可以匹配的情况，此时要求没有被钦定不匹配的左括号且 $k=0$，也就是栈里面没数了，有：

$$
dp_{i,j,0,0}\overset{+}\leftarrow dp_{i-1,j,0,0}
$$

$$
cnt_{i,j,0,0}\overset{+}\leftarrow cnt_{i-1,j,0,0}
$$

接着考虑第二个操作：

我们可以：

- 钦定这个左括号不被匹配，此时要求 $k=0$，否则不能使之前加进来的左括号被匹配：

$$
dp_{i,j,0,1}\overset{+}\leftarrow dp_{i-1,j-1,0,0}+dp_{i-1,j-1,0,1}
$$

$$
cnt_{i,j,0,1}\overset{+}\leftarrow cnt_{i-1,j-1,0,0}+cnt_{i-1,j-1,0,1}
$$

- 钦定这个左括号被匹配，同时也要考虑队列 $A$ 为空的情况：

$$
dp_{i,j,k,x}\overset{+}\leftarrow dp_{i-1,j-1,k-1,x}+cnt_{i-1,j-1,k-1,x}\times a_j ,x\in\{0,1\}
$$

$$
cnt_{i,j,k,x}\overset{+}\leftarrow cnt_{i-1,j-1,k-1,x},x\in\{0,1\}
$$

$$
dp_{i,n,k,x}\overset{+}\leftarrow dp_{i-1,n,k,x},x\in\{0,1\}
$$

$$
cnt_{i,n,k,x}\overset{+}\leftarrow cnt_{i-1,n,k,x},x\in\{0,1\}
$$

于是就做完了，答案即为：

$$
\sum_{j=0}^ndp_{m,j,0,0}+dp_{m,j,0,1}
$$

实现时可以考虑把 $dp$ 和 $cnt$ 压成一个 pair。

时间复杂度 $O(n^3)$。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0
#define NO() cout<<"NO\n",0
#define Yes() cout<<"Yes\n",0
#define No() cout<<"No\n",0
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
using ld=long double;
const int N=405,mod=998244353;
ll T,c,n,m,a[N],opt[N];
PLL dp[2][N][N][2];
int now=1,pre;
PLL operator+(PLL x,PLL y){return {(x.fi+y.fi)%mod,(x.se+y.se)%mod};}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
#ifndef ONLINE_JUDGE
    freopen("code.in","r",stdin);
    freopen("code.out","w",stdout);
#endif
    cin>>T>>c;
    while(T--){
        cin>>n>>m;memset(dp,0,sizeof(dp));
        for(int i=1;i<=n;i++)   cin>>a[i];
        for(int i=1;i<=m;i++)   cin>>opt[i];
        dp[pre][0][0][0]={0,1};
        for(ll i=1;i<=m;i++){
            for(int j=0;j<=min(n,i);j++){
                for(int k=0;k<=j;k++)   dp[now][j][k][0]=dp[now][j][k][1]={0,0};
            }
            for(int j=0;j<=min(n,i);j++){
                for(int k=0;k<=j;k++){
                    if(opt[i]&1){
                        for(int l=0;l<2;l++){
                            if(j)   dp[now][j][k][l]=dp[now][j][k][l]+dp[pre][j-1][k][l]+PLL{dp[pre][j-1][k][l].se*a[j]%mod,0};
                            if(j==n)    dp[now][j][k][l]=dp[now][j][k][l]+dp[pre][j][k][l];
                        }
                    }
                    if(opt[i]&2){
                        if(j&&!k)   dp[now][j][k][1]=dp[now][j][k][1]+dp[pre][j-1][k][1]+dp[pre][j-1][k][0];
                        for(int l=0;l<2;l++){
                            if(j&&k)    dp[now][j][k][l]=dp[now][j][k][l]+dp[pre][j-1][k-1][l]+PLL{dp[pre][j-1][k-1][l].se*a[j]%mod,0};
                            if(j==n)    dp[now][j][k][l]=dp[now][j][k][l]+dp[pre][j][k][l];
                        }
                    }
                    if(opt[i]&4){
                        for(int l=0;l<2;l++){
                            if(k!=j)    dp[now][j][k][l]=dp[now][j][k][l]+dp[pre][j][k+1][l];
                        }
                        if(k==0)    dp[now][j][k][0]=dp[now][j][k][0]+dp[pre][j][k][0];
                    }
                }
            }
            swap(now,pre);
        }
        ll ans=0;
        for(int i=0;i<=n;i++)   ans=(ans+dp[pre][i][0][0].fi+dp[pre][i][0][1].fi)%mod;
        cout<<ans<<"\n";
    }
}
```
