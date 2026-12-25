首先有朴素 DP $f_{l,r,t}$ 表示当前 $[l,r]$ 中的柿子没有被吃，A 和 B 吃完手中的柿子的时刻相差 $t$ 时 A 能吃到多少柿子。（注意 $t$ 可以取负数）

转移就是枚举先吃完的选择吃 $l$ 处的柿子还是吃 $r$ 处的。复杂度 $O(n^2W)$。

考虑特殊性质，发现 $|t|$ 似乎不是特别大，具体的，吃柿子时 $t$ 总是往靠近 $0$ 的一侧转移。

假设 $f_{1,x,t}$ 对应的 $|t|$ 最大值为 $t'$，则可以将 $f_{*,x,t}$ 的最大值分析到 $\max(t',w_x)$。

又因为此时 $w_x-w_{x-1}\le w_{x-1}$，因此可以归纳出 $f_{*,x,t}$ 的 $|t|$ 最大值不超过 $w_{x+1}$。（$x=n$ 除外）

考虑一般情况，发现在 $t$ 正负号变化前，先吃完的人不变，这段时间里选择的柿子一定是 $l$ 的一段前缀和 $r$ 的一段后缀。

因此，对于选 $r$ 的转移，我们把这部分改成选一段后缀，直到 $t$ 的正负性发生变化（注意考虑 $0$）。

这样就还能保证 $f_{*,x,t}$ 的 $|t|$ 最大值不超过 $w_{x+1}$。

选择的后缀长度可以直接预处理，复杂度 $O(nW)$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define mk make_pair
using namespace std;
using pii=pair<int,int>;
using ll=long long;
using i128=__int128_t;
const int mod=998244353;
//const int mod=11;
//const int mod=3011;
int qp(int a,int b){
    int x=1;
    for(;b;b>>=1,a=1ll*a*a%mod) if(b&1) x=1ll*x*a%mod;
    return x;
}
const int N=2050;
vector<int> f[N][N];vector<int> prv[N];
int n,a[N],sum[N];
int dfs(int l,int r,int dif){
    if(l>r) return 0;
    int vl=max(a[r],a[r+1]);
    if(f[l][r][dif+vl]!=-1) return f[l][r][dif+vl];
    int p=max(prv[r][abs(dif)],l-1);
    int s=sum[r]-sum[p];
    //cout<<l<<' '<<r<<' '<<dif<<' '<<p<<endl;
    if(dif>=0){
        f[l][r][dif+vl]=max(dfs(l+1,r,dif-a[l])+a[l],dfs(l,p,dif-s)+s);
    }else{
        f[l][r][dif+vl]=min(dfs(l+1,r,dif+a[l]),dfs(l,p,dif+s));
    }return f[l][r][dif+vl];
}
void slv(){
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) sum[i]=sum[i-1]+a[i];
    for(int i=1;i<=n;i++){
        prv[i].resize(sum[n]+10);
        for(int j=0;j<=sum[n];j++){
            if(j<=a[i]||i==1) prv[i][j]=i-1;else prv[i][j]=prv[i-1][j-a[i]];
        }
        for(int j=i;j<=n;j++){
            f[i][j].resize(2*max(a[j],a[j+1])+3,-1);
        }
    }
    int ans=dfs(1,n,0),sum=0;
    for(int i=1;i<=n;i++) sum+=a[i];
    cout<<ans<<' '<<sum-ans<<'\n';
}
int main(){
    //freopen("1.in","r",stdin);
    //freopen("1.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t=1;//cin>>t;
    while(t--) slv();
    cerr<<clock()*1.0/CLOCKS_PER_SEC<<endl;
    return 0;
}
```
:::
