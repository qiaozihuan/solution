## 前言

模拟赛考了，猫树板题，没做出来，我咋这废。

[题目传送门](https://www.luogu.com.cn/problem/P6009)。

## 做法

考虑只有一次 $[1,n]$ 的查询，显然可以用 DP 做，需要同时维护第一个值和最后一个值，所以 DP 需要二维，时间复杂度为 $O(nK^2)$。

注意一下 $m$ 比 $n$ 大。

### 劣解

#### 线段树

赛时只会劣解，显然可以用线段树做，利用二维前缀和，将区间合并时间复杂度弄到 $O(K^2)$，总时间复杂度为 $O(nK^2+m\log nK^2)$，做过猫树板子的肯定一下就会了，但我没之前做过。

空间超了一点，需要卡一卡，线段树最后一层只需要存一个数（或者直接不存），合并时特判一下即可。

#### 莫队

发现 $m$ 比 $n$ 大，我想到的是莫队，但是加入单点仍然需要 $K^2$ 的转移，因为要移动左端点和右端点。即使采用回滚莫队之类的，仍然避免不了。

$B$ 取 $\frac{n}{\sqrt{m}}$ 时最优，时间复杂度为 $O(n\sqrt{m}K^2)$，一眼过不去。它在这题的优势应该只有空间线性了。

然后赛事不停地想怎么对 $K^2$ 优化，发现无法优化状态，只能优化转移。尝试了分块无果，但是用 BIT 弄出一个 $K\log K$ 的做法！详情见下文。

### 正解一

继承线段树的做法，发现瓶颈在于 $m$ 那一块，$m$ 带一个 $\log n$，而且还不带修改，这不就是猫树模板题吗，[我的笔记](https://starseaeternal.dpdns.org/2026/10/09/%E7%8C%AB%E6%A0%91%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/)。

但是需要注意本来线段树空间就开不下，猫树多个 $\log$ 显然更接受不了。于是采取离线猫树分治，酷似整体二分，只是从 $mid$ 开始处理前后缀。

时间复杂度为 $\mathcal O(nK^2\log n+mK+m\log n)$，空间复杂度为 $\mathcal O(nK^2)$，很多地方需要用前缀和处理一下，基本操作不必多说。（查询那里套了很多前缀和）

想清楚后代码实现并不难，虽然看着一坨：

:::info[code]

```cpp
#include<cstdio>
#include<vector>
#include<cstring>
using namespace std;
const int N=5e4+10;
const int M=2e5+10;
const int K=21;
const int mod=1e9+7;

struct question {int x,y;}c[M];
int k,a[N],f[N][K],g[K][K],h[K],pre[K],ans[M];
int p[M],p1[M],p2[M];
vector <int> b[N];

void read(){}
template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;  char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9') {x=x*10+ch-'0';  ch=getchar();}
    read(args...);
}

inline void MOD(int &x) {if(x>=mod) x-=mod;}

void solve(int l,int r,int left,int right)
{
    if(l==r)
    {
        for(int i=left;i<=right;i++) ans[p[i]]=2;
        return ;
    }
    int mid=(l+r)>>1,sum,cnt1=0,cnt2=0;
    memset(f[mid],0,sizeof(f[mid]));  memset(g,0,sizeof(g));  f[mid][a[mid]]=g[a[mid]][a[mid]]=1;
    for(int i=mid+1;i<=r;i++)
    {
        for(int j=1;j<=k;j++)
        {
            sum=0;  for(int q=j;q<=a[i];q++) MOD(sum+=g[j][q]);
            MOD(g[j][a[i]]+=sum);  MOD(f[i][j]=f[i-1][j]+sum);
        }
        g[a[i]][a[i]]++;  f[i][a[i]]++;
    }
    for(int i=l;i<=mid;i++) b[i].clear();
    for(int i=left;i<=right;i++)
        if(c[p[i]].x<=mid&&c[p[i]].y>=mid) b[c[p[i]].x].emplace_back(p[i]);
    memset(g,0,sizeof(g));
    for(int i:b[mid])
        {ans[i]=1;  for(int j=1;j<=k;j++) MOD(ans[i]+=f[c[i].y][j]);}
    for(int i=mid-1;i>=l;i--)
    {
        for(int j=a[i];j<=k;j++)
        {
            sum=0; for(int q=a[i];q<=j;q++) MOD(sum+=g[q][j]);
            MOD(g[a[i]][j]+=sum);
        }
        g[a[i]][a[i]]++;  memset(h,0,sizeof(h));
        for(int j=1;j<=k;j++)
            for(int q=j;q<=k;q++) MOD(h[q]+=g[j][q]);
        for(int j=1;j<=k;j++) MOD(pre[j]=pre[j-1]+h[j]);
        for(int j:b[i])
        {
            ans[j]=pre[k]+1;
            for(int q=1;q<=k;q++) ans[j]=(1llu*(pre[q]+1)*f[c[j].y][q]+ans[j])%mod;
        }
    }
    for(int i=left;i<=right;i++)
    {
        if(c[p[i]].y<mid) p1[++cnt1]=p[i];
        else if(c[p[i]].x>mid) p2[++cnt2]=p[i];
    }
    for(int i=1;i<=cnt1;i++) p[i+left-1]=p1[i];
    for(int i=1;i<=cnt2;i++) p[i+left+cnt1-1]=p2[i];
    if(cnt1) solve(l,mid-1,left,left+cnt1-1);
    if(cnt2) solve(mid+1,r,left+cnt1,left+cnt1+cnt2-1);
}

int main()
{
    int n,m;
    read(n,k);
    for(int i=1;i<=n;i++) read(a[i]);
    read(m);
    for(int i=1;i<=m;i++) read(c[i].x,c[i].y);
    for(int i=1;i<=m;i++) p[i]=i;
    solve(1,n,1,m);
    for(int i=1;i<=m;i++) printf("%d\n",ans[i]);
    return 0;
}
```
:::

#### 优化

上面莫队提了一嘴，加入/删除单点可以做到 $O(K\log K)$，赞美高贵的平衡规划（应该算是）。

考察转移的形式，假如加入点 $x$：

$$
f_{i,x}=f_{i-1,x}+\sum_{j=1}^x f_{i-1,j}
$$

瓶颈在于后面的 $\sum$，查询是 $\mathcal O(K)$，修改是 $\mathcal O(1)$，不难想到用 BIT 来维护，可以做到修改和查询均是 $\mathcal O(\log K)$。

上面的式子省掉了一维，那一维是需要 $\mathcal O(K)$ 枚举的。实际既需要对行求和（向前加数），也需要对列求和（向后加数），故同时维护即可。

这只在加入/删除单点时适用，合并两个 DP 并不能用。

### 正解二

如果只向后加数，DP 没有必要记录第一个数，转移式可以完全变成：

$$
f_{i,x}=f_{i-1,x}+\sum_{j=1}^x f_{i-1,j}
$$

发现很容易用矩阵乘法刻画。这里需要引入 $f_{i,0}=1$，方便加上自己本身的贡献。

假如需要加入 $x=2$，矩阵是这样的：

$$
\begin{bmatrix}
    f_{i-1,0}\\
    f_{i-1,1}\\
    f_{i-1,2}\\
    f_{i-1,3}
\end{bmatrix}
\times
\begin{bmatrix}
    1&0&0&0\\
    0&1&0&0\\
    1&1&2&0\\
    0&0&0&1\\
\end{bmatrix}
=
\begin{bmatrix}
    f_{i,0}\\
    f_{i,1}\\
    f_{i,2}\\
    f_{i,3}
\end{bmatrix}
$$

于是套个线段树可以在 $\mathcal O(mK^3\log n)$ 的时间复杂度实现。显然过不去。

发现这个矩阵形式非常特殊，手玩一下可以发现始终只有 $\mathcal O(K)$ 个数是非 $0$ 的，于是只对这 $K$ 个数转移即可。矩乘时间复杂度降到 $\mathcal O(K^2)$，但和线段树一样，不太能过去。

想办法把 $\log n$ 去掉，这里引入逆矩阵。

可以做一下矩乘的前缀和，再乘上 $[1,l-1]$ 逆矩阵的即可。这里乘的顺序很有讲究，需要充分利用矩乘的结合律：

$$
\left(M_{l-1}^{-1}M_{l-2}^{-1}\cdots M_1^{-1}\right)\left(M_1M_2\cdots M_{l-1}\cdots  M_r\right)
$$

$M_1^{-1}$ 和 $M_1$ 是相邻的，相乘后变成单位矩阵忽略掉，这样 $M_2^{-1}$ 与 $M_{2}$ 也变成相邻的。依次类推，就可以把 $M_1\sim M_{l-1}$ 全部消掉。

所以维护前缀矩阵是不断右乘，维护前缀逆矩阵是不断左乘。

现在唯一问题在于如何求出逆矩阵。通用地，用高斯消元，做到 $\mathcal O(nK^3)$ 的时间复杂度，可以冲一下但不优。

对于这种形式特殊的矩阵，可以考虑手动构造逆矩阵，对于上面的例子，其逆矩阵就是：

$$
\begin{bmatrix}
    1&0&0&0\\
    0&1&0&0\\
    -\frac{1}{2}&-\frac{1}{2}&\frac{1}{2}&0\\
    0&0&0&1
\end{bmatrix}
$$

乘一下即可证明正确性。

因此，时间复杂度可以做到 $\mathcal O((n+m)K^2)$，跑得有点慢。没有猫树分治快，但是好写很多！

对于优化后的矩乘，无非多一个特判，但这样仍会与一些 $0$ 相乘。故可以精细实现一下，记录哪一行特殊，单独转移即可，能获得更小的常数。

空间复杂度为 $\mathcal O(nK^2)$，根据上面的精细实现，可以做到 $\mathcal O(nK)$。

:::info[code]
```cpp
#include<cstdio>
using namespace std;
const int N=5e4+10,M=2e5+10,K=21;
const int mod=1e9+7,Inv2=(mod+1)>>1,_Inv2=mod-Inv2;

void read(){}
template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;  char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9') {x=x*10+ch-'0';  ch=getchar();}
    read(args...);
}

inline void MOD(int &x) {if(x>=mod) x-=mod;}
int k,a[N];
struct Matrix
{
    int a[K][K];
    Matrix operator *(const Matrix &A)
    {
        Matrix ans{};
        for(int i=0;i<=k;i++)
            for(int j=0;j<=k;j++)
                if(a[i][j]) for(int p=0;p<=k;p++) ans.a[p][j]=(1llu*a[i][j]*A.a[p][i]+ans.a[p][j])%mod;
        return ans;
    }
}pre[N],inv[N],tmp;

int main()
{
    int n,m,x,y,sum;  read(n,k);
    for(int i=1;i<=n;i++) read(a[i]);
    for(int i=1;i<=n;i++)
        for(int j=0;j<=k;j++) pre[i].a[j][j]=inv[i].a[j][j]=1;
    for(int i=1;i<=n;i++)
    {
        for(int j=0;j<a[i];j++) pre[i].a[a[i]][j]=1,inv[i].a[a[i]][j]=_Inv2;
        pre[i].a[a[i]][a[i]]=2;  inv[i].a[a[i]][a[i]]=Inv2;
    }
    read(m);  for(int i=2;i<=n;i++) pre[i]=pre[i-1]*pre[i],inv[i]=inv[i]*inv[i-1];
    for(int i=1;i<=m;i++)
    {
        read(x,y);  tmp=x-1?inv[x-1]*pre[y]:pre[y];  sum=0;
        for(int j=0;j<=k;j++) MOD(sum+=tmp.a[j][0]);
        printf("%d\n",sum);
    }
    return 0;
}
```
:::
