# 思路：
看到最小值最大化想到用二分。对于每一个询问设二分的 $mid$ 为最小速度，如果一条边不用花钱就能达到 $mid$ 显然是不用管它的，如果花了钱还不能达到下界，那么过这个点的路径显然不能满足条件，如果花了钱可以让边的速度达到下界，就把这条边的权值加上，最后要问一条路径上的和，用树剖维护下就行了。优化成满分有两种做法，用主席树或整体二分，两种做法都有一个用双指针加边的环节，这里有一个细节，如果在一个 $mid$ 一条边花了钱刚好能满足，如果 $mid$ 变大了可能有不能满足，所以要用一个小根堆，把不合法的边踢出去。其他就没有什么难度了。复杂度 $O(n\log^3n)$。
# Code:
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read()
{
	int res=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9'){res=(res<<1)+(res<<3)+(c^48);c=getchar();}
	return res*f;
}
void write(int x)
{
	if(x<0){x=-x;putchar('-');}
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
struct edge
{
	int id,v,c,s;
}a[114514];
bool cmp1(edge x,edge y)
{
	return x.v<y.v;
}
struct que
{
	int u,v,w,id,l,r;
}q[114514];
bool cmp2(que x,que y)
{
	return (x.l+x.r>>1)<(y.l+y.r>>1);
}
struct node
{
	int nxt,to,id;
}e[114514<<1];
int head[114514],cnt_edge;
void add_edge(int u,int v,int id)
{
	e[++cnt_edge].to=v;
	e[cnt_edge].id=id;
	e[cnt_edge].nxt=head[u];
	head[u]=cnt_edge;
}
int n,m;
namespace Elaina		//树状数组，0记录答案，1标记不合法的边 
{
	int t[114514][2]; 
	inline int lowbit(int x){return x&-x;}
	inline void add(int x,int v,int id){for(;x<=n;x+=lowbit(x))t[x][id]+=v;}
	inline int Query(int x,int id){int res=0;for(;x;x-=lowbit(x))res+=t[x][id];return res;}
	inline int query(int x,int y,int id){return x>y?0:Query(y,id)-Query(x-1,id);}
}
int siz[114514],f[114514],dep[114514],son[114514],top[114514],dfn[114514],cnt;
void dfs1(int u,int fa)
{
	f[u]=fa;
	siz[u]=1;
	dep[u]=dep[fa]+1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==fa) continue;
		a[e[i].id].id=v;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[son[u]]<siz[v])
			son[u]=v;
	}
}
void dfs2(int u,int t)
{
	top[u]=t;
	dfn[u]=++cnt;
	if(son[u]) dfs2(son[u],t);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==f[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}
int query(int x,int y)
{
	int res=0;
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		res+=Elaina::query(dfn[top[x]],dfn[x],0);
		if(Elaina::query(dfn[top[x]],dfn[x],1)) return 1e18+10;
		x=f[top[x]];
	}
	if(dfn[x]>dfn[y]) swap(x,y);
	res+=Elaina::query(dfn[x]+1,dfn[y],0);
	if(Elaina::query(dfn[x]+1,dfn[y],1)) return 1e18+10;
	return res;
}
int ans[114514];
priority_queue<pair<int,int> >pq;
signed main()
{
	freopen("road.in","r",stdin);
	freopen("road.out","w",stdout);
	n=read();
	for(int i=1;i<n;i++)
	{
		int x=read(),y=read(),v=read(),c=read(),s=read();
		add_edge(x,y,i);add_edge(y,x,i);
		a[i].v=v,a[i].c=c,a[i].s=s;
	}
	dfs1(1,0);
	dfs2(1,1);
	m=read();
	for(int i=1;i<=m;i++)
		q[i].u=read(),q[i].v=read(),q[i].w=read(),q[i].l=1,q[i].r=1e9,q[i].id=i;
	sort(a+1,a+n,cmp1);
	for(int t=1;t<=30;t++)                //非递归整体二分，不带修的题用这个很好打 
	{
		memset(Elaina::t,0,sizeof Elaina::t);
		while(pq.size()) pq.pop();
		sort(q+1,q+m+1,cmp2);
		int cur=1;
		for(int i=1;i<=m;i++)
		{
			if(q[i].l>q[i].r) continue;
			int mid=q[i].l+q[i].r>>1;
			while(cur<n&&a[cur].v<mid)
			{
				if(a[cur].s>=mid)
				{
					Elaina::add(dfn[a[cur].id],a[cur].c,0);
					pq.push(make_pair(-a[cur].s,cur));
				}
				else Elaina::add(dfn[a[cur].id],1,1);
				++cur;
			}
			while(pq.size()&&-pq.top().first<mid)   //把不合法的边踢了 
			{
				int cur=pq.top().second;
				Elaina::add(dfn[a[cur].id],1,1);
				pq.pop();
			}
//			cout<<mid<<" "<<q[i].id<<" "<<query(q[i].u,q[i].v)<<" "<<q[i].l<<" "<<q[i].r<<endl;
			if(query(q[i].u,q[i].v)<=q[i].w&&query(q[i].u,q[i].v)>=0)      //合法就提高下界，不合法就降低下界 
				q[i].l=mid+1,ans[q[i].id]=mid;
			else q[i].r=mid-1;
		}
	}
	for(int i=1;i<=m;i++)	
		write(ans[i]),puts("");
	return 0;
}
```
