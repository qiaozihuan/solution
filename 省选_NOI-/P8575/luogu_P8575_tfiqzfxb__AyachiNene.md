# 思路：
如果一个点对 $(x,y)$ 对答案有贡献，那么要满足：一，$x$ 在 $y$ 的子树内；二，$red_x\leq red_y$；三，$blue_x\leq blue_y$。在子树内可以转化为 dfs 序的比较。dfs 序的判断有两维，看起来是四位偏序，但其实还是三维偏序，因为 dfs 序实际上只限制了在子树中的点的 dfs 序范围，所以直接就是三维偏序板子了。
# Code：
```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read()
{
	int res=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9'){res=(res<<1)+(res<<3)+(c^48);c=getchar();}
	return res*f;
}
void write(int x)
{
	if(x<0){x=-x;putchar('-');}
	if(x>9)write(x/10);
	putchar(x%10+'0');
}
int t[114514<<2];
inline int lowbit(int x)
{
	return x&-x;
}
inline void add(int x,int v)
{
	for(;x<=2e5;x+=lowbit(x))
		t[x]+=v;
}
inline int query(int x)
{
	int res=0;
	for(;x;x-=lowbit(x))
		res+=t[x];
	return res;
}
struct node
{
	int nxt,to;
}e[114514<<2];
int head[114514<<1],cnt_edge;
void add_edge(int u,int v)
{
	e[++cnt_edge].to=v;
	e[cnt_edge].nxt=head[u];
	head[u]=cnt_edge;
}
struct Elaina
{
	int a,b,c;
}q[114514<<2];
int dfn[114514<<1],cnt;
bool cmp1(Elaina x,Elaina y)
{
    if(x.a==y.a)
    {
    	if(x.b==y.b)
			return dfn[x.c]>dfn[y.c];
 		return x.b<y.b;
    }
    return x.a<y.a;
}
bool cmp2(Elaina x,Elaina y)
{
	if(x.b==y.b)
		return dfn[x.c]>dfn[y.c];
    return x.b<y.b;
}
int n,a[114514<<1],b[114514<<1];
int cnt_ls,bkt[114514<<2];
int ans[114514<<1];
int siz[114514<<1];
void dfs(int u,int fa)
{
	dfn[u]=++cnt;
	siz[u]=1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==fa)
			continue;
		dfs(v,u);
		siz[u]+=siz[v];
	}
}
void cdq_solve(int l,int r)
{
	if(l>=r)
		return;
	int mid=l+r>>1;
	cdq_solve(l,mid);
	cdq_solve(mid+1,r);
	sort(q+l,q+mid+1,cmp2);
	sort(q+mid+1,q+r+1,cmp2);
	int cur=l;
	for(int i=mid+1;i<=r;i++)
	{
		while(q[cur].b<=q[i].b&&cur<=mid)
		{
			add(dfn[q[cur].c],1);
			++cur; 
		}
		ans[q[i].c]+=query(dfn[q[i].c]+siz[q[i].c]-1)-query(dfn[q[i].c]);
	}
	for(int i=l;i<cur;i++)
		add(dfn[q[i].c],-1);
}
int main()
{
	n=read();
	for(int i=1;i<n;i++)
	{
		int u=read(),v=read();
		add_edge(u,v);
		add_edge(v,u);
	}
	for(int i=1;i<=n;i++)
		a[i]=read(),b[i]=read(),bkt[++cnt_ls]=a[i],bkt[++cnt_ls]=b[i];
	sort(bkt+1,bkt+cnt_ls+1);
	int tot=unique(bkt+1,bkt+cnt_ls+1)-bkt-1;
	for(int i=1;i<=n;i++)
	{
		a[i]=lower_bound(bkt+1,bkt+tot+1,a[i])-bkt;
		b[i]=lower_bound(bkt+1,bkt+tot+1,b[i])-bkt;
	}
	dfs(1,0);
	for(int i=1;i<=n;i++)
		q[i].a=a[i],q[i].b=b[i],q[i].c=i;
	sort(q+1,q+n+1,cmp1);
	cdq_solve(1,n);
	for(int i=1;i<=n;i++)
		if(ans[i])
			write(ans[i]),puts("");
}
```
