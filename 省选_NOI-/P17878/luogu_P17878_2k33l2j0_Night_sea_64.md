感觉 B<<A。为啥过这么少。

显然考虑二分答案 $mid$。

将树分为若干连通块这个事情一般可以 dp 处理。我们只关心总和 $\ge mid$ 的连通块数量是否比总和 $<mid$ 的连通块数量多，所以在 dp 时记录两者之差即可。

于是你提出一个暴力 dp：$dp_{x,i}$ 表示 $x$ 的子树中，上述两者之差为 $i$ 时，$x$ 所在的连通块之和的最大值是多少。做转移时，$i$ 和 dp 值都是直接加起来的。在 $x$ 处决定是否断掉上面这条边，如果断掉，则 dp 值设为 $0$，并判断当前的和是否 $\ge mid$ 来把第二维的值 $+1$ 或 $-1$。

这样看起来好像要树形背包，只能是 $O(n^2)$ 的。

注意只需要求最大的 $i$ 是多少，设 $f_x$ 为 $dp_x$ 处最大的合法的 $i$。而显然 $f_x$、$f_x-1$ 都有可能之后转移成为最大的 $i$。

$f_x-2$ 或更小的还会吗？显然不会，因为最坏情况下，当断开 $x$ 上方的边时，$dp_{x,f_x}$ 会转移到第二维为 $f_x-1$，且 dp 值为 $0$。而 $dp_{x,f_x-2}$ 最好也是转移到第二维为 $f_x-1$，且 dp 值为 $0$。

所以只用对每个点记录 $f_x$ 和 $dp_{x,f_x}$、$dp_{x,f_x-1}$ 即可。从子树转移过来的时候是对 $f_x$ 求和，$dp_{x,f_x}$ 也是直接求和，而 $dp_{x,f_x-1}$ 找子树内 $dp_{y,f_y-1}-dp_{y,f_y}$ 最大的那个加上即可。然后讨论 $x$ 上方的边是否断开，分别模拟上述过程即可。

还有一个小细节：为什么不用记录连通块数的奇偶性？若选了 $m$ 个连通块（$m$ 为偶数），则根据我们的判断，需要至少有 $\dfrac{m}{2}+1$ 个连通块总和 $\ge mid$，不妨认为就是这么多个。接下来分类讨论证明可以改成奇数个连通块，使得仍然满足条件：

- $m\ge 4$，选取一个总和 $\ge mid$ 的和一个总和 $<mid$ 的合并起来即可。
- $m=2$，此时两个连通块总和都 $\ge mid$。
  - 若两个连通块总和都 $\ge0$，则合并它们。
  - 否则显然有 $mid<0$。由于题目保证 $n\ge3$，则至少一个连通块有 $>1$ 个点，设这个连通块的总和为 $s$，将这个连通块从任意位置切开。
    - 若 $s\ge0$，则切开的两个连通块至少有一个总和 $\ge0\ge mid$。成立。
    - 否则，切开的两个连通块中至少有一个总和 $\ge s\ge mid$。成立。

于是我们证明了选偶数个连通块是不优的。

总时间复杂度 $O(N\log V)$。

```cpp
#include<iostream>
#include<algorithm>
#include<vector>
#define int long long
using namespace std;
int cid,t;
int n,k;
const int nr=1e5+10;
vector<int>v[nr];
int a[nr];
int f[nr],g1[nr],g2[nr];
void dfs(int x,int last)
{
    int h1=0,h2=0;
    g1[x]=g2[x]=a[x],f[x]=0;
    int maxn=0;
    for(auto y:v[x])
        if(y!=last)
        {
            dfs(y,x);
            f[x]+=f[y],g1[x]+=g1[y],g2[x]+=g1[y];
            maxn=max(maxn,g2[y]-g1[y]);
        }
    g2[x]+=maxn;
    if(g1[x]>=k)
    {
        f[x]++;
        h1=0;
        h2=0;
        if(x>1)h2=max(h2,g1[x]);
    }
    else if(g2[x]>=k)
    {
        h1=0;
        if(x>1)h1=max(h1,g1[x]);
        h2=0;
        if(x>1)h2=max(h2,g2[x]);
    }
    else
    {
        if(x==1)
        {
            f[x]--;
            h1=h2=0;
        }
        else
        {
            h1=g1[x];
            h2=max(0ll,g2[x]);
        }
    }
    g1[x]=h1,g2[x]=h2;
}
bool chk()
{
    dfs(1,0);
    return f[1]>=1;
}
signed main()
{
    ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
    cin>>cid>>t;
    while(t--)
    {
        cin>>n;
        for(int i=1;i<=n;i++)v[i].clear();
        for(int i=1;i<=n;i++)cin>>a[i];
        for(int i=1;i<n;i++)
        {
            int x,y;
            cin>>x>>y;
            v[x].push_back(y);v[y].push_back(x);
        }
        int l=-1e18,r=1e18,ans=0;
        while(l<=r)
        {
            int mid=l+r>>1;
            k=mid;
            if(chk())l=mid+1,ans=mid;
            else r=mid-1;
        }
        cout<<ans<<'\n';
    }
    return 0;
}
```
