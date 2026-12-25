## 说在前面
笔者学校最近有一次模拟赛考到了这个题目，因为做法不够优被降智到 $80$ 分。在本校模拟赛中数据范围最大是 $10^6$，本题解给出的做法针对加强数据设计。
## 常规做法
$30$ 分的暴力就不解释了。直接说正解。                
首先从暴力可以想到用 dp 解决问题，但是注意到原题中存在修改，而且 $c$ 数据范围特别小，因此可以考虑使用线段树维护。在这里为了能过加强版的数据，可以考虑正难则反。说白了就是总的方案数减去不满 $c$ 个人购买一个彩色画的方案，为什么要这样做后文解释。

对于线段树中的每一个节点，定义 $l,r,dp_c$，$dp_j$ 表示从 $l$ 到 $r$ 个人有 $j$ 个人购买了彩色画的方案数目。下面的 $ls$ 与 $rs$ 很显然为左儿子和右儿子。

这样一来，根据乘法原理，可以得出转移方程：
$$tr[x].dp[i+j]=tr[x].dp[i+j]+(tr[tr[x].ls].dp[i] \times tr[tr[x].rs].dp[j])$$

对于单个叶子结点。很显然：
$$tr[x].dp[0] = b[x],tr[x].dp[1]=a[x]$$

为了正难则反的算法，需要对于每个结点维护一个变量 $tot$，表示当前结点在不考虑限制的情况下的总方案数目。对于 $tot$ 的状态转移，可以使用乘法原理转移，式子如下：
$$tr[x].tot=tr[tr[x].ls].tot \times tr[tr[x].rs].tot$$
这样一来，每一层的循环次数可以直接减少 $(c+1)^2-c^2 = 2c+1$ 次，卡卡常可以过全部测试点。（你谷肯定能过，校内 OJ 因为某些原因不能给出）时间复杂度 $O(nc^2+qc^2\log n)$，没啥问题。
```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
inline int read()
{
   int x=0,f=1;
   char ch=getchar();
   while(ch<'0'||ch>'9')
   {
       if(ch=='-')
           f=-1;
       ch=getchar();
   }
   while(ch>='0' && ch<='9')
       x=x*10+ch-'0',ch=getchar();
   return x*f;
}
inline void write(int x)
{
    if(x<0)
        putchar('-'),x=-x;
    if(x>9)
        write(x/10);
    putchar(x%10+'0');
    return;
}
const int maxn = 1e6+5;
const int maxc = 21;
const int mod = 1e9+7;
int cnt=1,n,q,c,a[maxn],b[maxn];
struct node
{
    int ls,rs,l,r;
    int dp[maxc];
    int tot;
}tr[maxn<<2];

class seg_tree
{
    public:
    inline void pushup(int x)
    {
        memset(tr[x].dp,0,sizeof(tr[x].dp));
        for(int i=0;i<c;i++)
        {
            for(int j=0;i+j<c;j++)
            {
                tr[x].dp[i+j]=(1ll*tr[x].dp[i+j]+(1ll*tr[tr[x].ls].dp[i]*tr[tr[x].rs].dp[j]))%mod;
            }
        }
        tr[x].tot=(1ll*tr[tr[x].ls].tot*tr[tr[x].rs].tot)%mod;
    }    
    inline void build(int x,int l,int r)
    {
        tr[x].l=l;
        tr[x].r=r;
        if(l==r)
        {
            tr[x].dp[0]=b[l]%mod;
            tr[x].dp[1]=a[l]%mod;
            tr[x].tot=(a[l]+b[l])%mod;
            return;
        }
        tr[x].ls=++cnt;
        tr[x].rs=++cnt;
        int mid = (l+r)>>1;
        build(tr[x].ls,l,mid);
        build(tr[x].rs,mid+1,r);
        pushup(x);
    }
    inline void update(int x,int pos,int xx,int y)
    {
        if(tr[x].l==tr[x].r and tr[x].l==pos)
        {
            tr[x].dp[0]=y;
            tr[x].dp[1]=xx;
            tr[x].tot=(xx+y)%mod;
            return ;
        }
        int mid = (tr[x].l+tr[x].r)>>1;
        if(pos<=mid)
        {
            update(tr[x].ls,pos,xx,y);
        }
        if(pos>mid)
        {
            update(tr[x].rs,pos,xx,y);
        }
        pushup(x);
    }
}seg;
signed main()
{
    //freopen("balloon.in","r",stdin);
    //freopen("balloon.out","w",stdout);
    n=read(),c=read();
    for(int i=1;i<=n;i++)
    {
        a[i]=read();
    }
    for(int i=1;i<=n;i++)
    {
        b[i]=read();
    }
    seg.build(1,1,n);
    int q=read();
    while(q--)
    {
        int p=read(),x=read(),y=read();
        seg.update(1,p,x,y);
        int ans=tr[1].tot;
        for(int i=0;i<c;i++)
        {
            ans=(ans-tr[1].dp[i]+mod)%mod;
        }
        write(ans);
        putchar(10);
    }
    return 0;
}
```
提到正难则反，就不得不说另一个解法了。这个做法同时可以卡过加强数据。
## 好像不是那么常规的做法
洛谷上有一道题目叫做[消失之物](https://www.luogu.com.cn/problem/P4141)，类似于这道题的方式，我们可以撤销一个人因为改变购买方案而对答案的贡献。
令 $tot$ 为总方案数，$x$ 和 $y$ 分别为修改后第 $i$ 个人的 $a[i]$ 和 $b[i]$。显而易见，可以得到：
$$tot=\prod{a_i+b_i}$$
$$tot'={\frac{tot}{a_i+b_i}}\times (x+y)$$
$$tot'=inv(a_i+b_i) \times (x+y) \times tot$$
其中 $inv(x)$ 是 $x$ 的乘法逆元。令 $f$ 为此人之前的 dp 状态，$g$ 为之后的，这样初始化 $g_0=yf_0$，$g_i=xf_{i-1}+yf_i$。令 $g$ 为之后的状态，很显然，那么 $f_0=inv(y)g_0$，$f_i=inv(y)(g_i-xf_{i-1})$，保证 $i$ 为正整数。
代码就不放了，但是注意，由于本题目模数较小，可能会出现除以零的情况，对于这些元素需要单独捡出来维护。

下课！
