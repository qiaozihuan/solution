## 前言
补树剖题单的时候突然发现的简单题，就来水了下，结果出了一堆锅，警钟长鸣。
## 思路分析
首先看下题目条件里得分是 $w_x \bmod w_y$，带个取模，有点不好做啊。

实际上我们可以发现这个取模就是用来吓人的，显然的是当 $w_y$ 为最大值，$w_x$ 为次大值时得分最大。

给个简短证明：$w_x$ 为次大值，所以能比 $w_x$ 更大的得分只有最大值 $w_y$。

但是当我们把 $w_y$ 作为被取模的数时，限制得分最大值的东西变成了模数。

也就是得分肯定会小于模数。

而此时最大的模数便是次大值 $w_x$。

所以这样的得分是小于 $w_x \bmod w_y$ 的。

也就是得分即为次大值。

okkkk，有了一个小推论再来看这题，小 A 的得分就很好算了。

直接树剖把路径剖分为链，链再用线段树合并大力维护次大值即可。

这个时候我们发现题目里还让我们求小 B 的得分最大值。

因为是整颗树中的数（除小 A 选择的两个外）都可以选择。

所以直接考虑 STL 中的 multiset 来维护。

至此便完成了本题，只不过我在实现的时候写了三个大锅。

**下面的三个锅如果全部看出来，请评论写出错误的地方并修正，悬赏一关捏。**

```cpp
void add(int u,int v){e[++tot].v=v,e[tot].nxt=head[u];head[u]=e[tot].nxt;}
```

```cpp
void dfs1(int u,int ff)
{
	fa[u]=ff,dep[u]=dep[ff]+1,si[u];
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].v;
		if(v==ff) continue;
		dfs1(v,u);si[u]+=si[v];
		if(si[son[u]]<si[v]) son[u]=v;
	}
}
```

```cpp
else
{
	tree ans=query(1,1,n,x,y);
	if(ans.mxx==-1){puts("-1");continue;}
	print(ans.mxx),putchar(' ');
	b.erase(b.find(ans.mx)),b.erase(b.find(ans.mxx));
	print(*(--b.lower_bound(*--b.end())));
	b.insert(ans.mx),b.insert(ans.mxx);puts("");
}
```
## 代码
为了找锅的进行，完整代码就不贴了捏，但是会给出树链查询以及线段树部分。

```cpp
#include <bits/stdc++.h>
#define ls (p<<1)
#define rs (p<<1|1)
#define mid ((l+r)>>1)
#define int long long
using namespace std;
const int N=100010,INF=0x3f3f3f3f3f3f3f3f;
struct edge
{int v,nxt;}e[N<<1];
struct tree
{int mx,mxx;}t[N<<2];
int n,q,tot,cnt;
int head[N],top[N],dfn[N],id[N],a[N];
int fa[N],son[N],si[N],dep[N];
multiset<int>b;
static char buf[1000000],*paa=buf,*pd=buf;
#define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
inline int read(void){
    int x(0),a(1);char fc(getchar());
    while(!isdigit(fc)){if(fc=='-') a=-1;fc=getchar();}
    while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
    return x*a;
}
inline void print(int x)
{
	if(x<0) putchar('-'),x=-x;
	if(x>9) print(x/10);
	putchar(x%10+'0');
}
第一个锅喵
第二个锅喵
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
tree merge(tree a,tree b)
{
	int mx=max(a.mx,b.mx);
	return {mx,max(a.mx==mx?a.mxx:a.mx,b.mx==mx?b.mxx:b.mx)}; 
}
void build(int p,int l,int r)
{
	if(l==r) return void(t[p]={a[id[l]],-1});
	build(ls,l,mid),build(rs,mid+1,r);
	t[p]=merge(t[ls],t[rs]);
}
void modify(int p,int l,int r,int x,int k)
{
	if(l==r&&l==x) return void(a[id[l]]+=k),void(t[p].mx=a[id[l]]),void(t[p].mxx=-1);
	if(mid>=x) modify(ls,l,mid,x,k);
	else modify(rs,mid+1,r,x,k);
	t[p]=merge(t[ls],t[rs]);
}
tree query(int p,int l,int r,int s,int e)
{
	if(s<=l&&r<=e) return t[p];
	tree res={-1,-1};
	if(s<=mid) res=merge(res,query(ls,l,mid,s,e));
	if(mid<e) res=merge(res,query(rs,mid+1,r,s,e));
	return res;
}
tree query(int x,int y)
{
	tree ans={-1,-1};
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		ans=merge(ans,query(1,1,n,dfn[top[x]],dfn[x]));
		x=fa[top[x]];
	}
	if(dfn[x]>dfn[y]) swap(x,y);
	return merge(ans,query(1,1,n,dfn[x],dfn[y]));
}
signed main()
{
	n=read();
	for(int i=1,u,v;i<n;i++) u=read(),v=read(),add(u,v),add(v,u);
	for(int i=1;i<=n;i++) a[i]=read(),b.insert(a[i]);
	dfs1(1,0),dfs2(1,1),build(1,1,n);q=read();
	for(int i=1,op,x,y;i<=q;i++)
	{
		op=read(),x=read(),y=read();
		if(op==0)
		{
			b.erase(b.find(a[x]));b.insert(a[x]+y);
			modify(1,1,n,dfn[x],y);
		}
		第三个锅喵
	}
	return 0;
}
```
