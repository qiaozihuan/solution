## 题意

给定一个集合，求每个子集所有元素之积的欧拉函数之和。

## 分析

我们显然可以利用欧拉函数的性质：

$$\varphi(n) = n\prod\limits_{p \mid n}(1-\frac{1}{p})$$

这告诉我们，当一个集合加上某个数 $u$ 时，其对应欧拉函数值所乘的系数取决于 $u$ 的质因子在原集合里是否出现过，因此直接考虑状压。

但直接状压显然不可行，$3000$ 以内的质数有 $430$ 个，状态数会达到天文数字了，所以我们需要考虑化简。

注意到 $u$ 的质因子中大于 $\sqrt{u}$ 的最多不超过一个，因此我们可以把 $u$ 拆成两部分，使 $u=a\cdot p$，其中 $p$ 为 $u$ 大于 $\sqrt{u}$ 的质因子（如果没有则为 $1$）。

由于 $u$ 大于 $\sqrt{u}$ 的质因子只有 $p$ 一个，因此 $a$ 的最大质因子一定不超过 $\sqrt{u}$，也就是不超过 $\sqrt{3000} \approx 55$，所以 $a$ 最多只有 $16$ 种质因子，因为 $2^{16}$ 只有仅仅 $65536$ 个状态，我们就可以直接状压了。

我们把每个数按 $p$ 分组，按组计算，这样就能保证大质因子相同的数都在同一个组里。

- 定义 $dp[0][m]$ 表示不包含当前数的大质因子的所有集合中，小质因子状态为 $m$ 的集合对应欧拉函数之和。
- 定义 $dp[1][m]$ 表示包含当前数的大质因子的所有集合中，小质因子状态为 $m$ 的集合对应欧拉函数之和。

这样，当我们处理到不同的大质因子时，把 $dp[1][m]$ 的答案累加到 $dp[0][m]$ 上，并把 $dp[1][m]$ 清空，然后简单转移一下就做出来了，其余细节见代码。

## 代码
代码虽然不够简洁，但易于理解。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int cnt=16;//前16个小质数
const int mod=998244353;
int pr[25]={0,2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53};
int n,dp[2][66005],tmp,ans;
int inv_[3005],rat[66005];//rat[m]=(m)/m
struct node{
    int val;//原始值
    int msk;//小质因子掩码
    int big;//大质因子部分
}a[2005];
bool cmp(node x,node y){
    return x.big<y.big;
}
int inv(int x,int b=mod-2){
    int res=1;
    while(b){
        if(b&1)res=res*x%mod;
        x=x*x%mod;
        b>>=1;
    }
    return res;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    for(int i=1;i<=3000;i++)
        inv_[i]=inv(i);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i].val;
        a[i].big=a[i].val;
        for(int j=1;j<=cnt;j++){
            while(a[i].big%pr[j]==0){
                a[i].big/=pr[j];
                a[i].msk|=(1<<(j-1));
            }
        }
        a[i].val/=a[i].big;//val现在只包含小质因子
    }
    sort(a+1,a+1+n,cmp);//按大质因子排序
    dp[0][0]=1;
    //预处理每个掩码对应的φ(m)/m
    for(int m=0;m<(1<<cnt);m++){
        rat[m]=1;
        for(int i=1;i<=cnt;i++)
            if(m&(1<<(i-1)))rat[m]=rat[m]*(pr[i]-1)%mod*inv_[pr[i]]%mod;
    }
    for(int i=1;i<=n;i++){
        if(a[i].big!=a[i-1].big){//大质因子变化时合并dp数组
            for(int m=0;m<(1<<cnt);m++){
                dp[0][m]=(dp[0][m]+dp[1][m])%mod;
                dp[1][m]=0;
            }
        }
        //状态转移：倒序遍历避免重复计算
        for(int m=(1<<cnt)-1;m>=0;m--){
            tmp=a[i].val*a[i].big;
            tmp=tmp*rat[(m|a[i].msk)^m]%mod;//乘以新增质因子的φ(p)/p
            dp[1][m|a[i].msk]=(dp[1][m|a[i].msk]+dp[1][m]*tmp%mod)%mod;
            if(a[i].big>1){//处理大质因子的贡献
                tmp=tmp*(a[i].big-1)%mod*inv_[a[i].big]%mod;
            }
            dp[1][m|a[i].msk]=(dp[1][m|a[i].msk]+dp[0][m]*tmp%mod)%mod;
        }
    }
    //最后再累加一遍
    for(int m=0;m<(1<<cnt);m++){
        dp[0][m]=(dp[0][m]+dp[1][m])%mod;
        ans=(ans+dp[0][m])%mod;
    }
    cout<<ans<<"\n";
    return 0;
}
```
