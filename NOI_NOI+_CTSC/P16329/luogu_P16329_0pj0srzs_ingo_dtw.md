如果我注意力再强点呢。

---

很容易注意到，对于每一轮，我们最后剩余下来的类型的位置一定是形如 `0...01...1` 这种的，因为对于每个 `1` 不是把别人消失就是自己消失亦或者两个都消失，当然你也可以看作一个括号匹配问题。

于是我们很自然的想到把答案拆分成两部分，第一部分就是前面 `0` 的贡献，而第二部分即为后面 `1` 的贡献，最后这一轮的答案即为两个部分相乘。

对于这 $2^n$ 次轮，我们显然是可能一个个去枚举的，但是考虑对于每一轮，对于答案的贡献无非在于上面那个形如 `0...01...1` 这种形式的串分割点在哪里罢了，所以我们考虑不妨枚举每个断点在哪里最后计算贡献。

考虑定义 $dp_{i,j,k}$ 即为前 $i$ 个括号中血量和为 $j$ 还有 $k$ 的类型为 `1` 的血量没被消除的前端答案。（只统计 `0` 的贡献）

考虑如何转移，对于不妨考虑钦定是添加 `0` 还是 `1` 然后枚举添加的血量和，添加的血量为 $a_i$，若添加 `0`，那么：

$$
\begin{cases}dp_{i,j,0}\overset{+}{\gets} dp_{i-1,j-a_i,k}\times p_i&a_i>k\\dp_{i,j,k}\overset{+}{\gets}dp_{i-1,j-a_i,k+a_i}&a_i\le k\end{cases}  
$$

当然如果 $a_i=0$ 就再枚举一下。

如果添加 `1` 那么：
$$
dp_{i,j,k}\overset{+}{\gets}dp_{i-1,j-a_i,k-a_i}
$$

考虑定义 $f_{i,j,k}$ 为后 $i$ 个数 `1` 的血量和，$k$ 为剩余的 `0` 的血量，转移是差不多的，不写了。

这个部分的时间复杂度为 $\mathcal{O}(nm^3)$ 空间为 $\mathcal{O}(nm^2)$ 考虑压掉 $i$ 那一维，空间为 $\mathcal{O}(m^2)$ 而我们统计答案：
$$
ANS=\sum_{i=0}^{n} \sum_{k=0}^m dp_{i,k,0}\times f_{i+1,m-k,0} 
$$

所以统计答案的时间复杂度为 $\mathcal{O}(nm)$ 的，不难注意到上面的转移是可以前缀和优化的，于是你做完了。吗？

错！不难注意到这样做会重复计数，因为如果全灭，我们是不存在一种断点使得两边 `01` 分开的，所以不妨定义 $h_{i,j}$ 为存活的第一个 `1` 为 $i$ 且从 $i$ 开始的后缀和为 $j$ 的权值和乘积，那不妨再定义 $g_{i,j}$ 为前 $i$ 个没有存活的 `1` 且到 $i$ 的前缀的和为 $j$ 的权值的乘积。

因为 $h$ 的计算是不能有添加 `0` 的所以我们在计算 $f$ 时，在添加 `1` 的时候给 $h$ 也加上，这样我们就可以只算 `1` 的了，而对于 $g_{i,j}$ 我们直接令其为 $dp_{i,j,0}$ 即可。

最后的答案为：
$$
ANS=h_{1,m}+g_{n,m}+\sum_{i=1}^{n-1}\sum_{k=1}^{m-1} g_{i,k}\times h_{i+1,m-k}
$$

即可。

