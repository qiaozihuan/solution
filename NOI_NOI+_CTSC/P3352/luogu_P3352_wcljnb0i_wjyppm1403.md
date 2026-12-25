需要把这些序列大小要整合到一起，不然不知道用什么处理？

笛卡尔树？bro 有点难。咱们还是考虑 01 序列怎么做吧。

首先没有概率，就是纯纯的求方案数乘上权值。考虑值域为 $\{0,1\}$ 的时候怎么做，不难发现对答案造成贡献必定是 $0$ 段和 $1$ 段合并，并且发现 $0$ 段必定会被 $1$ 段给包夹（边界位置设置为 $1$)。考虑到每次操作 $1$ 段大小单调不降，$0$ 段大小单调不升，我们考虑 DP 主体应该为 $0$ 段，有状态 $f(i,l,r)$ 表示 $i$ 操作后 $0$ 段缩小到 $[l,r]$ 的方案数，有转移：

$$dp[i][l][r]\leftarrow\begin{cases}dp[i-1][l][r]\cdot\frac{l(l+1)+(n-r+1)(n-r+2)+(r-l)(r-l-1)}{2} & \text{QwQ}\\dp[i-1][l'][r]\cdot l' & l'<l \\ dp[i-1][l][r']\cdot (n-r'+1) & r'> r\end{cases}$$

不难发现可以用前缀和优化转移，时间复杂度 $O(n^2q)$，拓展到一般序列上我们把 $w$ 的贡献拆为 $\max a_{i}-\max_{i=0}^{\max a_{i}} [w<i]$，即把所有 $\ge i$ 的位置标为 1，把所有 $<i$ 的位置标为 0。此时我们就可以算出每一个位置 $<i$ 的方案数，时间复杂度 $O(n^3q)$，数据随机可过。

显然太吃运气了，考虑优化，发现所有的 dp 值的转移柿子都完全一致，所以我们可以把所有初始值放到同一个 dp 数组里面，然后进行一次整体的 dp，就可以求出答案。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int MN=520,MOD=1e9+7,INV2=500000004;
struct Node{
    int v,id;
}a[MN];
int n,q,ans[MN],f[MN][MN],s1[MN][MN],s2[MN][MN],v[MN];

int ksm(int a,int b){
    int ret=1;
    while(b){
        if(b&1) ret=ret*a%MOD;
        a=a*a%MOD;
        b>>=1;
    }
    return ret;
}

int w(int l,int r){
    return (l*(l+1)%MOD+(n-r+1)*(n-r+2)%MOD+(r-l-1)*(r-l)%MOD)*INV2%MOD;
}

bool cmp(Node x,Node y){
    return x.v<y.v;
}

signed main(){
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        cin>>a[i].v;
        a[i].id=i;
    }
    sort(a+1,a+1+n,cmp);
    v[n+1]=1;
    for(int i=n;i>=1;i--){
        int lst=0;
        v[a[i].id]=1;
        for(int j=1;j<=n+1;j++){
            if(v[j]){
                f[lst][j]+=a[i].v-a[i-1].v;
                lst=j;
            }
        }
    }
    ans[1]=a[n].v*ksm(n*(n+1)%MOD*INV2%MOD,q);
    for(int i=2;i<=n;i++) ans[i]=ans[1];
    for(int i=1;i<=q;i++){
        for(int j=0;j<=n;j++){
            for(int k=n+1;k>j+1;k--){
                if(j){
                    s1[j][k]=(s1[j-1][k]+f[j][k]*j%MOD)%MOD;
                }else s1[j][k]=f[j][k]*j%MOD;
                if(k<=n){
                    s2[j][k]=(s2[j][k+1]+f[j][k]*(n-k+1)%MOD)%MOD;
                }else s2[j][k]=(f[j][k]*(n-k+1)%MOD)%MOD;
            }
        }
        for(int j=0;j<=n;j++){
            for(int k=j+2;k<=n+1;k++){
                f[j][k]=f[j][k]*w(j,k)%MOD;
                if(j){
                    f[j][k]=(f[j][k]+s1[j-1][k])%MOD;
                }
                if(k<=n) f[j][k]=(f[j][k]+s2[j][k+1])%MOD;
            }
        }
    }
    for(int i=0;i<=n;i++){
        for(int j=i+2;j<=n+1;j++){
            for(int k=i+1;k<j;k++){
                ans[k]=(ans[k]-f[i][j]+MOD)%MOD;
            }
        }
    }
    for(int i=1;i<=n;i++) cout<<ans[i]<<' ';
    return 0;
}
```
