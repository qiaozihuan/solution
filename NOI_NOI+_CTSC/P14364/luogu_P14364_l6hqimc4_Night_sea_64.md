场上几乎是一眼秒了，但是场上我肯定写不出。最后喜提整场比赛爆炸，很可能都没有 1=。考了擅长的东西没抓住机会啊……

---

这种具有奇怪限制的计数题一般需要 dp。状态很好设计，定三维一定对求解问题有用的量一般就是对的。设 $f_{i,j,k}$ 表示前 $i$ 天，已经有 $j$ 个人未录用了，还有 $k$ 个 $c>j$ 的人没参加。

考虑到如果选取了 $c>j$ 的人，我们不知道他的 $c$ 具体是多少，这显然会影响后面的 dp 过程。而 $c\le j$ 的人反正都已经放弃了，那选哪个都等价。解决办法就是把 $c>j$ 的人的选取方案延后计算，也就是说，选到他的时候暂时不关心他到底是谁，后面当 $j$ 增加的时候，一些人的就从 $c>j$ 变成 $c\le j$ 了，这时再关心这些人在之前什么时候参加了或是还没参加。

这样为啥就能转移了呢？依据上面设计的状态，可以算出各种情况的人数分别是多少。设总共 $c>j$ 的人数为 $cnt$，$c=j+1$ 的人数为 $ncnt$。

- $j>c$ 且未参加：$k$ 人。
- $j>c$ 且已参加：$cnt-k$ 人。
- $j\le c$ 且已参加：$i-cnt+k$ 人。
- $j\le c$ 且未参加：$n-i-k$ 人。

这四类的个数都能算出来，就很能转移了。转移分三种情况：

1. 选择了 $c\le j$ 的人。那么 $j$ 将会 $+1$。当 $j$ 发生变化时，$k$ 也会随之变化，有 $ncnt$ 个人会从 $c>j$ 变成 $c\le j$。直接枚举 $ncnt$ 个人中有 $p$ 人是之前参加过的，转移为 $f_{i,j,k}\times C_{ncnt}^p\times(n-i-k)\times\frac{(cnt-k)!}{(cnt-k-p)!}\rarr f_{i+1,j+1,k-ncnt+p}$。
2. 选择了 $c>j$ 的人且 $s_i=1$。那么 $j$ 不发生变化，$k$ 将会 $-1$，不需要乘其它方案数，转移为 $f_{i,j,k}\rarr f_{i+1,j,k-1}$。
3. 选择了 $c>j$ 的人且 $s_i=0$。那么 $j$ 将会 $+1$，$k$ 将会 $-1$，上面两个的效果都会出现，但是不关心在 $k$ 个人具体选哪个，转移为 $f_{i,j,k}\times C_{ncnt}^p\times\frac{(cnt-k+1)!}{(cnt-k+1-p)!}\rarr f_{i+1,j+1,k-1-ncnt+p}$。

最后答案为 $\sum\limits_{j=0}^{n-m}f_{n,j,0}\times cnt!$。此时 $cnt$ 也是总共 $c>j$ 的人个数。因为这些人仍然 $c>j$，所以到最后也没有确定自己在哪，所以要再乘上 $cnt!$ 这个方案数。

每次需要枚举 $p$，但它们的总和为 $n$，所以总时间复杂度是 $O(n^3)$ 的。

```cpp
#include<iostream>
#define int long long
using namespace std;
int n,m;
const int nr=510,mod=998244353;
int a[nr],c[nr],cc[nr];
int power(int x,int y=mod-2)
{
    int mul=1;
    while(y)
    {
        if(y%2)mul=mul*x%mod;
        x=x*x%mod,y/=2;
    }
    return mul;
}
int jc[nr],inv[nr];
int C(int x,int y)
{
    if(x<0||y<0||x<y)return 0;
    return jc[x]*inv[y]%mod*inv[x-y]%mod;
}
int f[nr][nr][nr];
signed main()
{
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    {
        char c;
        cin>>c;
        a[i]=c-'0';
    }
    for(int i=1;i<=n;i++)cin>>c[i],cc[c[i]]++;
    for(int i=n;i>=1;i--)cc[i]+=cc[i+1];
    jc[0]=1;
    for(int i=1;i<=n;i++)jc[i]=jc[i-1]*i%mod;
    inv[n]=power(jc[n]);
    for(int i=n-1;i>=0;i--)inv[i]=inv[i+1]*(i+1)%mod;
    f[0][0][cc[1]]=1;
    for(int i=0;i<n;i++)
    {
        for(int j=0;j<=i;j++)
        {
            int cnt=cc[j+1],ncnt=cc[j+1]-cc[j+2];
            for(int k=0;k<=min(cnt,n-i);k++)
            {
                //选c>j的
                if(k>0)
                {
                    if(a[i+1]==1)(f[i+1][j][k-1]+=f[i][j][k])%=mod;
                    else
                    {
                        for(int p=0;p<=min(ncnt,cnt-k+1);p++)
                            (f[i+1][j+1][k-1-ncnt+p]+=f[i][j][k]*C(ncnt,p)%mod*jc[cnt-k+1]%mod*inv[cnt-k+1-p])%=mod;
                    }
                }
                //选c<=j的
                if(n-i-k>0)
                {
                    for(int p=0;p<=min(ncnt,cnt-k);p++)
                        (f[i+1][j+1][k-ncnt+p]+=f[i][j][k]*C(ncnt,p)%mod*(n-i-k)%mod*jc[cnt-k]%mod*inv[cnt-k-p])%=mod;
                }
            }
        }
    }
    int ans=0;
    for(int i=0;i<=n-m;i++)(ans+=f[n][i][0]*jc[cc[i+1]]%mod)%=mod;
    cout<<ans<<endl;
    return 0;
}
```