:::info[50 pts]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
#define int long long
#define R register
#define rint register int
#define _ read<int>()
inline bool blank(const char x)
{
    return !(x^9)||!(x^13)||!(x^10)||!(x^32);
}
template<class T>inline T read()
{
    T r=0,f=1;R char c=gc();
    while(!isdigit(c))
    {
        if(c=='-') f=-1;
        c=gc();
    }
    while(isdigit(c)) r=(r<<1)+(r<<3)+(c^48),c=gc();
    return f*r;
}
inline void out(int x)
{
    if(x<0) pc('-'),x=-x;
    if(x<10) pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
inline void read(char &x)
{
    for(x=gc();blank(x)&&(x^-1);x=gc());
}
const int N=505,mod=998244353;
int a[N],p[N],dp[2][N][N],f[2][N][N],g[N][N],h[N][N];
inline void add(int &x,const int &y)
{
    x=(x+y)%mod;
}
signed main()
{  
    rint n=_,m=_;
    for(rint i=1;i<=n;++i) a[i]=_;
    for(rint i=1;i<=n;++i) p[i]=_;
    dp[0][0][0]=g[0][0]=1;
    for(rint i=1;i<=n;++i)
    {
        for(rint j=a[i];j<=m;++j)
        {
            for(rint k=0;k<=m;++k)
            {
                if(a[i])
                {
                    if(a[i]>k) add(dp[i&1][j][0],dp[(i-1)&1][j-a[i]][k]*p[i]%mod);
                    if(k+a[i]<=m) add(dp[i&1][j][k],dp[(i-1)&1][j-a[i]][k+a[i]]);
                    if(k>=a[i]) add(dp[i&1][j][k],dp[(i-1)&1][j-a[i]][k-a[i]]);
                }    
                else
                {
                    for(rint x=1;x<=j;++x) 
                    {
                        if(x>k) add(dp[i&1][j][0],dp[(i-1)&1][j-x][k]*p[i]%mod);
                        if(k+x<=m) add(dp[i&1][j][k],dp[(i-1)&1][j-x][k+x]);
                        if(k>=x) add(dp[i&1][j][k],dp[(i-1)&1][j-x][k-x]);
                    }
                }
            }
        }
        for(rint j=0;j<=m;++j)
        {
            g[i][j]=dp[i&1][j][0];
        }
        memset(dp[(i-1)&1],0,sizeof(dp[0]));
    }
    h[n+1][0]=f[(n+1)&1][0][0]=1;
    for(rint i=n;i;--i)
    {
        for(rint j=a[i];j<=m;++j)
        {
            for(rint k=0;k<=m;++k)
            {
                if(a[i])
                {
                    if(a[i]>k) add(f[i&1][j][0],f[(i+1)&1][j-a[i]][k]*p[i]%mod),add(h[i][j],f[(i+1)&1][j-a[i]][k]*p[i]%mod);;
                    if(k+a[i]<=m) add(f[i&1][j][k],f[(i+1)&1][j-a[i]][k+a[i]]);
                    if(k>=a[i]) add(f[i&1][j][k],f[(i+1)&1][j-a[i]][k-a[i]]);
                }   
                else
                {
                    for(rint x=1;x<=j;++x) 
                    {
                        if(x>k) add(f[i&1][j][0],f[(i+1)&1][j-x][k]*p[i]%mod),add(h[i][j],f[(i+1)&1][j-x][k]*p[i]%mod);
                        if(k+x<=m) add(f[i&1][j][k],f[(i+1)&1][j-x][k+x]);
                        if(k>=x) add(f[i&1][j][k],f[(i+1)&1][j-x][k-x]);
                    }
                }
            }
        }
        memset(f[(i+1)&1],0,sizeof(f[0]));
    }
    rint ans=0;
    add(ans,g[n][m]);add(ans,h[1][m]);
    for(rint i=1;i<n;++i)
    {
        for(rint k=1;k<m;++k)
        {
            add(ans,g[i][k]*h[i+1][m-k]%mod);
        }
    }
    out(ans);
    return 0;   
}
//穗穗平安～
```
:::

加上前缀和优化：
:::success[[Ac Code](https://www.luogu.com.cn/record/289679081)]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
#define int long long
#define R register
#define rint register int
#define _ read<int>()
inline bool blank(const char x)
{
    return !(x^9)||!(x^13)||!(x^10)||!(x^32);
}
template<class T>inline T read()
{
    T r=0,f=1;R char c=gc();
    while(!isdigit(c))
    {
        if(c=='-') f=-1;
        c=gc();
    }
    while(isdigit(c)) r=(r<<1)+(r<<3)+(c^48),c=gc();
    return f*r;
}
inline void out(int x)
{
    if(x<0) pc('-'),x=-x;
    if(x<10) pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
inline void read(char &x)
{
    for(x=gc();blank(x)&&(x^-1);x=gc());
}
const int N=505,mod=998244353;
int a[N],p[N],dp[2][N][N],f[2][N][N],g[N][N],h[N][N],fsa[N][N],zsa[N][N],xs[N],ls[N];
inline void add(int &x,const int &y)
{
    x=(x+y)%mod;
}
signed main()
{  
    rint n=_,m=_;
    for(rint i=1;i<=n;++i) a[i]=_;
    for(rint i=1;i<=n;++i) p[i]=_;
    dp[0][0][0]=g[0][0]=1;
    for(rint i=1,pre,cur;i<=n;++i)
    {
        pre=(i-1)&1,cur=i&1;
        memset(fsa,0,sizeof(fsa));memset(zsa,0,sizeof(zsa));memset(ls,0,sizeof(ls));memset(xs,0,sizeof(xs));
        for(rint j=0;j<=m;++j)
        {
            for(rint k=m;k>=0;--k) 
            {
                fsa[j][k]=dp[pre][j][k];
                if(j&&k<m) add(fsa[j][k],fsa[j-1][k+1]);
            }
            for(rint k=0;k<=m;++k)
            {
                zsa[j][k]=dp[pre][j][k];
                if(j&&k) add(zsa[j][k],zsa[j-1][k-1]);
            }
        }
        for(rint j=0;j<=m;++j)
        {
            for(rint k=0;k<=m-j;++k) add(ls[j+k],dp[pre][j][k]);
        }
        xs[0]=ls[0];
        for(rint s=1;s<=m;++s) xs[s]=xs[s-1],add(xs[s],ls[s]);
        for(rint j=0;j<=m;++j)
        {
            if(!a[i]&&j) add(dp[cur][j][0],xs[j-1]*p[i]%mod);
            for(rint k=0;k<=m;++k)
            {
                if(a[i])
                {
                    if(a[i]>k&&j>=a[i]) add(dp[cur][j][0],dp[pre][j-a[i]][k]*p[i]%mod);
                    if(k+a[i]<=m&&j>=a[i]) add(dp[cur][j][k],dp[pre][j-a[i]][k+a[i]]);
                    if(k>=a[i]&&j>=a[i]) add(dp[cur][j][k],dp[pre][j-a[i]][k-a[i]]);
                }    
                else
                {
                    
                    if(j>=1&&k<m) add(dp[cur][j][k],fsa[j-1][k+1]);
                    if(j>=1&&k>=1) add(dp[cur][j][k],zsa[j-1][k-1]);   
                }
            }
        }
        for(rint j=0;j<=m;++j) g[i][j]=dp[cur][j][0];
        memset(dp[pre],0,sizeof(dp[0]));
    }
    h[n+1][0]=f[(n+1)&1][0][0]=1;
    for(rint i=n,pre,cur;i;--i)
    {
        pre=(i+1)&1,cur=i&1;
        memset(fsa,0,sizeof(fsa));memset(zsa,0,sizeof(zsa));memset(ls,0,sizeof(ls));memset(xs,0,sizeof(xs));
        for(rint j=0;j<=m;++j)
        {
            for(rint k=m;k>=0;--k) 
            {
                fsa[j][k]=f[pre][j][k];
                if(j&&k<m) add(fsa[j][k],fsa[j-1][k+1]);
            }
            for(rint k=0;k<=m;++k)
            {
                zsa[j][k]=f[pre][j][k];
                if(j&&k) add(zsa[j][k],zsa[j-1][k-1]);
            }
        }
        for(rint j=0;j<=m;++j)
        {
            for(rint k=0;k<=m-j;++k) add(ls[j+k],f[pre][j][k]);
        }
        xs[0]=ls[0];
        for(rint s=1;s<=m;++s) xs[s]=xs[s-1],add(xs[s],ls[s]);
        for(rint j=0;j<=m;++j)
        {   
            if(!a[i]&&j) add(f[cur][j][0],xs[j-1]*p[i]%mod),add(h[i][j],xs[j-1]*p[i]%mod);
            for(rint k=0;k<=m;++k)
            {
                if(a[i])
                {
                    if(a[i]>k&&j>=a[i]) add(f[cur][j][0],f[pre][j-a[i]][k]*p[i]%mod),add(h[i][j],f[pre][j-a[i]][k]*p[i]%mod);
                    if(k+a[i]<=m&&j>=a[i]) add(f[cur][j][k],f[pre][j-a[i]][k+a[i]]);
                    if(k>=a[i]&&j>=a[i]) add(f[cur][j][k],f[pre][j-a[i]][k-a[i]]);
                }   
                else
                {
                    
                    if(j>=1&&k<m) add(f[cur][j][k],fsa[j-1][k+1]);
                    if(j>=1&&k>=1) add(f[cur][j][k],zsa[j-1][k-1]);   
                }
            }
        }
        memset(f[pre],0,sizeof(f[0]));
    }
    rint ans=0;
    add(ans,g[n][m]);add(ans,h[1][m]);
    for(rint i=1;i<n;++i)
    {
        for(rint k=1;k<m;++k)
        {
            add(ans,g[i][k]*h[i+1][m-k]%mod);
        }
    }
    out(ans);
    return 0;   
}
//穗穗平安～
```
:::

最后总时间复杂度为 $\mathcal{O}(nm^2)$。
