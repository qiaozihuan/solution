场上做法，通过了民间数据。

首先你可以尽可能往后跳，得到一种方案。接下来考虑在中间偷懒，除去最后一步，显然在中间偷懒两步一定不优。考虑枚举偷懒的位置进行计数。

具体地，令 $x$ 一步能到达的最远位置为 $nx_x$，设 $y:=nx_x$，$y':=nx_y$，则我们考察 $x \rightarrow y \rightarrow y'$ 在 $x \rightarrow y$ 时偷懒对 $x$ 的贡献。

假设 $S_t$ 表示 $x \rightarrow t$ 的情况下还能按时赶到的终点集合，则显然对于 $t < t'$ 有 $S_t \subseteq S_{t'}$。因此我们只需考虑 $x \rightarrow y-1$ 的情况用来加答案，同时 $x \rightarrow y-2$ 的情况用来去掉路径多的情况，走到 $y-3$ 之类的完全没用。

这个时候启示我们把 $x$ 从 $y$ 转移过来，为了方便我们可以建出一颗根向树，在树上做操作。

不妨考虑加入 $y-1$ 对答案的贡献，设 $t := nx_{y-1}$，把问题转化成对一些点做加法，求全局 $1$ 的个数。

则首先对 $[y+1,t]$ 加 $1$，且这个区间显然在之前没被操作过。接下来分类讨论：

1. $t \le y'-2$。由于 $y'-2$ 是用来删答案的，有他一个就够了，对之前无影响。
2. $t=y'-1$。此时我们删去通过 $y \rightarrow y'-1$ 走到目标值的合法节点，由于之间不会有其他操作删点，其数量即为操作 $y'-1$ 后新增 $1$ 的个数，可以同时维护，记作 $dlt_y$。
3. $t=y'$。此时直接给 $[y+1,R]$ 加上 $1$，其中 $R$ 表示从 $x$ 出发能够走到的最右端点。

这些东西很难数据结构维护，但是我们需要知道的只有 $cnt_0$，$cnt_1$ 和 $dlt$ 三个信息，可以直接类似树上前缀和的维护。细节超级多，时间复杂度 $O(n)$。

::::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,a,b) for(int i=(a);i<=(int)(b);i++)
#define per(i,a,b) for(int i=(a);i>=(int)(b);i--)
#define pb emplace_back
using namespace std;
const int N=2e6+10;
int n,D,a[N],R[N],nx[N],ans;
int cnt0[N],cnt1[N],dlt[N];
vector<int> G[N];
void dfs(int x)
{
    if(nx[x]!=n+1&&nx[nx[x]]!=n+1)
    {
        int y=nx[x],ny=nx[y];
        cnt0[x]=cnt0[y]+nx[x]-x,cnt1[x]=cnt1[y];
        if(x+1<y)
        {
            if(nx[y-1]<=ny-2)
            {
                int tl=y+1,tr=nx[y-1];
                if(x<y-2) tl=nx[y-2]+1;
                cnt1[x]+=tr-tl+1,dlt[x]=tr-tl+1,cnt0[x]-=nx[y-1]-y;

            }
            else if(nx[y-1]==ny-1)
            {
                int tl=y+1,tr=nx[y-1];
                if(x==y-2)
                {
                    cnt1[x]+=tr-tl+1-dlt[y],dlt[x]=tr-tl+1,cnt0[x]-=nx[y-1]-y;

                }
                else if(nx[y-2]<ny-1)
                {

                    tl=nx[y-2]+1;
                    cnt1[x]+=tr-tl+1-dlt[y],dlt[x]=tr-tl+1,cnt0[x]-=nx[y-1]-y;
                }
                else
                {

                    cnt1[x]-=dlt[y],dlt[x]=0,cnt0[x]-=nx[y-1]-y;
                }
            }
            else
            {

                cnt0[x]-=cnt0[y];
                if(x==y-2) cnt1[x]=dlt[x]=cnt0[y];
                else if(nx[y-2]<=ny-1) cnt1[x]=dlt[x]=cnt0[y]-(nx[y-2]-y);
                else cnt1[x]=dlt[x]=0;
            }
        }
      /*  rep(i,x+1,R[x]) c1+=(val[i]==1);
        cerr<<c1<<" "<<x<<" "<<cnt1[x]<<"\n";
        assert(c1==cnt1[x]);*/
        ans+=cnt1[x];
    }
    for(auto y:G[x]) dfs(y);
}
void solve()
{
    ans=0;
    cin>>n>>D;
    rep(i,1,n+1) cnt0[i]=cnt1[i]=dlt[i]=0,R[i]=n+1,G[i].clear();
    rep(i,1,n) cin>>a[i];
    nx[n+1]=n+1;
    rep(i,1,n)
    {
        int p=upper_bound(a+i,a+n+1,a[i]+D)-a-1;
        if(p==i) nx[i]=n+1;
        else nx[i]=p;
        G[nx[i]].pb(i);
    }
    R[n]=n;
    per(i,n-1,1)
        if(a[i+1]-a[i]<=D) R[i]=R[i+1];
        else R[i]=i;
    rep(i,1,n+1) cnt0[i]=R[i]-i;
    dfs(n+1);
    cout<<ans<<"\n";
}
signed main()
{
    freopen("migrate4.in","r",stdin);
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    int c,T; cin>>c>>T;
    while(T--) solve();
}
``````
::::
