艰难地写完这道题，这题细节很多，每一步都是想到了，但想到的不全对，所以写个题解巩固一下记忆。

### DP 状态：

我看完题面，就想到了状态：

$dp[i][j]$ 表示有 $j$ 个 $i$ 子树外的球进入了 $i$ 的子树的方案数。

但这个状态太模糊了，这 $j$ 个球是否有先后顺序？子树内其他的球与这 $j$ 个球是否有先后顺序？这也导致我一开始写了很久没有写对转移方程。

于是我们把状态定义得再精确一点：

$dp[i][j]$ 表示有 $j$ 个 $i$ 子树外的球进入了 $i$ 的子树的方案数，其中 $j$ 个球视作相同，无先后顺序之分，但子树内的球有先后顺序。

之所以这样定义是因为当这 $j$ 个球在其他点的子树内时会被计算顺序，故在当前 $i$ 的子树内不计算顺序，这样保证了方案计算不重不漏。

### 转移方程

我一开始觉得 $i$ 是父亲的左儿子还是右儿子不影响答案，但其实这会影响答案，因为子树外的 $j$ 个球进入 $i$ 的方向是确定的，所以转移的时候也要分类讨论。

先来看 $i$ 是左儿子的情况吧，右儿子其实同理。

我又想着是不是要枚举进入左儿子的球的数量，但发现这样是有问题的，因为你不知道在 $i$ 的球和这 $j$ 个球分别进入了左儿子多少个，也就没办法计数。

所以枚举在 $i$ 的球进入左儿子的数量，设其为 $k$，$i$ 的左儿子是 $lt$，右儿子是 $rt$。

又设在 $i$ 的球有 $cnt_i$ 个，$siz$ 表示子树大小，$sum$ 表示子树内已有的球的个数，

那么进入左子树的在 $i$ 子树外的球就有 $outside=\min \{j,siz[lt]-sum[lt]\}$ 个。

加上进入左子树的 $j$ 个小球，进入左子树的球一共有 $res=j+outside$ 个。

所以左子树的方案就有 $dp[lt][res] \times A_{res}^{j} $，

进入右子树或停留在 $i$ 的方案就有 $dp[rt][j+cnt_i-res-flag] \times A_{i+cnt_i-res}^{cnt_i-j} $。

其中 $flag$ 是 $i$ 子树是否放满，因为放满的话会有一个球在 $i$ 的位置，所以进入右子树的球数量就要减一。

再乘上位置在 $i$ 的小球中选出 $k$ 个进入左子树的方案 $C_{cnt_i}^k$，总的方案数就是：

$$dp[lt][res] \times A_{res}^{j} \times dp[rt][j+cnt_i-res-flag] \times A_{i+cnt_i-res}^{cnt_i-j} \times C_{cnt_i}^k$$

$i$ 作为右儿子的方程就留给读者自行推导，加深记忆，实在没有头绪可以看代码。

#### 代码

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N=4e3+10;
const int mod=1e9+7;
int jc[N],inv[N];
int C(int x,int y)
{
    if(x<y||x<0||y<0) return 0;
    return jc[x]*inv[y]%mod*inv[x-y]%mod;
}
int A(int x,int y)
{
    if(x<y||x<0||y<0) return 0;
    return jc[x]*inv[x-y]%mod;
}
int dp[N][N]; //有j个i子树外的小球掉进i的子树，并且j个小球没有区别时的方案数
int cnt[N];
int lt[N],rt[N];
int siz[N],sum[N];
void dfs(int x,bool flag)
{
    if(!x) return ;
    dfs(lt[x],0),dfs(rt[x],1);
    siz[x]=siz[lt[x]]+siz[rt[x]]+1;
    sum[x]=sum[lt[x]]+sum[rt[x]]+cnt[x];
    if(flag==0)
    {
        for(int i=0;i<=siz[x]-sum[x];i++) //枚举外面调进来的球
            for(int j=0;j<=min(cnt[x],siz[lt[x]]-sum[lt[x]]);j++) //枚举投放点为x的球中掉到左边的球
            {
                int res=min(i,siz[lt[x]]-sum[lt[x]]-j); //有这些子树外的球落在左边
                res+=j; //有这些球落在左边
                dp[x][i]=(dp[x][i]+C(cnt[x],j)*dp[lt[x]][res]%mod*dp[rt[x]][i+cnt[x]-res-(i==siz[x]-sum[x])]%mod*A(res,j)%mod*A(i+cnt[x]-res,cnt[x]-j))%mod;
            }
    }
    else
    {
        for(int i=0;i<=siz[x]-sum[x];i++) //枚举外面调进来的球
            for(int j=0;j<=min(cnt[x],siz[rt[x]]-sum[rt[x]]);j++) //枚举投放点为x的球中掉到右边的球
            {
                int res=min(i,siz[rt[x]]-sum[rt[x]]-j); //有这些子树外的球落在右边
                res+=j; //有这些球落在右边
                dp[x][i]=(dp[x][i]+C(cnt[x],j)*dp[lt[x]][i+cnt[x]-res-(i==siz[x]-sum[x])]%mod*dp[rt[x]][res]%mod*A(res,j)%mod*A(i+cnt[x]-res,cnt[x]-j))%mod;
            }
    }
    // cout<<"begin"<<' '<<x<<endl;
    // for(int i=0;i<=siz[x]-sum[x];i++) cout<<dp[x][i]<<' ';
    // cout<<endl; 
}
signed main()
{
    // freopen("1.in", "r", stdin);
    // freopen("1.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int n,k;
    cin>>n>>k;
    jc[0]=jc[1]=inv[0]=inv[1]=1;
    for(int i=2;i<=n;i++) jc[i]=jc[i-1]*i%mod;
    for(int i=2;i<=n;i++) inv[i]=mod-mod/i*inv[mod%i]%mod;
    for(int i=2;i<=n;i++) inv[i]=inv[i-1]*inv[i]%mod;
    for(int i=1;i<=k;i++)
    {
        int x;
        cin>>x;
        cnt[x]++;
    }
    dp[0][0]=1;
    for(int i=1;i<=n;i++) cin>>lt[i]>>rt[i];
    dfs(1,0);
    cout<<dp[1][0];
    return 0;
}
```
