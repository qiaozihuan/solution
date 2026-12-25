容易想到 $\mathcal{O}(2^n nm)$ 是怎么做的，暴力枚举可能的初始排列数，模拟命令，然后判断是否合法，最后加入答案。

很可惜的是 $n=35$ 的话这样非常难做，怎么办呢？发现答案只需要对 $2$ 取模，我们考虑判断答案的奇偶性。比如对于 $x$ 这个状态我们有两种可能，但是贡献都相同，那么我们考虑就不计算这个答案了。

假设这个序列一开始全都是 `?` 对于一次命令，我们考虑三种情况：
- 对于两个位置都已知，按题意模拟。
- 两个都不知道，发现对于 `01` 或者 `10` 的情况最后都变为 `01` 贡献答案的数量也相同，所以直接不管了即可，需要枚举 `11` `00` 两种情况。

- 对于两个位置有一个已知另一个不知道的，发现只有 `(?,0)` 和 `(1,?)` 的会交换问号的位置。

有可能到最后还是有问号，找到位置最小和最大的 `1` 判断中间是不是都是问号或者 `1`，然后枚举相邻与这个 `1` 的连续区间的连续 `-1` 统计答案即可。

特别的，没有 `1` 的情况统计所有 `-1` 的连续区间计算答案就行。

因为每两个 `?` 才会触发分支，而每次分支确定两个问号，最后判断时间复杂度为 $\mathcal{O}(n^2)$，最终时间复杂度为 $\mathcal{O}(2^{\frac{n}{2}}(n^2+m))$。

:::success[[Ac Code](https://www.luogu.com.cn/record/301604613)]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
#define int long long
#define _ read<int>()
#define rint register int
inline bool blank(const char &x)
{
    return !(x^13)||!(x^9)||!(x^32)||!(x^10);
}
template<class T>inline T read()
{
    T r=0,f=1;char c=gc();
    while(!isdigit(c))
    {
        if(c=='-') f=-1;
        c=gc();
    }
    while(isdigit(c)) r=(r<<1)+(r<<3)+(c^48),c=gc();
    return f*r;
}
inline void out(rint x)
{
    if(x<0) pc('-'),x=-x;
    if(x<10) pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
inline void read(char &x)
{
    for(x=gc();(x^-1)&&blank(x);x=gc());
}
const int N=36,M=1005;
int a[M],b[M],c[N],n,m;
bitset<N>ans;
inline void dfs(rint d)
{
    if(d>m)
    {
        rint mi=0,mx=0;
        for(rint i=1;i<=n;++i)
        {
            if(c[i]==1) 
            {
                if(!mi) mi=i;
                mx=i;
            }
        }
        bool f=1;
        for(rint i=mi;i<=mx;++i)
        {
            if(!c[i]) {f=0;break;} 
        }
        if(!mi)
        {
            for(rint l=1;l<=n;++l)
            {
                if(c[l]!=-1) continue;
                for(rint r=l;r<=n&&c[r]==-1;++r)
                {
                    ans[r-l+1]=ans[r-l+1]^1;
                }
            }
            return ;
        }
        if(f) 
        {
            ans[mx-mi+1]=ans[mx-mi+1]^1;
            rint j=mi-1;
            for( j;j;--j)
            {
                if(c[j]!=-1) break;
                ans[mx-j+1]=ans[mx-j+1]^1;
            }
            for(rint i=mx+1;i<=n;++i)
            {
                if(c[i]!=-1) break;
                ans[i-mi+1]=ans[i-mi+1]^1;
                for(rint k=mi-1;k&&c[k]==-1;--k)
                {
                    ans[i-k+1]=ans[i-k+1]^1;
                }
            }
        }
        return;
    }
    rint x=a[d],y=b[d];
    if(c[x]!=-1&&c[y]!=-1)
    {
        if(c[x]==1&&c[y]==0) c[x]=0,c[y]=1,dfs(d+1),c[x]=1,c[y]=0;
        else dfs(d+1);
    }
    else if(c[x]==-1&&c[y]==-1)
    {
        c[x]=1,c[y]=1;
        dfs(d+1);
        c[x]=0,c[y]=0;
        dfs(d+1);
        c[x]=c[y]=-1;
    }
    else if(c[x]==-1||c[y]==-1)
    {
        if(c[x]==-1&&c[y]==0) swap(c[x],c[y]),dfs(d+1),swap(c[x],c[y]);
        else if(c[x]==1&&c[y]==-1) swap(c[x],c[y]),dfs(d+1),swap(c[x],c[y]);
        else dfs(d+1);
    }
}
signed main()
{   
    n=_,m=_;
    for(rint i=1;i<=m;++i) a[i]=_,b[i]=_;
    memset(c,-1,sizeof(c));
    dfs(1);
    for(rint i=1;i<=n;++i) pc(ans[i]+'0'),pc(' ');
    return 0;
}//穗穗平安~
```
:::
