首先子序列是具有传递性的。

我们定义 $a\preceq b$ 表示 $a$ 是 $b$ 的子序列，假设我们现在维护一个子序列串：
$$
c_1\preceq c_2\preceq \dots \preceq c_n
$$

如果我们现在要加入 $p$ 只需要判断 $c_n\preceq p$ 即可。

而这个答案的字符串长度肯定是单调递增的。

这个时候显而易见有一个贪心，我们按照每个字符串长度排序，然后判断是否可以接，可以就直接接上去。

但是这个题困难在答案可以存在两个子序列串，如果我们在 $c_{1,n}$ 处可以用 $p,q$ 而我们维护的另一个串 $c_{2,m}$ 也可以加入 $p,q$ 可能在未来我们加入一个串时不满足子序列的性质，导致原来可能成立的答案失败。

于是我们考虑维护一个 $(a,b)$ 表示我们现在维护的子序列串末尾是 $(a,b)$ 现在考虑加入一个字符串 $x$：

- 若 $a\preceq x$ 且 $b\preceq x$ 那么产生 $(a,x)$ 和 $(x,b)$ 两个候选。
- 若只有 $a\preceq x$ 或 $b\preceq$ 那么变为 $(x,b)$ 或 $(a,x)$。
- 若存在两个候选 $(a,x)$ $(x,b)$ 现在加入 $y$：
  - 如果 $x\preceq y$ 由传递性自有 $a\preceq y$ 和 $b\preceq y$ 那么产生 $(a,y)$，$(y,b)$，$(y,x)$ 三个候选，这里因为子序列具有传递性，贪心的想，能接在 $x$ 后的肯定可以接在 $a$ 后面，我们想要有解，保留 $(a,y)$ 与 $(y,b)$ 即可。
  - 如果 $a\preceq y$ 或 $b\preceq y$ 候选变为 $(x,y)$。


记得记录一下这个链尾的前驱，还原答案。

:::success[[Ac Code](https://www.luogu.com.cn/record/306609006)]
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
// #define int long long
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
const int N=5010;
struct oi
{
    char c[N];
    int siz,nxt[N][4];
}c[N];
short vis[N][N];
inline bool cmp(const int &x,const int&y)
{
    return c[x].siz<c[y].siz;
}
inline int z(const char &x)
{
    if(x=='A') return 1;
    if(x=='C') return 2;
    return 3;
}
int n,cnt,ans[N],anss[N],s,ss,ord[N];;
inline bool check(rint x,rint y)
{
    // cerr<<x<<' '<<y<<endl;
    if(x==n+1) return 1;
    x=ord[x],y=ord[y];
    if(vis[x][y]!=-1) return vis[x][y];
    if(c[x].siz>c[y].siz) return vis[x][y]=0;
    if(c[x].siz==c[y].siz)
    {
        for(rint j=1;j<=c[y].siz;++j)
        {
            if(c[y].c[j]!=c[x].c[j]) return vis[x][y]=0;
        }
    }
    else
    {
        rint k=0;
        for(rint j=1;j<=c[x].siz;++j)
        {
            if(c[y].nxt[k][z(c[x].c[j])]<=c[y].siz) 
            {
                k=c[y].nxt[k][z(c[x].c[j])];
            }
            else return vis[x][y]=0;
        }
    }
    return vis[x][y]=1;
}

struct node
{
    int pr,id,idd;
}tr[N<<1];
inline int neo(rint pr,rint x,rint y)
{
    tr[++cnt]={pr,x,y};
    return cnt;
}
signed main()
{   
    // freopen("evolve.in","r",stdin);
    // freopen("evolve.out","w",stdout);
    n=_;
    for(rint i=0;i<=n;++i)
    {
        scanf("%s",c[i].c+1);
        ord[i]=i;
        c[i].siz=strlen(c[i].c+1);
        rint las[4]={0,c[i].siz+1,c[i].siz+1,c[i].siz+1};
        for(rint j=c[i].siz;j>=0;--j)
        {
            for(rint k=1;k<=3;++k)
            {
                c[i].nxt[j][k]=las[k];
            }
            las[z(c[i].c[j])]=j;
        }
    }     
    for(rint i=0;i<=n;++i)
    {
        for(rint j=0;j<=n;++j) vis[i][j]=-1;
    }
    if(n==1)
    {
        if(check(1,0))
        {
            puts("1 0");
            for(rint i=1;i<=c[1].siz;++i) pc(c[1].c[i]);
        }
        else puts("impossible");
        return 0;
    }
    sort(ord+1,ord+n+1,cmp);
    for(rint i=1;i<=n;++i)
    {
        if(!check(i,0)) return puts("impossible"),0;
    }
    bool ok=1;
    rint ls=0,lss=0;
    for(rint i=1;i<=n;++i)
    {
        if(ls&&lss)
        {
            rint ca=check(tr[ls].id,i),cb=check(tr[lss].idd,i),cx=check(tr[ls].idd,i);
            if(cx) ls=neo(ls,tr[ls].id,i),lss=neo(lss,i,tr[lss].idd);
            else if(ca||cb)
            {
                if(ca) ls=neo(ls,i,tr[ls].idd);
                else ls=neo(lss,tr[lss].id,i);
                lss=0;
            }
            else {ok=0;break;}
        }
        else if(ls)
        {
            bool cs=check(tr[ls].id,i),css=check(tr[ls].idd,i);
            if(cs&&css)
            {
                lss=neo(ls,i,tr[ls].idd),ls=neo(ls,tr[ls].id,i);
            }
            else if(cs) ls=neo(ls,i,tr[ls].idd);
            else if(css) ls=neo(ls,tr[ls].id,i);
            else {ok=0;break;}
        }
        else ls=neo(0,i,n+1);
    }
    if(!ok) return puts("impossible"),0;
    // vector<int>ans,anss;
    for(rint i=ls;i;i=tr[i].pr)
    {
        rint p=tr[i].pr;
        if(tr[i].id!=tr[p].id&&tr[i].id<=n&&tr[i].id) ans[++s]=(tr[i].id);
        if(tr[i].idd!=tr[p].idd&&tr[i].idd<=n&&tr[i].idd) anss[++ss]=(tr[i].idd);
    }
    reverse(ans+1,ans+s+1);
    reverse(anss+1,anss+ss+1);
    out(s),pc(' '),out(ss),pc('\n');
    for(rint i=1;i<=s;++i) 
    {
        rint x=ord[ans[i]];
        for(rint i=1;i<=c[x].siz;++i) pc(c[x].c[i]);
        pc('\n');
    }
    for(rint i=1;i<=ss;++i) 
    {
        rint x=ord[anss[i]];
        for(rint i=1;i<=c[x].siz;++i) pc(c[x].c[i]);
        pc('\n');
    }
    return 0;
}//穗穗平安~
```
:::
