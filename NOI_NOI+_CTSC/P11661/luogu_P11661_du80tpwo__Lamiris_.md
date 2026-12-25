## 题目链接

- [洛谷 P11661 无聊](https://www.luogu.com.cn/problem/P11661)

## 解题思路

### 笛卡尔树

看到模数是最大值，首先考虑关于最大值讨论。所以我们可以建一颗笛卡尔树，在笛卡尔树上维护。

这时候问题就会变成 $n$ 个类似“对于两段区间，从两段区间中分别任意选出一个数 $x$ 和 $y$，求满足 $x$ 和 $y$ 在模 $p$ 意义下同余的方案数”的子问题。

### 根号分治

看到取余，我们先可以尝试考虑根号分治。定义一个阈值 $B$。不妨设第一个区间的数的个数小于第二个区间的数的个数。
- 当 $p\leq B$ 时，统计出第二个区间**每种余数**的个数，记作 $mark$ 数组。枚举第一个区间的每个数 $b_i$，将答案加上 $mark[b_i \bmod p]$。
- 当 $p > B$ 时，统计出第二个区间**每种数**的个数，记作另一个 $mark$ 数组。枚举第一个区间的每个数 $b_i$，同时枚举 $p$ 的倍数，也就是枚举正整数 $k$，将答案加上 $mark[b_i + k\times p]$。

由于要统计第二个区间的种类数，直接枚举会超时，于是可以离线下来用莫队处理。对于 $p > B$ 的情况，我们只需要跑一次莫队就可以了。总时间复杂度为 $O(n\sqrt m+s\frac{V}{B})$，其中 $m$ 是此情况的子问题数量，$s$ 是枚举的数的个数，$V$ 是值域，与 $n$ 同阶。由于我们统计答案时枚举的是较小的区间，所以最劣也只会枚举不超过 $n\log n$ 个数。所以 $m,s\leq n$，那么当 $B$ 取 $\sqrt n$ 时，总时间复杂度不会超过 $O(n\sqrt n\log n)$，不能通过。

但是对于 $p\leq B$ 的情况，我们只能对于每种余数分别跑一次莫队，定义 $m[i]$ 是模数为 $i$ 的情况的子问题，总时间复杂度为 $O(n\sum_{i=1}^B{\sqrt{m[i]}}+s)$，s的定义同上。那么最劣时复杂度为 $O(Bn\sqrt{\frac{n}{B}}+s)$，无法通过。

### 根号分治 2

这个时候我们注意到一种暴力做法，先枚举第一段区间，统计每种模 $p$ 的余数的个数，仍记这个数组为 $mark$。然后枚举第二段区间，对于第二段区间中每个数 $t$，将答案加上 $mark[t\bmod p]$。单次时间复杂度为 $O(len_1 + len_2)$。

我们不妨再进一步分治：

- 当 $\min(len_1,len_2) \times B \leq len_1 + len_2$ 时，采用关于模数的根分做法。
- 当 $\min(len_1,len_2) \times B > len_1 + len_2$ 时，采用暴力做法。

### 时间复杂度

这时时间复杂度为：
$$
T(x)=\max_{i=1}^{x-1} T(i)+T(x-i)+\min(\min(i,x-i)*B,x)
$$

首先注意到 $T(x)$ 是一个增函数，打表可以发现当 $x=5\times 10^5$ 时 $T(x)=442,365,309$，可以通过本题。

对于 $p\leq B$ 的情况，由于是在笛卡尔树上维护区间，莫队的常数进一步减小，刚好可以通过。（感谢 @[masterhuang
](luogu://user/365021) 提醒）

所以总时间复杂度约为 $O(n\sqrt n)$，空间复杂度 $O(n)$。

AC 的[提交记录](https://www.luogu.com.cn/record/201606139)，数据加强后最慢一个点跑了 $974ms$。

## 参考代码

**ps：IO 库未给出，代码中的定义和文中略有不同。**


```cpp
#include<cmath>
#include<cstdio>
#include<vector>
#include<cstring>
#include<algorithm>
#define rg register
#define ll long long
#define isdigit(x) (47<(x)&&(x)<58)
#define min(x,y) ((x)<(y)?(x):(y))
using namespace std;
namespace YunLuo
{
    namespace IO
    {
        //略 awa
        struct in{}cin;struct out{~out(){flush();}}cout;
        template<typename T> in& operator>>(in &io,T &x){return read(x),io;}
        template<typename T> out& operator<<(out &io,const T x){return print(x),io;}
    }using namespace IO;

    const int N=5e5+5;
    const int maxn=5e5;
    const int V=707;
    int n,b[N];

    int stk[N],top;
    int ls[N],rs[N],val[N];
    inline void build()
    {
        for(rg int i=1,k;i<=n;++i)
        {
            k=top;
            while(k&&val[stk[k]]<val[i]) --k;
            if(k) rs[stk[k]]=i;
            if(k<top) ls[i]=stk[k+1];
            stk[top=++k]=i;
        }
    }

    int blk;
    struct QUES
    {
        int l,r,ql,qr,mod;
        inline bool operator <(const QUES& x){return ((ql/blk)^(x.ql/blk))?ql<x.ql:(((ql/blk)&1)?qr>x.qr:qr<x.qr);}
    };
    vector<QUES>s[V+1];

    ll ans;
    int mark[N],num[V];

    int lx[N],rx[N];
    void dfs(const int u)
    {
        if(ls[u]&&rs[u]) dfs(ls[u]),dfs(rs[u]),lx[u]=lx[ls[u]],rx[u]=rx[rs[u]];
        else if(ls[u]) dfs(ls[u]),lx[u]=lx[ls[u]],rx[u]=u;
        else if(rs[u]) dfs(rs[u]),lx[u]=u,rx[u]=rx[rs[u]];
        else lx[u]=rx[u]=u;
        if(min(u-lx[u]+1,rx[u]-u+1)*V<rx[u]-lx[u])
        {
            if(val[u]<=V)
            {
                if(u-lx[u]+1<rx[u]-u+1) s[val[u]].push_back({lx[u],u,u,rx[u],val[u]});
                else s[val[u]].push_back({u,rx[u],lx[u],u,val[u]});
            }else
            {
                if(u-lx[u]+1<rx[u]-u+1) s[0].push_back({lx[u],u,u,rx[u],val[u]});
                else s[0].push_back({u,rx[u],lx[u],u,val[u]});
            }
        }else
        {
            for(rg int j=lx[u];j<=u;++j) ++mark[b[j]%val[u]];
            for(rg int j=u;j<=rx[u];++j) ans+=mark[b[j]%val[u]];
            for(rg int j=lx[u];j<=u;++j) --mark[b[j]%val[u]];
        }
    }

    inline void solve()
    {
        cin>>n;
        for(rg int i=1;i<=n;++i) cin>>val[i];
        for(rg int i=1;i<=n;++i) cin>>b[i];
        build();dfs(stk[1]);

        blk=n/sqrt(s[0].size());sort(s[0].begin(),s[0].end());
        rg int L=1,R=0;
        rg QUES x;
        for(int t=0;t<s[0].size();++t)
        {
            x=s[0][t];
            while(R<x.qr) ++mark[b[++R]];
            while(L>x.ql) ++mark[b[--L]];
            while(L<x.ql) --mark[b[L++]];
            while(R>x.qr) --mark[b[R--]];
            
            for(rg int i=x.l;i<=x.r;++i)
                for(rg int j=b[i]%x.mod;j<=maxn;j+=x.mod)
                    ans+=mark[j];
        }

        for(rg short i=1;i<=V;++i)
        {
            blk=n/sqrt(s[i].size());sort(s[i].begin(),s[i].end());
            L=1,R=0;
            for(int t=0;t<s[i].size();++t)
            {
                x=s[i][t];
                while(R<x.qr) ++num[b[++R]%i];
                while(L>x.ql) ++num[b[--L]%i];  
                while(L<x.ql) --num[b[L++]%i];
                while(R>x.qr) --num[b[R--]%i];
                
                for(rg int j=x.l;j<=x.r;++j)
                    ans+=num[b[j]%i];
            }
            if(R-L+1<i) while(L<=R) --num[b[L++]%i];
            else memset(num,0,i<<2);
        }

        cout<<ans<<'\n';
    }
}

int main()
{
    #ifndef ONLINE_JUDGE
    freopen("awa.in","r",stdin);
    freopen("awa.out","w",stdout);
    #endif

    YunLuo::solve();
    return 0;
}
```
