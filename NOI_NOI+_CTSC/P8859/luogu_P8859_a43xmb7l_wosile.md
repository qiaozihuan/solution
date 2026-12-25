对于 $type=1$ 的情况，容易发现一个排列 $P$ 的答案 $f(P)$ 就等于所有的不是前缀最大值的数的个数。这部分的 dp 非常简单。

对于 $type=2$ 的情况，不难发现一个圆排列 $P$ 的答案就是从其每一个位置开始遍历这个圆排列形成的排列的答案的最小值，称 $g_i$ 为从第 $i$ 个位置开始遍历圆排列形成的排列的前缀最大值个数（也就是 $n-f(P)$），那我们就要求出所有 $g$ 都满足 $g_i \le n-k$ 的 $P$ 的数量，减去所有 $g$ 都满足 $g_i \le n-k-1$ 的 $P$ 的数量。

不妨设 $P_1=n$。记 $pre_i$ 表示 $P_i$ 之前第一个比 $P_i$ 大的位置，那么对于所有 $i \in(pre_i,i]$ 之间的 $g_i$，$P_i$ 都是前缀最大值。

考虑从大到小往这个圆排列里面填数，每填一个数，这个排列都会被分成互不影响的两段，可以区间 dp（形如笛卡尔树）。记 $f_{i,j}$ 表示要求这段区间内对 $g$ 的贡献的最大值不超过 $i$，这段区间的长度为 $j$ 的填数的方案数，转移是简单的。时间复杂度 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k,type;
#define mod 1000000007
int ft[505],ift[505];
int qp(int x,int y){
    int ans=1;
    while(y){
        if(y&1)ans=1LL*ans*x%mod;
        x=1LL*x*x%mod;
        y>>=1;
    }
    return ans;
}
int C(int x,int y){
    if(y<0 || x<y)return 0;
    return 1LL*ft[x]*ift[y]%mod*ift[x-y]%mod;
}
int f[505][505];
void add(int &x,int y){
    (x+=y)%=mod;
}
int main(){
    ft[0]=1;
    for(int i=1;i<=500;i++)ft[i]=1LL*ft[i-1]*i%mod;
    ift[500]=qp(ft[500],mod-2);
    for(int i=500;i>=1;i--)ift[i-1]=1LL*ift[i]*i%mod;
    scanf("%d%d%d",&n,&k,&type);
    if(type==1){
        f[0][0]=1;
        for(int i=0;i<n;i++){
            for(int j=0;j<=i;j++){
                add(f[i+1][j],f[i][j]);
                add(f[i+1][j+1],1LL*f[i][j]*i%mod);
            }
        }
        printf("%d\n",f[n][k]);
    }
    else{
        for(int i=0;i<=n;i++)f[i][0]=1;
        for(int i=1;i<=n;i++){
            for(int j=1;j<n;j++){
                for(int d=0;d<j;d++)add(f[i][j],1LL*f[i-1][d]*f[i][j-d-1]%mod*C(j-1,d)%mod);
            }
        }
        printf("%d\n",(f[n-1-k][n-1]-f[n-k-2][n-1]+mod)%mod);
    }
    return 0;
}
```
