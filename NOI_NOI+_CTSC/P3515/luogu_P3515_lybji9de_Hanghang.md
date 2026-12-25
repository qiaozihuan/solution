介绍一种简单无脑的算法。

摘自 [我的博客](https://www.cnblogs.com/Hanghang007/p/17722117.html)

首先你需要会李超线段树。

注意到李超线段树中有一个函数 Ans(看模板) 是用来计算函数在一个点的取值。

我们如果将我们要求的函数(非直线)的解析式带入，就解决了问题。

把绝对值拆开，正反维护各维护一边

把 $a_j+\sqrt{i-j}$ 看成函数，套上李超线段树求最大值

注意到开根运算是有定义域的，一种无脑的做法就是插入到一段区间内。

巧妙的方法是重定义开根运算，如果遇到负数就设成负无穷。

为什么不会出 bug 呢？注意到询问单调递增且都比所有插入的 $j$ 都大，那么也就不会访问到开根负数的地方。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef double db;
typedef long long ll;
const int N=5e5+3;
const db eps=1e-10;
int n,rt,a[N],sx[N],sy[N];
struct Fun{int h,g;}p[N];
struct LCT
{
    int tot=0,o=0;
    struct Tree{int lc,rc,id;}tr[N];
    int dcmp(db x,db y){return x-y>eps?1:y-x>eps?-1:0;}
    db sqr(db x){return dcmp(0,x)==1?-1e9:sqrt(x);}
    db Ans(int id,int x){return (db)p[id].h+sqr((!o)?x-p[id].g:p[id].g-x);}
    #define ls (tr[p].lc)
    #define rs (tr[p].rc) 
    #define mi ((l+r)>>1)
    void Upd(int &p,int l,int r,int u)
    {
        if(!p){p=++tot;tr[p].id=u;return;}
        int &v=tr[p].id;
        if(dcmp(Ans(u,mi),Ans(v,mi))==1)swap(u,v);
        if(dcmp(Ans(u,l),Ans(v,l))==1)Upd(ls,l,mi,u);
        if(dcmp(Ans(u,r),Ans(v,r))==1)Upd(rs,mi+1,r,u);
    }
    db Ask(int p,int l,int r,int d)
    {
        if(!p)return 0;
        db ans=Ans(tr[p].id,d);
        if(l==r)return ans;
        return max(ans,d<=mi?Ask(ls,l,mi,d):Ask(rs,mi+1,r,d));
    }
    void Clear()
    {
        for(int i=1;i<=tot;i++)tr[i].lc=tr[i].rc=tr[i].id=0;
        tot=rt=0;o=1;
    }
}T;
int main()
{
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i],p[i]={a[i],i};
    for(int i=1;i<=n;i++)sx[i]=ceil(T.Ask(1,1,n,i)),T.Upd(rt,1,n,i);
    T.Clear();
    for(int i=n;i>=1;i--)sy[i]=ceil(T.Ask(1,1,n,i)),T.Upd(rt,1,n,i);
    for(int i=1;i<=n;i++)cout<<max(max(sx[i],sy[i])-a[i],0)<<endl;
}
```
