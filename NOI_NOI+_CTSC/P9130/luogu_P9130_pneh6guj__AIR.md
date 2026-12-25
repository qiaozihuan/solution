题目大意：每次给出一组 $x,y$，从 $x$ 开始往后数 $y$ 个值为 $0$ 的数，将其赋为 $1$，然后查询数组中所有值为 $1$ 的数的编号之和。

由于 $x \leqslant 10^{14}$，一个比较显然的做法是直接用**动态开点线段树**维护整个时间轴的值，但是很快就会发现有些困难，因为我的某些区间是会向右溢出的，溢出的这一部分比较不好维护更新。

于是我们设一个函数 $\operatorname{overflow}(rt,l,r,x)$ 表示 $[l,r]$ 区间的左边的区间溢出了 $x$ 到 $[l,r]$ 对答案产生的贡献。

- 如果 $x$ 在 $[l,mid]$ 就被用完了，那么就递归左区间求解，然后加上右区间贡献。
- 如果 $x$ 到 $[mid+1,r]$ 还有剩余，那么 $[l,mid]$ 的答案就全部统计上，就是一个等差数列，然后递归右区间求解。

一次操作的时间复杂度是 $\log$ 的，一次 $\operatorname{pushup}$ 就是 $\log^2$，足够通过此题。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define mod 1000000007
const int inf=1.5e14;
const int inv2=5e8+4;
int q;
struct Tree
{
    int ls,rs;
    int ans,out,cnt;//cnt表示当前区间有多少个1，out表示当前区间向外溢出多少，ans表示区间答案
}tr[20000005];
int tot;
int cal(int l,int r)
{
    return (l+r)%mod*((r-l+1)%mod)%mod*inv2%mod;
}
int overflow(int rt,int l,int r,int x)
{
    if(!x)return tr[rt].ans;
    if(l==r)return l%mod;
    int mid=(l+r)>>1;
    if(x+tr[tr[rt].ls].cnt<=mid-l+1)return ((overflow(tr[rt].ls,l,mid,x)+tr[rt].ans-tr[tr[rt].ls].ans)%mod+mod)%mod;//左区间全部用完
    else return (cal(l,mid)+overflow(tr[rt].rs,mid+1,r,x-(mid-l+1-tr[tr[rt].ls].cnt)+tr[tr[rt].ls].out))%mod;//左区间还有剩余
}
inline void pushup(int rt,int l,int r)
{
    int mid=(l+r)>>1;
    tr[rt].cnt=tr[tr[rt].ls].cnt+min(tr[tr[rt].ls].out+tr[tr[rt].rs].cnt,r-mid);
    tr[rt].out=tr[tr[rt].rs].out+max(tr[tr[rt].ls].out+tr[tr[rt].rs].cnt-(r-mid),0ll);
    tr[rt].ans=(tr[tr[rt].ls].ans+overflow(tr[rt].rs,mid+1,r,tr[tr[rt].ls].out))%mod;
    return ;
}
inline void update(int &rt,int l,int r,int pos,int val)
{
    if(!rt)rt=++tot;
    if(l==r)
    {
        if(!val)tr[rt].cnt=tr[rt].out=tr[rt].ans=0;
        else tr[rt]={tr[rt].ls,tr[rt].rs,l%mod,val-1,1};
        return ;
    }
    int mid=(l+r)>>1;
    if(pos<=mid)update(tr[rt].ls,l,mid,pos,val);
    else update(tr[rt].rs,mid+1,r,pos,val);
    pushup(rt,l,r);
}
int root;
signed main()
{
    scanf("%lld",&q);
    while(q--)
    {
        int x,y;
        scanf("%lld%lld",&x,&y);
        update(root,1,inf,x,y);
        printf("%lld\n",tr[root].ans);
    }
}
```
