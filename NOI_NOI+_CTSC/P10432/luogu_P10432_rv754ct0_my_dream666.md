## 前言

背包优化 DP 好题，其他的优化也比较巧妙，[题目传送门](https://www.luogu.com.cn/problem/P10432)，[AtCoder 题目传送门](https://atcoder.jp/contests/joisp2024/tasks/joisp2024_b)。

## 做法

酒店肯定在最低位置，不妨将高度先排序，然后依次 DP。

那么 $i$ 肯定能向前面的位置连边，如果每个高度都不互相同，那么可以连成一条链，难点在于相同高度的处理。

相同高度的有两种可能，在前面 $C_i$ 最小的点新建连接设施；或者将这个位置的高度增加，使得它不和前面任何一个相等。

可能出现前面最大高度大于 $H_i$ 的情况，说明前面一定有与它相等的，这时它一定会升高高度。

但是前面新建设施后，此时就会有 $\ge 2$ 个空闲的设施，后面的可以连上来，因此还要再加一维。

因此可以令 $f_{i,j,k}$ 表示前 $i$ 个的最大高度为 $j$，有 $k$ 个空闲设施的最小代价。转移是 $\mathcal O(n)$，总时间复杂度为 $\mathcal O(n^3H)$。

### 优化

考虑将 $H$ 离散化一下，每个 $h_i$ 都向后离散化 $n$ 个值，因此 $H$ 可以优化到 $\mathcal O(n^2)$ 级别，时间复杂度变为 $\mathcal O(n^5)$。

这个 $H$ 的离散化看起来就有很大的优化空间。事实上，从开始高度向后推平即可，$H$ 就离散化成 $\mathcal O(n)$ 级别了。现在仔细思考一下如何转移。

发现空闲设施可能和它的高度一样，这时不好处理，因此考虑从上面推平的方法 DP，然后按高度转移。$i,j$ 可以整合到一起，每个高度记录一下包含点的数量 $a_i$ 即可，但还需要记录当前有几个待推平。

令 $f_{i,j,k}$ 表示当前高度为 $i$，前面有 $j$ 个高度 $<i$ 的空闲设施，现在有 $k$ 个待推平（处理）的最小代价。

如果当前有空闲设施，全部使用一定更优，令 $X=\min\limits_{q=1}^{i-1}C_q$：

$$
f_{i,j,k}+kK\to f_{i+1,j,\max(0,k+a_{i+1}-j)}
$$


还需要枚举 $p\in[0,a_{i+1}+k]$，表示在前面新建 $p$ 个连接设施。

这里有一个很巧妙的优化 DP 方法：背包优化 DP。因为 $p$ 这一维相当于一个背包，不妨考虑每次只新建一个连接设施：

$$
f_{i+1,j,k}+X\to f_{i+1,j+1,k-1}
$$

这样对 $i+1$ 这一层，$j$ 从小到大做一遍转移，就相当于枚举了 $p$，总时间复杂度为 $\mathcal O(n^3)$。

:::info[code]

```cpp
#include<cstdio>
#include<cstring>
#include<algorithm>
using namespace std;
typedef long long LL;
const int N=310;
const int M=610;
const LL inf=1e18;

struct Node
{
    int h,w;
    bool operator < (const Node &X) const {return h!=X.h?h<X.h:w<X.w;}
}a[N];
int X[M],len,b[M],sum[M];
LL f[M][N][N];

void read(){}
template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;  char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9') {x=x*10+ch-'0';  ch=getchar();}
    read(args...);
}

int main()
{
    int n,h=-1,K;  LL minn=inf;  read(n,K);  X[0]=-1;
    for(int i=1;i<=n;i++) read(a[i].h,a[i].w);
    sort(a+1,a+1+n);
    for(int i=1;i<=n;i++)
    {
        if(a[i].h<=h) X[++len]=++h;
        else X[++len]=h=a[i].h;
    }
    for(int i=1;i<=n;i++) b[lower_bound(X+1,X+1+len,a[i].h)-X]++;
    for(int i=1;i<=len;i++) sum[i]=sum[i-1]+b[i];
    memset(f,0x3f,sizeof(f));
    f[0][1][0]=0;  int pos=1;
    for(int i=0;i<=len;i++)
    {
        for(int j=0;j<sum[i];j++)
            for(int k=1;k<=sum[i];k++) f[i][j+1][k-1]=min(f[i][j+1][k-1],f[i][j][k]+minn);
        for(int j=0;j<=sum[i]+1;j++)
            for(int k=0;k<=sum[i];k++)
                f[i+1][j][max(0,k+b[i+1]-j)]=min(f[i+1][j][max(0,k+b[i+1]-j)],f[i][j][k]+min(1ll*(X[i+1]-X[i])*K,inf/300)*k);
        while(pos<=n&&a[pos].h==X[i]) minn=min(minn,(LL)a[pos++].w);
    }
    LL ans=inf;
    for(int i=1;i<=n;i++) ans=min(ans,f[len][i][0]);
    printf("%lld\n",ans);
    return 0;
}
```

:::
