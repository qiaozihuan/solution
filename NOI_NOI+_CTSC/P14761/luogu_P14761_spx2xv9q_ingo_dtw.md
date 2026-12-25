显然，我们每次插入的时候这个括号序列都是可以匹配的。

那么，我们插入一个左括号和一个右括号，会将这个序列分为 $[1,l]$，$[l+1,r]$，$[r+1,n]$ 那么你是不难发现：对于 $[1,l]$ 的左括号，因为 $l\sim l+1$ 这个位置被插入了一个左括号，导致它们匹配的右括号要往后一个，同理对于 $[r+1,n]$ 的右括号，由于 $r\sim r+1$ 这个位置被插入了一个右括号，所以它们所匹配的左括号也要往后一个。

而且你不难发现，我们需要统计的它们变更的左右括号一定在 $[l+1,r]$ 之间，因为即使变更的括号大于这个区间说明 $[l+1,r]$ 这个区间是合法的，那么它的匹配括号不变。

所以我们考虑用文艺平衡树维护这个序列，统计序列内未被匹配的左右括号数量，假设这个值是 $m$ 那么答案为 $2m$。

所以我们如何维护这个信息呢？你不难发现我们只需要将`(`看成 $1$ 把`)`看成 $-1$ 我们只需要统计这个区间的前缀和最小值不小于 $0$ 且总和为 $0$ 即可（因为当前缀和最小值小于 $0$ 时，会有个左括号不能被匹配）。

那你发现还是有点难统计，我们发现最终不考虑括号合法的情况即为：

$$
\underbrace{-1, -1, \cdots, -1}_{s \text{ 个}}, \ \underbrace{1, 1, \cdots, 1}_{l \text{ 个}}
$$

我们不难发现，如果我们统计这个区间的前缀最小值 $mins$ 和总和 $sum$，那么 $s=- mins$ 同理，对于 $l=sum- mins$（因为合法序列的总和一定为 $0$ 且任意时刻前缀和 $\ge 0$）所以 $m=s+l$ 答案即为 $2s+2l$。

于是我们就做完了。

:::success[[Ac Code](https://www.luogu.com.cn/problem/P14761)]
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
#define ull unsigned long long
// #define R register
#define rint register int
#define _ read<int>()
inline bool blank(const char &x)
{
    return !(x^13)||!(x^32)||!(x^10)||!(x^9);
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
    for(x=gc();blank(x)&&(x^-1);x=gc());
}
inline void read(string &x) 
{
    x="";char a=gc(); 
    for(;blank(a)&&(a^-1);a=gc()); 
    for(;!blank(a)&&(a^-1);a=gc()) x+=a;
}
mt19937 rnd(time(0));
const int N=5e5+10;
struct FHQ_Treap
{
    int cnt,root;
    struct Node
    {
        int l,r,pri,siz,mins,s,x;
    }tr[N];
    inline int neo(rint x)
    {
        tr[++cnt]={0,0,(int)rnd(),1,min(x,0ll),x,x};
        return cnt;
    }
    inline void pushup(rint u)
    {
        rint l=tr[u].l,r=tr[u].r;
        tr[u].siz=tr[l].siz+1+tr[r].siz;
        tr[u].s=tr[l].s+tr[u].x+tr[r].s;
        tr[u].mins=min(tr[l].mins,tr[l].s+tr[u].x);
        if(r) tr[u].mins=min(tr[u].mins,tr[l].s+tr[u].x+tr[r].mins);
    }
    inline int merge(rint u,rint v)
    {
        if(!u||!v) return u|v;
        if(tr[u].pri<tr[v].pri)
        {
            tr[u].r=merge(tr[u].r,v);
            pushup(u);
            return u;
        }
        else
        {
            tr[v].l=merge(u,tr[v].l);
            pushup(v);
            return v;
        }
    }
    inline pair<int,int> split(rint u,rint k)
    {
        if(!u) return {0,0};
        if(tr[tr[u].l].siz+1<=k)
        {
            auto x=split(tr[u].r,k-(tr[tr[u].l].siz+1));
            tr[u].r=x.first;
            pushup(u);
            return {u,x.second};
        }
        else
        {
            auto x=split(tr[u].l,k);
            tr[u].l=x.second;
            pushup(u);
            return {x.first,u};
        }
    }
    inline void ins(rint ll,rint rr)
    {
        auto [l,midr]=split(root,ll);
        auto [mid,r]=split(midr,rr-ll);
        root=merge(merge(merge(merge(l,neo(1)),mid),neo(-1)),r);
    }
    inline int query(rint ll,rint rr)
    {
        auto [l,midr]=split(root,ll-1);
        auto [mid,r]=split(midr,rr-ll+1);
        rint ans=tr[mid].s-tr[mid].mins-tr[mid].mins;
        root=merge(merge(l,mid),r);
        return ans*2;
    }
}tr;
signed main() 
{  
    rint q=_;
    while(q--)
    {
        rint l=_,r=_;
        out(tr.query(l+1,r));pc('\n');
        tr.ins(l,r);
    }
    return 0;   
} 
//我也要写吗
```
:::
