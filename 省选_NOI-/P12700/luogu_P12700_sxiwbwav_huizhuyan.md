# 题解

题目链接：[P12700 [KOI 2022 Round 2] 停车场](https://www.luogu.com.cn/problem/P12700)

## 思路

### 一、按照编号分组，设计 DP

由于不同编号的车必须按照编号从小到大的顺序取出，而相同编号的车可以任意选择顺序，因此可以将相同编号的车放在一组中，按照编号从小到大依次处理。

考虑已经处理完前面若干组，设上一组的位置按照从小到大的顺序排列为：

$$
p_1,p_2,\dots,p_k
$$

定义：

$dp_i$ 表示处理完前面所有组，并且最后停在位置 $p_i$ 的最小花费。

为什么需要记录最后停留的位置？

因为处理下一组时，从不同位置出发，移动到当前组的花费也不同，所以不能只保留一个最小值，需要记录每个可能的结束位置。

假设当前组的位置为：

$$
v_1,v_2,\dots,v_s
$$

我们先考虑从上一组转移到当前组某个位置 $x$ 的最小花费：

$$
F(x)=\min_{1\le j\le k}\{dp_j+dist(p_j,x)\}
$$

其中 $dp_j$ 表示上一组最后停在 $p_j$ 的最小花费，后面的距离表示从 $p_j$ 移动到 $x$ 的花费。

这样就可以得到到达当前组任意一个位置的最小花费。

但是，当前组的车还没有全部取完，接下来需要考虑组内的转移。

### 二、当前组内部的转移

将当前组的位置按照顺时针顺序排列：

$$
v_1,v_2,\dots,v_s
$$

首尾相接。

现在固定最终停留的位置 $v_i$，考虑它在当前组中的两个相邻位置：

- $v_L$：$v_i$ 的前一个位置。
- $v_R$：$v_i$ 的后一个位置。

设：

- $g_L$ 为从 $v_L$ 顺时针到达 $v_i$ 的距离。
- $g_R$ 为从 $v_i$ 顺时针到达 $v_R$ 的距离。

可以考虑两种方案。

**方案一：先到达左边的邻居**

先移动到 $v_L$，花费为：

$$
F(v_L)
$$

之后沿着不经过 $v_i$ 的另一侧圆弧走完剩余部分，最后到达 $v_i$。

由于圆环总长度为 $N$，被省去的空隙长度为 $g_L$，所以这部分需要移动：

$$
N-g_L
$$

总花费为：

$$
F(v_L)+N-g_L
$$

**方案二：先到达右边的邻居**

同理，总花费为：

$$
F(v_R)+N-g_R
$$

因此：

$$
ndp_i=\min(F(v_L)+N-g_L,\ F(v_R)+N-g_R)
$$

这里的 $ndp_i$ 表示处理完当前组，并且最后停在 $v_i$ 的最小花费。

为什么只需要考虑这两种情况？

因为同组车辆的取出顺序任意，所以路线经过某辆车时，可以直接将它取走，不会增加转动次数。

考虑最后一次到达 $v_i$ 之前的路线，它一定从 $v_i$ 的某一侧进入。如果从左侧进入，那么最后经过的同组位置就是 $v_L$；如果从右侧进入，那么最后经过的同组位置就是 $v_R$。

在最后到达 $v_i$ 之前，其余同组位置都已经访问过了，因此路线必须走完不包含最后一个空隙的剩余圆弧。

所以只需要考虑从左右两个邻居进入的情况。

如果当前组只有一个位置，那么左右邻居都是它自己，两个空隙长度均为 $N$，转移结果就是：

$$
ndp_i=F(v_i)
$$

也符合实际情况。

### 三、优化 $F(x)$

现在还需要解决：

$$
F(x)=\min_{1\le j\le k}\{dp_j+dist(p_j,x)\}
$$

如果每次都枚举上一组的所有位置，那么每次查询需要 $O(k)$，总复杂度最坏会达到 $O(N^2)$。

考虑优化这个转移。

根据圆环距离：

$$
dist(p_j,x)=\min(|p_j-x|,N-|p_j-x|)
$$

我们按照 $p_j$ 和 $x$ 的大小关系分类。

**1. 当 $p_j\le x$ 时**

不经过圆环接缝：

$$
dp_j+dist(p_j,x)=dp_j+x-p_j
$$

整理得：

$$
(dp_j-p_j)+x
$$

经过圆环接缝：

$$
dp_j+N-(x-p_j)
$$

整理得：

$$
(dp_j+p_j)+N-x
$$

**2. 当 $p_j>x$ 时**

不经过圆环接缝：

$$
dp_j+p_j-x
$$

整理得：

$$
(dp_j+p_j)-x
$$

经过圆环接缝：

$$
dp_j+N-(p_j-x)
$$

整理得：

$$
(dp_j-p_j)+N+x
$$

于是得到四种情况：

| 条件 | 不经过接缝 | 经过接缝 |
| :-- | :-- | :-- |
| $p_j\le x$ | $dp_j-p_j+x$ | $dp_j+p_j+N-x$ |
| $p_j>x$ | $dp_j+p_j-x$ | $dp_j-p_j+N+x$ |

观察这四个式子，可以发现只需要维护：

$$
dp_j-p_j
$$

和：

$$
dp_j+p_j
$$

的前缀最小值与后缀最小值即可。

定义：

$$
pre1_i=\min_{1\le j\le i}(dp_j-p_j)
$$

$$
pre2_i=\min_{1\le j\le i}(dp_j+p_j)
$$

$$
suf1_i=\min_{i\le j\le k}(dp_j-p_j)
$$

$$
suf2_i=\min_{i\le j\le k}(dp_j+p_j)
$$

由于上一组的位置已经按照从小到大的顺序排列，可以二分找到最后一个满足：

$$
p_t\le x
$$

的位置 $t$。

那么：

- $1\sim t$ 都满足 $p_j\le x$；
- $t+1\sim k$ 都满足 $p_j>x$。

左侧的两个候选值为：

$$
pre1_t+x
$$

$$
pre2_t+N-x
$$

右侧的两个候选值为：

$$
suf2_{t+1}-x
$$

$$
suf1_{t+1}+N+x
$$

因此：

$$
F(x)=\min
\begin{cases}
pre1_t+x\\
pre2_t+N-x\\
suf2_{t+1}-x\\
suf1_{t+1}+N+x
\end{cases}
$$

空的前缀或后缀不参与计算。

这样每次查询只需要二分，复杂度为 $O(\log N)$。

具体流程请看 code。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define space putchar(' ')
#define endl putchar('\n')
//#define file
inline int read();
inline void write(int x);
const int INF=0x3f3f3f3f3f3f3f3f;
const int N=100005;

pair<int,int> a[N];
int n,p[N],v[N];
int dp[N],ndp[N],pre1[N],pre2[N],suf1[N],suf2[N],f[N];

int query(int x,int k) {
    int t=upper_bound(p+1,p+k+1,x)-p-1;
    int ans=INF;
    if(t) ans=min(pre1[t]+x,pre2[t]+n-x);
    if(t<k) ans=min(ans,min(suf2[t+1]-x,suf1[t+1]+n+x));
    return ans;
}

signed main() {
#ifdef file
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    n=read();
    for(int i=1;i<=n;++i) {
        a[i].first=read();
        a[i].second=i-1;
    }
    sort(a+1,a+n+1);
    int k=1;
    p[1]=0,dp[1]=0;
    for(int l=1;l<=n;) {
        int r=l;
        while(r<n&&a[r+1].first==a[l].first) ++r;
        int s=r-l+1;
        pre1[0]=pre2[0]=suf1[k+1]=suf2[k+1]=INF;
        for(int i=1;i<=k;++i) {
            pre1[i]=min(pre1[i-1],dp[i]-p[i]);
            pre2[i]=min(pre2[i-1],dp[i]+p[i]);
        }
        for(int i=k;i>=1;--i) {
            suf1[i]=min(suf1[i+1],dp[i]-p[i]);
            suf2[i]=min(suf2[i+1],dp[i]+p[i]);
        }
        for(int i=1;i<=s;++i) {
            v[i]=a[l+i-1].second;
            f[i]=query(v[i],k);
        }
        for(int i=1;i<=s;++i) {
            int left=i-1,right=i+1;
            if(left==0) left=s;
            if(right==s+1) right=1;
            int g1=v[i]-v[left],g2=v[right]-v[i];
            if(g1<=0) g1+=n;
            if(g2<=0) g2+=n;
            int cost1=f[left]+n-g1;
            int cost2=f[right]+n-g2;
            ndp[i]=min(cost1,cost2);
        }
        k=s;
        for(int i=1;i<=k;++i) {
            p[i]=v[i];
            dp[i]=ndp[i];
        }
        l=r+1;
    }
    int ans=INF;
    for(int i=1;i<=k;++i) ans=min(ans,dp[i]);
    write(ans);
    return 0;
}

inline int read() {
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9') {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9') {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}

inline void write(int x) {
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
```
