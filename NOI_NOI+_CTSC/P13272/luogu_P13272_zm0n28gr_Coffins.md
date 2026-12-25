首先考察操作的性质。

我们只保留会改变序列的操作，然后把相关的一组操作放在一起，那么我们会知道每组操作一定是从两边往中间操作到某个点上，证明显然可以反证一下。

那我们考虑一段序列 $t_1,t_2,...,t_k$ 在什么时候可以变成 $0,0,...,t_c-(t_{c-1}-t_{c-2}+t_{c-3}-...)-(t_{c+1}-t_{c+2}+t_{c+3}-...),...0,0$。

显然只需要保证从 $1$ 操作到 $c-1$ 是合法的，$k$ 操作到 $c+1$ 是合法的，最终剩下唯一的那个数字大于 0 即可。

于是我们考虑固定区间 $(i,j)$，那么显然我们可以通过预处理得到 $i$ 向后最远能操作到的位置 $r$ 以及 $j$ 向前最远能操作到的位置 $l$，我们不妨设 $s=a_j-a_{j-1}+a_{j-2}-...$，于是我们可以知道当 $s=0$ 且 $l\le r$ 时，区间可以被删空。当 $s>0$ 且 $l\le r$ 时可以只剩下满足 $k\in [l,r],k \bmod 2=j \bmod 2$ 的任意一个 $k$ 位置的数，$s<0$ 同理。

于是直接 dp 就可以完成第一问，复杂度 $O(n^2)$。

接下来第二问的话问题在于会算重。

注意到，我们把所有没有删空的 case 的一段可以分离出来的能直接删空的前缀和后缀分离出来，然后把所有相邻的删空的 case 的操作合并成同一段操作，这样得到的操作序列组是唯一的。

感性理解就是想让一个操作过剩余位置的数不变的话就要同时修改操作区间的两个端点，于是调整之后总有位置会变成 0 或从 0 变回去。

于是就可以直接 dp。

但是还有一个问题，我们要求出有哪些区间可以通过若干组全删操作来删空，这一部分直接做是 $O(n^3)$ 的。

考场上比较懒，直接 bitset 冲刺，结果真过了，跑的飞快，最慢点 1.9s。

于是最终复杂度 $O(\frac{n^3}w)$，跑的比一些 $O(n^2\log n)$ 快，绷不住了。
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int p=1e9+7;
const int N=5005;
const ll inf=1e18+7;
int n,o;ll a[N],b[N],c[N];
int p1[N],p2[N],p3[N],p4[N];
ll f1[N][N],f2[N][N];
bitset<N> g[N];
ll mn[2][N][N],pr[2][N];
ll pc[N],ic[N],pb[N];
ll ksm(ll a,ll b)
{
    ll ans=1;while(b)
    {
        if(b&1)ans=ans*a%p;
        a=a*a%p;b>>=1;
    }return ans;
}ll h[N][2];
void solve()
{
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=n;i++)cin>>b[i];
    for(int i=1;i<=n;i++)cin>>c[i];
    for(int i=1;i<=n;i++)
    {
        ll sum=0;p1[i]=n;
        for(int j=i;j<=n;j++)
        {
            sum=a[j]-sum;if(sum<0)
            {p1[i]=j-1;break;}
        }sum=0;p3[i]=n;
        for(int j=i;j<=n;j++)
        {
            sum=a[j]-sum;if(sum<=0)
            {p3[i]=j-1;break;}
        }
    }for(int i=n;i>=1;i--)
    {
        ll sum=0;p2[i]=1;
        for(int j=i;j>=1;j--)
        {
            sum=a[j]-sum;if(sum<0)
            {p2[i]=j+1;break;}
        }sum=0;p4[i]=1;
        for(int j=i;j>=1;j--)
        {
            sum=a[j]-sum;if(sum<=0)
            {p4[i]=j+1;break;}
        }
    }pc[0]=ic[0]=1;
    for(int i=1;i<=n;i++)
    {
        pb[i]=pb[i-1]+b[i];
        pc[i]=pc[i-1]*c[i]%p;
        ic[i]=ic[i-1]*ksm(c[i],p-2)%p;
        pr[0][i]=pr[0][i-1];
        pr[1][i]=pr[1][i-1];
        pr[i&1][i]=(pr[i&1][i]+ksm(c[i],p-2))%p;
        mn[0][i][i-1]=mn[1][i][i-1]=inf;
        for(int j=i;j<=n;j++)
        {
            mn[0][i][j]=mn[0][i][j-1];
            mn[1][i][j]=mn[1][i][j-1];
            mn[j&1][i][j]=min(mn[j&1][i][j],b[j]);
        }
    }
    for(int i=1;i<=n;i++)
    {
        ll sum=0;for(int j=i;j<=n;j++)
        {
            f1[i][j]=-inf;
            f2[i][j]=g[i][j]=0;
            sum=a[j]-sum;
            int l=max(p2[j],i),r=min(p1[i],j);
            if(l>r)continue;
            if(sum==0){g[i][j]=1;continue;}
            int c=j&1;if(sum<0)c^=1;
            f1[i][j]=pb[j]-pb[i-1]-mn[c][l][r];
            l=max(l,p4[j]),r=min(r,p3[i]);
            if(l>r)f2[i][j]=0;
            else f2[i][j]=pc[j]*ic[i-1]%p
            *(pr[c][r]+p-pr[c][l-1])%p;
        }
    }for(int k=1;k<n;k++)
    for(int i=1;i<=n;i++)
    if(g[i][k])g[i]|=g[k+1];
    for(int i=0;i<=n;i++)h[i][0]=h[i][1]=-inf;
    h[0][1]=0;for(int i=1;i<=n;i++)
    {
        ll x=max(h[i-1][1],h[i-1][0]),y=h[i-1][1];
        for(int j=i;j<=n;j++)
        {
            h[j][1]=max(h[j][1],x+f1[i][j]);
            if(g[i][j])h[j][0]=max(h[j][0],y+pb[j]-pb[i-1]);
        }
    }cout<<max(h[n][0],h[n][1])<<' ';
    for(int i=0;i<=n;i++)h[i][0]=h[i][1]=0;
    h[0][1]=1;for(int i=1;i<=n;i++)
    {
        ll x=(h[i-1][1]+h[i-1][0])%p,y=h[i-1][1];
        for(int j=i;j<=n;j++)
        {
            h[j][1]=(h[j][1]+x*f2[i][j])%p;
            if(g[i][j])h[j][0]=(h[j][0]+y*pc[j]%p*ic[i-1])%p;
        }
    }cout<<(h[n][0]+h[n][1])%p<<'\n';
}
int main()
{
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t;cin>>o>>t;while(t--)solve();return 0;
}

```
