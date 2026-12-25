这道题目有点难想，配了图来讲解。

第一步，观察到第一次排序很特殊，所以枚举断点，两边排序。设新序列为 $q$。

对于期望题目，我们要知道下一步的状态是什么。显然我们不能直接以序列作为状态，考虑转化。已知排序后序列长这个样子。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/rwmkyboo.webp)

此时有两个非常特殊的点 $lmax$ 和 $rmin$，当 $lmax<rmin$ 时，这个序列就有序了，视为终止状态。否则考虑转移。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/4o70sr2e.webp)

当 $l$ 在图示范围内时是合法转移。此时相当于把断点移到了 $l$，此时左边的最大值不变，右边最小值增大了，但是 $q_l$ 要小于 $q_r$，于是转移式子就出来了。$r$ 的移动同理。
$$
f_{l,r}=\frac{1}{n} (\sum_{i=l}^{q_i<q_r}  f_{i+1,r} + \sum_{i=r}^{q_l<q_i} f_{l,i})+1
$$

第二个求和有自环，所以要移项消掉，于是转移变成：
$$
f_{l,r}=\frac{1}{n-1}(\sum_{i=l+1}^{q_i<q_r}  f_{i,r} + \sum_{i=r-1}^{q_l<q_i} f_{l,i}+n)
$$

我们又注意到两个求和中的 $i$ 是连续的一段，可以使用前缀和优化。于是我们定义两个前缀和数组 $suml_{l,r}$ 和 $sumr_{l,r}$，转移就是:

- $f_{l,r}=suml_{l+1,r}+sumr_{l,r-1}$
- $suml_{l,r}=suml_{l+1,r}+f_{l,r}$
- $sumr_{l,r}=sumr{l,r-1}+f_{l,r}$

于是可以写出 $O(n^3)$ 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int T,n,p[505],q[505],dp[505][505],suml[505][505],sumr[505][505];
const int mod=998244353;
int qp(int a,int b){
    int ans=1;
    while(b){
        if(b&1){
            ans=ans*a%mod;
        }
        a=a*a%mod;
        b>>=1;
    }
    return ans;
}
signed main(){
    cin>>T;
    while(T--){
        cin>>n;
        int inv=qp(n-1,mod-2),invn=qp(n,mod-2);
        int sum=0;
        for(int i=1;i<=n;i++){
            cin>>p[i];
            sum+=(p[i]==i);
        }
        for(int i=1;i<=n;i++){
            suml[n+1][i]=0;
            sumr[i][0]=0;
        }
        if(sum==n){
            cout<<"0\n";
            continue;
        }
        int ans=1;
        for(int i=1;i<n;i++){
            for(int j=1;j<=n;j++){
                q[j]=p[j];
            }
            sort(q+1,q+i+1),sort(q+i+1,q+n+1);
            for(int l=n;l>=1;l--){
                for(int r=1;r<=n;r++){
                    if(q[l]>q[r]){
                        dp[l][r]=suml[l][r]=sumr[l][r]=0;
                    }else{
                        dp[l][r]=((n+suml[l+1][r]+sumr[l][r-1])%mod)*inv%mod;
                        suml[l][r]=(suml[l+1][r]+dp[l][r])%mod;
                        sumr[l][r]=(sumr[l][r-1]+dp[l][r])%mod;
                    }
                }
            }
            ans=(ans+dp[i+1][i]+1)%mod;
        }
        cout<<ans*invn%mod<<"\n";
    }
    return 0;
}
```
