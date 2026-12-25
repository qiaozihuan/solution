### DP
用 $dp_{i,j}$ 来表示当前考虑了前 $i$ 个宿舍，当前连续 $j$ 个宿舍的灯亮大于 $b$。

我们可以得到以下转移方程：

当 $1 \le j \le a-1$ 时：
$$dp_{i,j}=dp_{i-1,j-1} \times (r_i - \max(b,l_i-1))$$

当 $j=0$ 时：
$$dp_{i,0}=\Sigma_{j=0}^{a-1}(dp_{i-1,j} \times (\min(b,r_i)-l_i+1))$$

### 优化
#### 滚动数组(但是加了线段树之后没用上)
如果我们之间开 $dp$ 数组，大小为 $n^2$，不满足数据范围。

观察到 $dp$ 转移方程中，当前宿舍的方案数只需由前一个宿舍的方案数与当前宿舍的有关信息即可得到。与再往前的宿舍无关，因此我们可以使用滚动数组。

#### 线段树优化
对于 $1 \le j \le a-1$ 时，我们发现转移过程中相乘的值都相等，可以转换成区间乘。

对于 $j=0$ 时，我们则需要维护区间和。

另外，我们发现第一个方程中 $j$ 的状态由 $j-1$ 转移得到。第二个方程又新加入了一个状态。在线段树上的体现就是整体向后移，最后一个状态删去，又在最前面加上一个值。

实现的时候可以定义两个指针，表示计算得到当前宿舍方案数的区间。建树时多建 $n$ 个点，每次完成转移后头尾指针都向前移动一位，原来最后的点就被删去，最前面加入新值。**注意在线段树上转移的时候先插入新点，否则后面的值都已被修改**。

### CODE
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=2e5+1e2;
const ll Mod=998244353;
ll n,a,b;
ll k;
struct Range
{
    ll l,r;
}s[N];
// ll dp[2][N];
ll ans;
struct Tree
{
    ll l,r;
    ll add;
    ll mul;
    ll sum;
}tr[N<<3];
void pushup(ll u)
{
    tr[u].sum=(tr[u<<1].sum+tr[u<<1|1].sum)%Mod;
}
void build(ll u,ll l,ll r)
{
    tr[u].l=l,tr[u].r=r;
    tr[u].add=0,tr[u].mul=1;
    if(l==r)
    {
        if(l==n)tr[u].sum=1;
        else tr[u].sum=0;
        // if(l>=n)tr[u].sum=dp[0][l-n]%Mod;
        return ;
    }
    ll mid=(l+r)>>1;
    build(u<<1,l,mid);
    build(u<<1|1,mid+1,r);
    pushup(u);
}
void pushdown(ll u)
{
    if(tr[u].mul!=1)
    {
        tr[u<<1].sum=tr[u<<1].sum*tr[u].mul%Mod;
        tr[u<<1].add=tr[u<<1].add*tr[u].mul%Mod;
        tr[u<<1].mul=tr[u<<1].mul*tr[u].mul%Mod;
        tr[u<<1|1].sum=tr[u<<1|1].sum*tr[u].mul%Mod;
        tr[u<<1|1].add=tr[u<<1|1].add*tr[u].mul%Mod;
        tr[u<<1|1].mul=tr[u<<1|1].mul*tr[u].mul%Mod;
        tr[u].mul=1;
    }
    if(tr[u].add!=0)
    {
        tr[u<<1].sum+=tr[u].add*(tr[u<<1].r-tr[u<<1].l+1),tr[u<<1].sum%=Mod,tr[u<<1].add+=tr[u].add,tr[u<<1].add%=Mod;
        tr[u<<1|1].sum+=tr[u].add*(tr[u<<1|1].r-tr[u<<1|1].l+1),tr[u<<1|1].sum%=Mod,tr[u<<1|1].add+=tr[u].add,tr[u<<1|1].add%=Mod;
        tr[u].add=0;
    }
}
void modify_mul(ll u,ll l,ll r)
{
    if(tr[u].l>r||tr[u].r<l)return ;
    if(l<=tr[u].l&&tr[u].r<=r)
    {
        tr[u].sum=tr[u].sum*k%Mod;
        tr[u].add=tr[u].add*k%Mod;
        tr[u].mul=tr[u].mul*k%Mod;
        return ;
    }
    pushdown(u);
    modify_mul(u<<1,l,r);
    modify_mul(u<<1|1,l,r);
    pushup(u);
}
ll query(ll u,ll l,ll r)
{
    if(tr[u].l>r||tr[u].r<l)return 0;
    if(l<=tr[u].l&&tr[u].r<=r)return tr[u].sum%Mod;
    pushdown(u);
    return (query(u<<1,l,r)+query(u<<1|1,l,r))%Mod;
}
void modify_add(ll u,ll l,ll r)
{
    if(tr[u].l>r||tr[u].r<l)return ;
    if(l<=tr[u].l&&tr[u].r<=r)
    {
        tr[u].add+=k,tr[u].add%=Mod;
        tr[u].sum+=k*(tr[u].r-tr[u].l+1)%Mod,tr[u].sum%=Mod;
        return ;
    }
    pushdown(u);
    modify_add(u<<1,l,r);
    modify_add(u<<1|1,l,r);
    pushup(u);
}
signed main()
{
    cin>>n>>a>>b;
    for(ll i=1;i<=n;i++)
        cin>>s[i].l>>s[i].r;
    // dp[0][0]=1;
    build(1,0,n+a-1);
    ll head=n,tail=n+a-1;
    //0 a-1
    for(ll i=1;i<=n;i++)
    {
        head--;
        //-1 a-1
        if(b-s[i].l+1>0)
        {
            k=query(1,head+1,tail)*(min(b,s[i].r)-s[i].l+1)%Mod;
            modify_add(1,head,head);
            // for(ll j=0;j<a;j++)
            //     dp[1][0]+=dp[0][j]*(min(b,s[i].r)-s[i].l+1)%Mod,dp[1][0]%=Mod;
        }
        //-1  a-1
        tail--;
        //-1 a-2
        if(s[i].r>b)
        {
            k=(s[i].r-max(b,s[i].l-1))%Mod;
            modify_mul(1,head+1,tail);
            // for(ll j=1;j<a;j++)
            //     dp[1][j]=dp[0][j-1]*(s[i].r-max(b,s[i].l-1))%Mod;
        }
        else
        {
            k=0;
            modify_mul(1,head+1,tail);
        }
        // memcpy(dp[0],dp[1],sizeof dp[0]);
        // memset(dp[1],0,sizeof dp[1]);
    }
    //0 a-1
    ans=query(1,head,tail);
    // for(ll j=0;j<a;j++)ans=(ans+dp[0][j])%Mod;
    cout<<ans;
}
```
