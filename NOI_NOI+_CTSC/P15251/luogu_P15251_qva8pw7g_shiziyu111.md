~~考场上以为常数过大因此摆烂，最后发现可过时当场爆炸~~。

首先，每一个数都能被分解为几个质因子的平方与另一个因子之积。

设 $i_p$ 表示 $i$ 中质因子 $p$ 的个数，由 $\gcd(i,j)=\prod p^{\min(i_p,j_p)}$ 得，只要两个数之间没有相同的质因子平方的话，那么两个对之间是自由的。

所以我们可以先把一个数给拆开，用存在能整除掉质因子平方的数来表示它，例如 $300=3\times 2^2\times 5^2$，所以我们用 $2\times 5=10$ 来表示，问题就变成了：给你几个数，求有多少数对满足两数互质？

我们不妨考虑一下容斥解决。

我们将每个数的所有因数都存下来，设有 $l_i$ 个数有因子 $i$，则首先有 $C_{l_1+1}^{2}$ 个数对，减去都有 $2$ 的因子的数对 $C_{l_2}^{2}$，减去都有 $3$ 的因子的数对 $C_{l_3}^{2}$，发现都有 $2$ 和 $3$ 的因子，算重了，于是加上 $C_{l_6}^{2}$，一直容斥下去，即可得出答案。

等一下，我们重新审视一下上面的过程：有奇数个因子系数为 $-1$，有偶数个因子系数为 $1$，有平方因子系数为 $0$，这不就是莫比乌斯函数吗？所以我们就知道了容斥的系数即为莫比乌斯函数。

换句话说，答案为：
$$\sum_{i=1}^{\sqrt V}\mu(i)\times C_{l_i}^2$$

再做一个前缀和，求有的因子个数，于是我们就完成了不带修的版本。

现在问题来了，我们需要一个数据结构，支持单点修改，区间查询个数，可以使用树状数组解决。

于是这道题就愉快的 AC 了。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=3e5+5;
int n,m;
int a[N],v[N],mu[105],prime[105];
int tr[N][100];
int lowbit(int x)
{
    return x&(-x);
}
bool isprime[N];
vector<int> q[N];
void pre()
{
    int idx=0;
    for(int i=2;i<=100;i++)
    {
        if(!isprime[i])
        {
            idx++;
            prime[idx]=i;
            mu[i]=-1;
        }
        for(int j=1;j<=idx&&prime[j]*i<=100;j++)
        {
            isprime[prime[j]*i]=1;
            if(i%prime[j]==0)
            {
                break;
            }
            mu[i*prime[j]]=mu[i]*mu[prime[j]];
        }
    }
}
void add(int u,int x,int k)
{
    while(u<N)
    {
        tr[u][x]+=k;
        u+=lowbit(u);
    }
}
int query(int u,int x)
{
    int res=0;
    while(u)
    {
        res+=tr[u][x];
        u-=lowbit(u);
    }
    return res;
}
void fj(int x)
{
    q[x].push_back(1);
    for(int i=2;i<=100;i++)
    {
        if(isprime[i])
        {
            continue;;
        }
        if(a[x]%(i*i)==0)
        {
            int t=q[x].size();
            for(int j=0;j<t;j++)
            {
                if(q[x][j]*i<=100)
                {
                    q[x].push_back(q[x][j]*i);
                    add(x,q[x][j]*i,1);
                }
            }
        }
    }
}


signed main()
{
    pre();
    scanf("%lld%lld",&n,&m);
    for(int i=1;i<=n;i++)
    {
        scanf("%lld",&a[i]);
        fj(i);
    }
    for(int i=1;i<=m;i++)
    {
        string c;
        cin>>c;
        if(c[0]=='U')
        {
            int pos,x;
            scanf("%lld%lld",&pos,&x);
            for(int i=0;i<q[pos].size();i++)
            {
                add(pos,q[pos][i],-1);
            }
            q[pos].clear();
            a[pos]=x;
            fj(pos);
        }
        else
        {
            int l,r,ans=0;
            scanf("%lld%lld",&l,&r);
            ans=(r-l+2)*(r-l+1)/2;//相当于l1
            for(int i=2;i<=100;i++)
            {
                int k=query(r,i)-query(l-1,i);
                //cout<<i<<" "<<k<<" "<<mu[i]<<"\n";
                ans+=(k)*(k+1)/2*mu[i];
            }
            printf("%lld\n",ans);
        }
    }
    return 0;
}
```
