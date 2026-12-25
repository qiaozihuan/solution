### 分析

前面的分析和[另一篇题解](https://www.luogu.com.cn/article/c3xflx3z)是一样的。

但是，经过缜密的分析，我们发现暴力的复杂度是正确的（而且跑出来比 Manacher 要快）。

对 Manacher 分析时间复杂度，预处理的时间复杂度是 $O(nm(\log n + \log m))$，检验的复杂度是 $O(n \log m + m \log n)$，还有一个玄学的常数。

对于暴力，我们每次是暴力检验，分析时间复杂度。不需要预处理，如果尽量从中间开始折的话，时间复杂度可以视为玄学的 $\log$ 级别，所以总体的时间复杂度是 $O(nm(\log n+\log m))$，同时也有一个玄学的常数。

看的出来，首先暴力的检验环节和 Manacher 的预处理复杂度同级，少去了 Manacher 检验环节的复杂度。这样看来是比 Manacher 要快的，但是要注意的是，Manacher 的预处理是没有玄学常数的，但是暴力的检验是有玄学常数的。然而，在折纸的过程中，纸的大小是在不断缩小的，也就是暴力的检验复杂度实际上比 $O(nm(\log n+\log m))$ 要小，如果理想地把每次纸的大小想成缩小一半，那么暴力的时间复杂度可以优化到 $O(nm)$ 为上限，还有一个大常数。

因此，暴力在很大概率上是比正解 Manacher 更优。

### Code
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<ll,ll> PLL;
#define x first
#define y second
const ll N=1e5+1e4,M=1e3+1e2;
ll t;
ll n,m;
string s[N*10];
PLL p1,p2,p3,p4;
ll check1(ll x)
{
    if(x-p1.y+1<p2.y-x)
    {
        for(ll i=p1.x;i<=p2.x;i++)
        {
            for(ll j=p1.y;j<=x;j++)
            {
                if(s[i][j]!=s[i][x-j+x+1])return 0;
            }
        }
        return 1;
    }
    else
    {
        for(ll i=p1.x;i<=p2.x;i++)
        {
            for(ll j=x+1;j<=p2.y;j++)
            {
                if(s[i][j]!=s[i][x-j+x+1])return 0;
            }
        }
        return 2;
    }
}
ll check2(ll x)
{
    if(x-p1.x+1<p2.x-x)
    {
        for(ll i=p1.x;i<=x;i++)
        {
            for(ll j=p1.y;j<=p2.y;j++)
            {
                if(s[i][j]!=s[x-i+x+1][j])return 0;
            }
        }
        return 1;
    }
    else
    {
        for(ll i=x+1;i<=p2.x;i++)
        {
            for(ll j=p1.y;j<=p2.y;j++)
            {
                if(s[i][j]!=s[x-i+x+1][j])return 0;
            }
        }
        return 2;
    }
}
void dfs(ll xx,ll yy)
{
	if(xx<p1.x||xx>p2.x)return ;
	if(yy<p1.y||yy>p2.y)return ;
	if(s[xx][yy]=='1')return ;
	s[xx][yy]='1';
	dfs(xx+1,yy);
	dfs(xx-1,yy);
	dfs(xx,yy+1);
	dfs(xx,yy-1);
	return ;
}
signed main()
{
    ios::sync_with_stdio(false);
    cin>>t;
    while(t--)
    {
        cin>>n>>m;
        for(ll i=1;i<=n;i++)cin>>s[i];
        p1=make_pair(1,0);
        p2=make_pair(n,m-1);
        while(p1.y!=p2.y)
        {
            p3=p1,p4=p2;
            for(ll i=(p1.y+p2.y)/2;i>=p1.y;i--)
            {
                ll k=check1(i);
                if(k==1)
                {
                    p1.y=i+1;
                    goto here1;
                }
                else if(k==2)
                {
                    p2.y=i;
                    goto here1;
                }
                ll ii=p1.y+p2.y-i;
                k=check1(ii);
                if(k==1)
                {
                    p1.y=ii+1;
                    goto here1;
                }
                else if(k==2)
                {
                    p2.y=ii;
                    goto here1;
                }
            }
            here1:;
            if(p1==p3&&p2==p4)break;
        }
        while(p1.x!=p2.x)
        {
            p3=p1,p4=p2;
            for(ll i=(p1.x+p2.x)/2;i>=p1.x;i--)
            {
                ll k=check2(i);
                if(k==1)
                {
                    p1.x=i+1;
                    goto here2;
                }
                else if(k==2)
                {
                    p2.x=i;
                    goto here2;
                }
                ll ii=p1.x+p2.x-i;
                k=check2(ii);
                if(k==1)
                {
                    p1.x=ii+1;
                    goto here2;
                }
                else if(k==2)
                {
                    p2.x=ii;
                    goto here2;
                }
            }
            here2:;
            if(p1==p3&&p2==p4)break;
        }
        ll ans=0;
        for(ll i=p1.x;i<=p2.x;i++)
        {
            for(ll j=p1.y;j<=p2.y;j++)
            {
                if(s[i][j]=='0')
                {
                    ans++;
                    dfs(i,j);
                }
            }
        }
        cout<<ans<<"\n";
    }
}
```
