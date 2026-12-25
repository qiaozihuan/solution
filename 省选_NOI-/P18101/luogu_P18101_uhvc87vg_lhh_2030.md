[AC 记录](https://www.luogu.com.cn/record/312241395)。

发现一个操作有用是他没有被后面的覆盖。

于是我们设置一个 $vis[i]=t$，表示第 $i$ 次操作会被 $[i+1-t]$ 这些操作覆盖。

于是问题转化为 $l,r$ 区间内有多少 $vis[i]>r$。

这个可以用树状数组维护，vis 可以用单调栈和线段树维护。

我们先用单调栈维护同类型覆盖，然后思考要怎么维护两种类型合并覆盖，发现可以设一个 $u[i]=j$，表示 $i$ 和 $j$ 可以覆盖全部，边界条件是如果他是操作 $0$ 且 $x=n,u[i]=i$，它不需要和别人组队，同理如果他是操作 $1$ 且 $x=1$，$u[i]=i$。

最后很明显 $vis[i]$ 要和 $u$ 后缀 min 取 min。

代码有点史。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define szy(FILE) freopen(FILE".in","r",stdin);freopen(FILE".out","w",stdout);
const int N=5e5+10;
int read()
{
    int t=1,x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-') t=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
        x=(x<<3)+(x<<1)+(ch^48);
        ch=getchar();
    }
    return t*x;
}
void print(int x)
{
    if(x<0)
    {
        putchar('-');
        x=-x;
    }
    if(x>9) print(x/10);
    putchar(x%10+'0');
}
int n,m,q;
int op[N],x[N];
vector<pair<int,int> > que[N];
struct node{int op,x;}o[N];
int vis[N],tree[N];
inline void add(int x,int d)
{
    while(x<=m)
    {
        tree[x]+=d;
        x+=(x&(-x));
    }
}
inline int ask(int x)
{
    int res=0;
    while(x)
    {
        res+=tree[x];
        x-=(x&(-x));
    }
    return res;
}
int ans[N];
vector<int> tt[N];
int u[N];
int minn1[N*30],minn2[N*30];
int ls[N*30],rs[N*30];
int lc[N*30],rc[N*30];
int tot1,tot2;
inline void change1(int &p,int l,int r,int x,int v)
{
    if(!p) p=++tot1;
    if(l==r)
    {
        minn1[p]=v;
        return ;
    }
    int mid=l+r>>1;
    if(x<=mid) change1(ls[p],l,mid,x,v);
    else change1(rs[p],mid+1,r,x,v);
    if(minn1[ls[p]]==0) minn1[ls[p]]=m+1;
    if(minn1[rs[p]]==0) minn1[rs[p]]=m+1;
    minn1[p]=min(minn1[ls[p]],minn1[rs[p]]);
}
inline void change2(int &p,int l,int r,int x,int v)
{
    if(!p) p=++tot2;
    if(l==r)
    {
        minn2[p]=v;
        return ;
    }
    int mid=l+r>>1;
    if(x<=mid) change2(lc[p],l,mid,x,v);
    else change2(rc[p],mid+1,r,x,v);
    if(minn2[lc[p]]==0) minn2[lc[p]]=m+1;
    if(minn2[rc[p]]==0) minn2[rc[p]]=m+1;
    minn2[p]=min(minn2[lc[p]],minn2[rc[p]]);
}
inline int query1(int p,int l,int r,int L,int R)
{
    if(!p) return m+1;
    if(L<=l&&r<=R) return minn1[p];
    int mid=l+r>>1;
    int ans=m+1;
    if(L<=mid) ans=min(ans,query1(ls[p],l,mid,L,R));
    if(R>mid) ans=min(ans,query1(rs[p],mid+1,r,L,R));
    return ans;
}
inline int query2(int p,int l,int r,int L,int R)
{
    if(!p) return m+1;
    if(L<=l&&r<=R) return minn2[p];
    int mid=l+r>>1;
    int ans=m+1;
    if(L<=mid) ans=min(ans,query2(lc[p],l,mid,L,R)) ;
    if(R>mid) ans=min(ans,query2(rc[p],mid+1,r,L,R));
    return ans;
}
signed main()
{
   //szy("input")
    n=read(),m=read(),q=read();
    for(int i=1;i<=m;i++) vis[i]=m+1,u[i]=m+1;
    for(int i=1;i<=m;i++) 
    {
        op[i]=read(),x[i]=read();
        o[i]={op[i],x[i]};
    }
    stack<int> zhan;
    for(int i=m;i>=1;i--)
    {
        if(op[i]==1) continue;
        while(zhan.size()&&x[zhan.top()]<x[i]) zhan.pop();
        if(zhan.size()) vis[i]=zhan.top();
        zhan.push(i);
    }
    stack<int> ppp;
    for(int i=m;i>=1;i--)
    {
        if(op[i]==0) continue;
        while(ppp.size()&&x[ppp.top()]>x[i]) ppp.pop();
        if(ppp.size()) vis[i]=ppp.top();
        ppp.push(i);
    }
    int rt1=0,rt2=0;
    for(int i=m;i>=1;i--)
    {
        if(op[i]==0) u[i]=query1(rt1,1,1000000000,1,x[i]+1);
        if(op[i]==1) change1(rt1,1,1000000000,x[i],i);
        if(op[i]==1) u[i]=query2(rt2,1,1000000000,x[i]-1,1000000000);
        if(op[i]==0) change2(rt2,1,1000000000,x[i],i);
        if(op[i]==0&&x[i]==n) u[i]=i;
        if(op[i]==1&&x[i]==1) u[i]=i;
    }
    int minn=m+1;
    for(int i=m;i>=1;i--) 
    {
        vis[i]=min(vis[i],minn);
        minn=min(minn,u[i]);
    }
    for(int i=1;i<=m;i++) tt[vis[i]].push_back(i);
    for(int i=1;i<=q;i++)
    {
        int l=read(),r=read();
        que[r].push_back({l,i});
    } 
    for(int r=m;r>=1;r--)
    {
        for(auto x:tt[r+1]) add(x,1);
        for(auto [l,i]:que[r]) ans[i]=ask(r)-ask(l-1);
    }
    for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
    return 0;
}
```
