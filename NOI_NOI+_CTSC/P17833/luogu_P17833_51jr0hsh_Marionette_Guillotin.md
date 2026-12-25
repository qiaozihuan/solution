update：更改了笔误和对 $f$ 数组不严谨的定义。

migrate 考场做法。但是为啥我没调出来，我好难过啊。

来写篇题解安慰一下自己。纪念我的正赛第一道想出思路的紫。

首先观察一下，我们容易发现，当最短路径恰好有两条时，一定是这样的：

$u\to [same]\to a\to [diff]\to b\to [same]\to v$

其中 $u$ 到 $a$ 和 $b$ 到 $v$ 的两段路径相同，两条路径在 $a$ 到 $b$ 之间的部分 $[diff]$ 不同，且没有共同的内部节点。否则会出现至少三条最短路径。

我们考虑中间的 $[diff]$ 部分，推了推，发现一般的都是中间只有一个节点。证明如下：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/v1szwvgw.webp)

如图所示，中间的点数 $\ge 2$ 的话，方案数就会超过两种。具体而言，先选择第一步跳得更远的那条分支，后面就有两种走法，综合起来就至少有三种最短路径。

所以中间最多一个点。现在就直接讲做法了。

双指针预处理区间 $[l_i,r_i]$ 表示 $i$ 可以直达的区间。我们先对 $u$ 到 $a$ 的路径做处理，做一个显然的 dp，分类讨论一下即可。

不难发现，对于 $u$ 到 $a$ 这一段，这里左侧的 $u$ 需要满足的条件是，一直往最右端 $r_i$ 跳可以跳到 $a$（包括点 $u$）。设 $f_i$ 为会跳到点 $i$ 的点 $u$ 的个数。想一想就有：

$$
f_i=1+\sum_{j=l_i+1}^{i-1}{[r_j=i]}+[r_{l_i}=i]f_{l_i}\ (l_i\ne i)
$$

另外一边 $g$ 从后往前同理。

然后我们考虑中间跨度，枚举分开点 $a$。考察哪些点 $b$ 可以作为结束点并统计方案数。

因为中间分叉部分恰好只有两种走法，所以需满足 $l_b+1=r_a$。

在满足 $l_b+1=r_a$ 的前提下，只需考虑 $r_{r_a}\ge b$ 的情况。当 $r_{r_a}=b$ 时，右端点可以贡献 $g_b$；当 $r_{r_a}>b$ 时，右端点贡献 $1$。若 $r_{r_a}<b$，则从 $r_a$ 一步到不了 $b$，根据上面的分析，此时显然不行。

另一边同理，注意两端贡献是乘起来的。当 $r_{r_a}=b$ 或者 $l_{l_b}=a$ 时额外计算一下即可。

这一段分讨稍微复杂，具体做法是利用 $l,r$ 数组的单调性，使用基础的桶和指针，不要写挂了。我认为这题是这辈子遇见过的最细节的题之一。

:::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e6+5;
int c,t,n,d,a[N],L,R,l[N],r[N],f[N],g[N],cnt[N],ans;
signed main()
{
    cin.tie(0)->sync_with_stdio(0);
    cin>>c>>t;
    while(t--)
    {
        cin>>n>>d;
        ans=0;
        for(int i=1;i<=n;i++)
            f[i]=g[i]=cnt[i]=l[i]=r[i]=0;
        for(int i=1;i<=n;i++)
            cin>>a[i];
        l[1]=1;
        for(int i=2;i<=n;i++)
        {
            l[i]=l[i-1];
            while(a[i]-a[l[i]]>d)l[i]++;
        }
        r[n]=n;
        for(int i=n-1;i>=1;i--)
        {
            r[i]=r[i+1];
            while(a[r[i]]-a[i]>d)r[i]--;
        }
        L=R=0;
        for(int i=1;i<=n;i++)
        {
            if(r[l[i]]==i)
                f[i]=f[l[i]];
            while(R+1<i&&r[R+1]<=i)R++;
            L=l[i]+1;
            while(L<R&&r[L]<i)L++;
            if(L<=R)f[i]+=R-L+1;
            f[i]++;
        }
        L=R=n;
        for(int i=n;i>=1;i--)
        {
            if(l[r[i]]==i)g[i]=g[r[i]];
            while(L-1>i&&l[L-1]>=i)L--;
            R=r[i]-1;
            while(R>L&&l[R]>i)R--;
            if(L<=R)g[i]+=R-L+1;
            g[i]++;
        }
        for(int i=1;i<=n;i++)
        {
            int j=r[r[i]];
            if(r[i]==i||r[r[i]]==r[i])continue;
            if(l[j]+1!=r[i])continue;
            if(l[l[j]]==i)
                ans+=f[i]*g[j];
            else if(l[l[j]]<i)
                ans+=g[j];
        }
        for(int i=1;i<=n;i++)
        {
            int j=l[l[i]];
            if(l[i]==l[l[i]]||l[i]==i)continue;
            if(l[i]+1!=r[j])continue;
            if(r[r[j]]==i)continue;
            if(r[r[j]]>i)ans+=f[j];
        }
        L=1;R=0;
        for(int i=1;i<=n;i++)
        {
            while(R+1<r[r[i]]&&l[l[R+1]]<i)
            {
                R++;
                cnt[l[R]]++;
            }
            while(L<=R&&L<=r[i])
            {
                cnt[l[L]]--;
                L++;
            }
            ans+=cnt[r[i]-1];
        }
        cout<<ans<<'\n';
    }
    return 0;
}
```
:::
