发现直接统计有多少操作序列在最后一步刚好删成非降不好统计，于是考虑删成非降但不是刚好删成非降的操作序列有多少，再从所有删成非降的操作序列里面减掉。

显然，如果一个操作序列删成了非降但不是在最后一步才删成了非降，那么他倒数第二步就已经删成了非降。同时，每一个已经删成非降的操作序列（无论是否刚好删成非降）再删一步都是一个一定不刚好删成非降的操作序列。也就是说，所有删成非降的操作序列多删一步和所有不在答案里的删成非降的操作序列一一对应。

考虑设 $f_{i,j}$ 表示以 $a_i$ 为结尾的非降的长度为 $j$ 的子序列个数，则删剩这样的子序列有 $f_{i,j}\times (n-j)!$ 种方案，对应的多删一步的子序列有 $j\times f_{i,j}\times (n-j)!$ 种方案，相减即可。

$f_{i,j}$ 的转移可以通过树状数组实现，注意离散化。时间复杂度 $O(n^2 \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,a[2005];
#define mod 1000000007
int f[2005][2005],c[2005][2005];
int dc[2005];
// fenwick tree
void add(int x,int y,int val){
    for(;y<=n;y+=y&-y){
        c[x][y]=(c[x][y]+val)%mod;
    }
}
int qry(int x,int y){
    int ans=0;
    for(;y;y-=y&-y){
        ans=(ans+c[x][y])%mod;
    }
    return ans;
}
int ft[2005];
typedef long long ll;
int main(){
    scanf("%d",&n);
    ft[0]=1;
    for(int i=1;i<=n;i++)ft[i]=(ll)ft[i-1]*i%mod;
    for(int i=1;i<=n;i++)scanf("%d",&a[i]);
    for(int i=1;i<=n;i++)dc[i]=a[i];
    sort(dc+1,dc+n+1);
    int len=unique(dc+1,dc+n+1)-dc-1;
    for(int i=1;i<=n;i++)a[i]=lower_bound(dc+1,dc+len+1,a[i])-dc;
    f[0][0]=1;
    for(int i=1;i<=n;i++)for(int j=i;j>=1;j--){
        f[i][j]=qry(j-1,a[i])+(j==1);
        add(j,a[i],f[i][j]);
    }
    int sum=0;
    for(int i=0;i<=n;i++)for(int j=0;j<=i;j++){
        sum=(sum+(ll)f[i][j]*ft[n-j]%mod)%mod;// 总非降方案数
        sum=(sum-(ll)f[i][j]*ft[n-j]%mod*j%mod+mod)%mod;// 多余的非降方案数
    }
    printf("%d\n",sum);
    return 0;
}
```
