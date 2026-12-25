考虑当 $a_i$ 互不相同怎么做。容易想到递归，第一次我们在 $[1,n]$ 中选择最小值 $a_p$ 输出当前哈希值，第二次在 $[p+1,n]$ 中选择 $a_{p^{'}}$ 输出当前哈希值 $\dots$ 每次选择都输出一次哈希值，当我们选择到 $n$ 的时候开始在最后一个选择第二小的 $\dots$ 这样一直递归下去就行了。 

那么这样用主席树做是 $\mathcal{O}((n+k)\log n)$ 的。

现在考虑重复的怎么做，容易想到对于 $[1,1,2]$ 这个例子，先输出的是 $[1],[1],[1,1],[1,1,2]$ 的哈希值，现在我们要加入一个 $2$ 那么对于 $[1,2]$ 输出的次数应当是两次。

上面的例子当 $k=7$ 时输出为

考虑我们搜索的时候处理当前选择了的元素，$pos$ 存入当前选择的序列有多少种可能的结尾，$pre_i=\sum_{j=0}^i f({pos}_j)$ 其中 $f(x)$ 表示选择以 $a_x$ 结尾的子序列中为我们当前选择的序列的有多少个。

那么现在我们要在 $j$ 处加入元素 $v$ 我们考虑在 $pos$ 中二分出最后一个小于 $j$ 的位置假设为 $p$ 那么这次我们要输出 $pre_p$ 次哈希值，然后依次递归下去。

:::success[[Ac Code](https://www.luogu.com.cn/record/301975031)]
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
const int N=1e5+5;
struct Segment_tree
{
    struct node
    {
        int l,r,ls,rs,s,id;
    }tr[N<<5];
    int cnt;
    inline int neo(const node&x,rint l=0,rint r=0)
    {
        if(!l) tr[++cnt]=x;
        else tr[++cnt]={l,r,0,0,0,0};
        return cnt;
    }
    inline int build(rint l,rint r)
    {
        rint u=neo({0,0,0,0,0,0},l,r);
        if(l==r) return u;
        rint mid=l+r>>1;
        tr[u].ls=build(l,mid);
        tr[u].rs=build(mid+1,r);
        return u;
    }
    inline void pushup(rint u)
    {
        tr[u].s=tr[tr[u].ls].s+tr[tr[u].rs].s;
    }
    inline int ins(rint u,rint p,rint c)
    {
        if(tr[u].l==tr[u].r)
        {
            rint v=neo(tr[u]);
            ++tr[v].s;
            tr[v].id=c;
            return v;
        }
        rint v=neo(tr[u]),mid=tr[u].l+tr[u].r>>1;
        if(p<=mid) tr[v].ls=ins(tr[u].ls,p,c);
        else tr[v].rs=ins(tr[u].rs,p,c);
        pushup(v);
        return v;
    }
    inline int th(rint u,rint k)
    {
        if(!u||!tr[u].s||tr[u].r<k) return 0;
        if(tr[u].l==tr[u].r) return tr[u].id;
        rint p=th(tr[u].ls,k);
        if(p) return p;
        return th(tr[u].rs,k);
    }
}tr;
int a[N],rt[N],n,k,m,b;
vector<int>id[N];
inline void dfs(rint l,rint h,const vector<int>&pos,const vector<int>&pre)
{
    if(k<=0) return;
    for(rint i=1;k>0;)
    {
        rint p=tr.th(rt[l],i);
        if(!p) break;
        rint v=a[p];
        i=v+1;
        vector<int>npos,npre;
        for(auto it=upper_bound(id[v].begin(),id[v].end(),pos.front());it!=id[v].end();++it)//这里保证了 k 每次都至少会减少 1
        {
            rint j=*it;
            rint c=lower_bound(pos.begin(),pos.end(),j)-pos.begin()-1;
            // cerr<<"J fj:"<<j<<' '<<c<<endl;
            if(c<0) continue;
            rint w=pre[c];
            npos.push_back(j);
            npre.push_back(w+(npre.empty()?0:npre.back()));
            if(k<=0) return;
            while(w--&&k--) out((h*b+v)%m),pc('\n');
            if(k<=0) return;
        }
        dfs(p+1,(h*b+v)%m,npos,npre);
    }
}
signed main()
{   
    n=_,k=_,b=_,m=_;
    rt[n+1]=tr.build(1,1e5);
    for(rint i=1;i<=n;++i) a[i]=_,id[a[i]].push_back(i);
    for(rint i=n;i;--i)
    {
        rt[i]=tr.ins(rt[i+1],a[i],i);
    }
    dfs(1,0,{0},{1});
    return 0;
}//穗穗平安~
```
:::
