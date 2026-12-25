为了方便将删边做成加边是显然的，第二个询问明显是在问两个点是否在一个边双里。

用 LCT 维护原图的连通块的生成树森林，先预处理剩下的边，把最后剩下的边先连起来，对于连边，先赋个正边权，如果连完后形成一个边双，可以将边双抽出来全部赋成 0 的权，判断是否在一个边双里就就看路径上的边权和是否为零，也可以抽出来后缩成一个点用并查集维护。

判断边是否被删过可以用 map ，还要判原图上是否有这条边，赋边权可以在两点间用一个点连接，赋个正点权。
```cpp
#include<cstdio>
#include<algorithm>
#include<cctype>
#include<map>
#define ls(p) tr[(p)].son[0]
#define rs(p) tr[(p)].son[1]
#define fa(p) tr[(p)].fa
using namespace std;
int n,m,q,tot;
template<typename type>
inline void read(type &x)
{
    x=0;bool flag(0);char ch=getchar();
    while(!isdigit(ch)) flag=ch=='-',ch=getchar();
    while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    flag?x=-x:0;
}
const int MAXN=2e5+10;
map<pair<int,int>,bool>de;
map<pair<int,int>,bool>vis;
char opt[MAXN][5];
int ans[MAXN];
struct BST
{
    int fa,son[2],sum,val;
    bool rev,tag;
}tr[MAXN<<1];
struct Edge 
{
    int u,v;
}e[MAXN];
struct Node
{
    int u,v;
}qu[MAXN];
inline bool nroot(int p)
{
    return (p==rs(fa(p)))||(p==ls(fa(p)));
}
inline int dire(int p)
{
    return p==rs(fa(p));
}
inline void rever(int p)
{
    if(!p) return;
    tr[p].rev^=1;
    swap(ls(p),rs(p));
}
inline void mdf(int p)
{
    if(!p) return;
    tr[p].tag=1;
    tr[p].sum=tr[p].val=0;
}
inline void push_down(int p)
{
    if(tr[p].rev)
    {   
        rever(ls(p));
        rever(rs(p));
        tr[p].rev=0;
    }
    if(tr[p].tag)
    {
        mdf(ls(p));
        mdf(rs(p));
        tr[p].tag=0;
    }
}
inline void push_up(int p)
{
    tr[p].sum=tr[ls(p)].sum+tr[rs(p)].sum+tr[p].val;
}
inline void rotate(int p)
{
	int tmpf=tr[p].fa,dir1=dire(p),tmpg=tr[tmpf].fa;
	if(nroot(tmpf))
	{
		int dir2=dire(tmpf);
		tr[tmpg].son[dir2]=p;
	}
	if(tr[p].son[dir1^1])
	{
		tr[tr[p].son[dir1^1]].fa=tmpf;
	}
	int w=tr[p].son[dir1^1];
	tr[tmpf].son[dir1]=w;
	tr[p].son[dir1^1]=tmpf;
	tr[tmpf].fa=p;
	tr[p].fa=tmpg;
	push_up(tmpf);
    push_up(p);
}
int st[MAXN],tail;
inline void update(int p)
{
	st[tail=1]=p;
	int tmp=p;
	while(nroot(tmp)) st[++tail]=tmp=tr[tmp].fa;
	while(tail) push_down(st[tail--]);
	return;
}
inline void Splay(int p)
{
    update(p);
    int tmpf;
    while(nroot(p))
    {
        tmpf=fa(p);
        if(nroot(tmpf)) rotate(dire(p)^dire(tmpf)?p:tmpf);
        rotate(p);
    }
    push_up(p);
}
inline void access(int p)
{
    for(int tmp=0;p;tmp=p,p=tr[p].fa)
    {
        Splay(p);
        rs(p)=tmp;
        push_up(p);
    }
}
inline void make_root(int p)
{
    access(p);
    Splay(p);
    rever(p);
}
inline int find_root(int p)
{
    access(p);
    Splay(p);
    push_down(p);
    while(ls(p)) p=ls(p),push_down(p);
    Splay(p);
    return p;
}
inline void split(int x,int y)
{
    make_root(x);
    access(y);
    Splay(y);
}
inline void link(int x,int y)
{
    make_root(x);
    if(find_root(y)==x)
    {
        access(y);
        Splay(y);
        mdf(y);
    } 
    else
    {
        tr[++tot].val=1;
        fa(x)=tot;
        fa(tot)=y;//可以认为加了两条虚边，split时虚边会被算进去
    }
}
int main()
{
#ifndef ONLINE_JUDGE
    freopen("1.in","r",stdin);
#endif
    read(n),read(m),read(q);
    tot=n;
    for(int i=1,x,y;i<=m;++i)
    {
        read(x),read(y);
        if(x>y) swap(x,y);
        e[i]={x,y};
        vis[{x,y}]=1;
    }
    for(int i=1;i<=q;++i)
    {
        scanf("%s",opt[i]);
        read(qu[i].u),read(qu[i].v);
        if(qu[i].u>qu[i].v) swap(qu[i].u,qu[i].v);
        if((vis[{qu[i].u,qu[i].v}])&&(opt[i][0]=='Z')) de[{qu[i].u,qu[i].v}]=1;
    }
    for(int i=1,x,y;i<=m;++i)
    {
        x=e[i].u,y=e[i].v;
        if(de[{x,y}]==0) link(x,y);
    }
    for(int i=q,x,y;i>=1;--i)
    {
        x=qu[i].u,y=qu[i].v;
        if(opt[i][0]=='Z')
        {
            if(vis[{x,y}]) link(x,y);
        }
        else
        {
            if(find_root(x)!=find_root(y)) ans[i]=0;
            else
            {
                split(x,y);
                if(tr[y].sum==0) ans[i]=1;
                else ans[i]=0;
            }
        }
    }
    for(int i=1;i<=q;++i)
    {
        if(opt[i][0]=='P')
        {
            puts(ans[i]?"TAK":"NIE");
        }
    }
    return 0;
}
```
