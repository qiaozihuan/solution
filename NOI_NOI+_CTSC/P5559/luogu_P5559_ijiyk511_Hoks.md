## 前言
重剖题单 part $2$ 里的好题，感觉对于推式子能力挺有帮助的。

刚好在[博客](https://www.luogu.com.cn/blog/Hok/cute-tree-decomposition)里把他当做了练习题，就来补篇题解吧。

感谢**御用纯情娇羞可爱内向小男娘** Loser_Syx 帮我找锅喵（所以他的 pass 代码是我的喵）。
## 思路分析
首先看题面，发现重点的那几句求答案的话可以转化为一句：给定一棵有黑白两种颜色点的树，求树上**所有黑点**到**指定的路径**的**最短距离之和**。

这边直接考虑大力，先把答案用式子表示出来：
$$\sum_{i\in S}dis(i,\operatorname{LCA}(x,y))-dis(\operatorname{LCA}(x,y),u)$$

这里的 S 表示黑点的集合，而 $u$ 表示 $i$ 与 $x\rightarrow y$ 这条路径的第一个交点。

式子有了，接着开始大力推。

1. 首先对于第一部分，这里我们就非常熟悉了，直接大力拆开即可，得到：
$$\sum_{i\in S}dep_i+dep_{\operatorname{LCA}(x,y)}-2\times dep_{\operatorname{LCA}(\operatorname{LCA}(x,y),i)}$$

这里又有三块了，第一块可以直接在标记黑白的时候处理出来，第二块直接大力算乘上倍数，第三块直接考虑大力树上询问就能 $\log$ 搞定。

2. 接着来考虑重复的路径该怎么计算。

考虑树剖推式子的源头 [P4211 [LNOI2014] LCA](https://www.luogu.com.cn/problem/P4211)。

类似的，我们也考虑用 $+1$ （这里的指的是加上边权，为了方便理解写作 $+1$）这样的方法来计算重复的路径。

具体操作即为：给这个黑点到根的路径全部 $+1$，到时候直接查询即可。

到这一步这道题的思路就可行了，接下来就是实现的问题了。
## 代码
```cpp
#include<bits/stdc++.h>
#define ls (p<<1)
#define rs (p<<1|1)
#define mid ((l+r)>>1)
#define int long long
using namespace std;
const int N=200010;
struct node
{int v,nxt,w;}e[N<<1];
int n,m,tot,cnt,sum;
int head[N],a[N],dfn[N],id[N],top[N];
int fa[N],son[N],si[N],dis[N],dep[N];
int s[N<<2],t[N<<2],lz[N<<2];
static char buf[1000000],*paa=buf,*pd=buf;
//#define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
inline int read(void){
    int u(0),t(1);char fc(getchar());
    while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
    while(isdigit(fc)) u=(u<<1)+(u<<3)+(fc^48),fc=getchar();
    return u*t;
}
inline void print(int u)
{
	if(u<0) putchar('-'),u=-u;
	if(u>9) print(u/10);
	putchar(u%10+'0');
}
void add(int u,int v,int w){e[++tot].v=v,e[tot].nxt=head[u],e[tot].w=w,head[u]=tot;}
void dfs1(int u,int ff)
{
	si[u]=1,fa[u]=ff;dep[u]=dep[ff]+1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v,w=e[i].w;
		if(v==ff) continue;
		a[v]=w,dis[v]=dis[u]+w,dfs1(v,u),si[u]+=si[v];
		if(si[v]>si[son[u]]) son[u]=v;
	}
}
void dfs2(int u,int topf)
{
	top[u]=topf,dfn[u]=++cnt,id[cnt]=u;
	if(son[u]) dfs2(son[u],topf);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==fa[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}
void build(int p,int l,int r)
{
	if(l==r) return void(s[p]=a[id[l]]);
	build(ls,l,mid),build(rs,mid+1,r),s[p]=s[ls]+s[rs];
}
void pushdown(int p){lz[ls]+=lz[p],lz[rs]+=lz[p],t[ls]+=s[ls]*lz[p],t[rs]+=s[rs]*lz[p];lz[p]=0;}
void modify(int p,int l,int r,int st,int ed,int k)
{
	if(l>=st&&r<=ed) return void(lz[p]+=k),void(t[p]+=k*s[p]);
	pushdown(p);
	if(mid>=st) modify(ls,l,mid,st,ed,k);
	if(mid<ed) modify(rs,mid+1,r,st,ed,k);
	t[p]=t[ls]+t[rs];
}
int query(int p,int l,int r,int st,int ed)
{
	if(l>=st&&r<=ed) return t[p];
	pushdown(p);int res=0;
	if(mid>=st) res=query(ls,l,mid,st,ed);
	if(mid<ed) res+=query(rs,mid+1,r,st,ed);
	return res;
}
int LCA(int x,int y)
{
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	return x;
}
int query(int x,int y)
{
	int res=0;
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		res+=query(1,1,n,dfn[top[x]],dfn[x]);x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	return res+query(1,1,n,dfn[x]+1,dfn[y]);
}
void ad(int u,int w)
{
	while(top[u]!=1) modify(1,1,n,dfn[top[u]],dfn[u],w),u=fa[top[u]];
	modify(1,1,n,2,dfn[u],w);
}
void over(int u)
{
	if(a[u]) sum-=dis[u],cnt--,ad(u,-1);
	else sum+=dis[u],cnt++,ad(u,1);
	a[u]^=1;
}
signed main()
{
    n=read(),m=read();read();
    for(int i=1,u,v,w;i<n;i++) u=read(),v=read(),w=read(),add(u,v,w),add(v,u,w);
    dfs1(1,0),dfs2(1,1);build(1,1,n);memset(a,0,sizeof a);cnt=0;
	for(int i=1;i<=n;i++) if(read()) over(i);
	for(int i=1,op,x,y,lca;i<=m;i++)
	{
		op=read(),x=read();
		if(op==1) over(x);
		else y=read(),lca=LCA(x,y),print(sum+cnt*dis[lca]-(query(1,lca)<<1)-query(x,y)),puts("");
	}
    return 0;
}
```
