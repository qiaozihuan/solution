## 题意

给定一个链和链外面的点，每次询问给出一些连接外面的点和链上的一个点的边，求这个图每个点被松弛次数的和。

## 思路

首先，起点会松弛每个与之相连的点。然后这些点会不断松弛两侧的点直到遇到一个已经被松弛且权值更小的点。

那么每个与起点相连的点会产生的贡献是一个区间，我们需要求出来这个区间。考虑二分答案，若一个点 $x(x\le u)$ 可以被点 $u$ 松弛一次，当且仅当在区间 $[x-(u-x),u]$ 中，没有任何一个点到达 $x$ 的距离更短。

判断可以考虑将区间拆成 $[x-(u-x),x]$ 和 $[x+1,u-1]$ 两个区间分别计算贡献。对于左侧的区间，可以计算前缀和并用 st 表预处理区间最大最小值来计算。以左侧区间为例，每个与起点相连的点 $p$ 到达 $x$ 的距离为 $s_x-s_{p-1}+w_p$，其中 $w_p$ 为这条边的边权。那么我们用 st 表维护 $s_{p-1}-w_p$ 的最大值，则这个点到达 $x$ 的距离最短，与当前点到达 $x$ 的距离比较即可。右边的区间同理。

需要注意，若两个点与 $x$ 的距离相同则在链上更靠近的点会成功松弛 $x$。若仍然相同则钦定左边还是右边松弛即可。

显然二分右端点同理。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int NN=2e5+4;
ll s[NN];
ll minn1[NN][24],minn2[NN][24];
int lg2[NN];
pair<int,ll>p[NN];
ll query1(int l,int r)
{
    if(l>r)
        return 1e18;
    int t=lg2[r-l+1];
    return min(minn1[l][t],minn1[r-(1<<t)+1][t]);
}
ll query2(int l,int r)
{
    if(l>r)
        return 1e18;
    int t=lg2[r-l+1];
    return min(minn2[l][t],minn2[r-(1<<t)+1][t]);
}
int main()
{
    lg2[0]=-1;
    for(int i=1;i<NN;i++)
        lg2[i]=lg2[i>>1]+1;
    int n,m;
    scanf("%d%d",&n,&m);
    for(int i=2;i<=n;i++)
    {
        scanf("%lld",&s[i]);
        s[i]+=s[i-1];
    }
    while(m--)
    {
        int k;
        scanf("%d",&k);
        for(int i=1;i<=k;i++)
            scanf("%d%lld",&p[i].first,&p[i].second);
        sort(p+1,p+1+k);
        for(int i=1;i<=k;i++)
        {
            minn1[i][0]=p[i].second-s[p[i].first];
            minn2[i][0]=p[i].second+s[p[i].first];
        }
        for(int i=1;i<=20;i++)
            for(int j=1;j+(1<<i)-1<=k;j++)
            {
                minn1[j][i]=min(minn1[j][i-1],minn1[j+(1<<i-1)][i-1]);
                minn2[j][i]=min(minn2[j][i-1],minn2[j+(1<<i-1)][i-1]);
            }
        ll ans=0;
        for(int i=1;i<=k;i++)
        {
            int L,R,l=1,r=p[i].first;
            while(l<r)
            {
                int mid=l+(r-l)/2;
                int pl=lower_bound(p+1,p+1+i,make_pair(mid-(p[i].first-mid),0ll))-p,pr=lower_bound(p+1,p+1+i,make_pair(mid,0ll))-p;
                ll w=minn2[i][0]-s[mid];
                if(s[mid]+query1(pl,pr-1)>w&&query2(pr,i-1)-s[mid]>w)
                    r=mid;
                else
                    l=mid+1;
            }
            L=l;
            l=p[i].first,r=n;
            while(l<r)
            {
                int mid=l+(r-l+1)/2;
                int pl=lower_bound(p+i,p+1+k,make_pair(mid,0ll))-p,pr=upper_bound(p+i,p+1+k,make_pair(mid+(mid-p[i].first),(ll)1e18))-p-1;
                ll t=1e18;
                if(p[pr].first==mid+(mid-p[i].first))
                {
                    t=minn2[pr][0]-s[mid];
                    pr--;
                }
                ll w=s[mid]+minn1[i][0];
                if(s[mid]+query1(i+1,pl-1)>w&&query2(pl,pr)-s[mid]>w&&t>=w)
                    l=mid;
                else
                    r=mid-1;
            }
            R=l;
            cerr<<L<<' '<<R<<endl;
            ans=(ans+R-L+1);
        }
        printf("%lld\n",ans);
    }
    return 0;
}
```
