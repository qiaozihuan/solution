说句闲话，强制在线就要 LCT 了吧。
## 思路流程
瞪眼出不产生环就好做了。  
::::info[证明]
连出一个 $k$ 个点的环需要至少 $k$ 条边，发现在连前 $k-1$ 条边后已经全部联通，不可能再连最后一条边，所以没有假。
::::  
那无向无环就是森林（题目不保证联通）。我们把操作离线，用并查集判断联通，建出总的一棵森林（或建立炒鸡源点连成一棵树），在这些树上树剖，修改操作要么连边要么区间标记，查询操作要么输出 ```-1``` 要么查询区间和，线段树即可。  
时间复杂度 $O(q\log^2 n)$。
## 代码实现
```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
#define debug(i) cout<<"Cute_MKS "<<i<<' '
#define ls k<<1
#define rs k<<1|1
const int N=5e5+10;
int n,q,sol[N][3],prt[N],tot,head[N],to[N],nxt[N],pd[N]; 
int fa[N],dep[N],seg[N],rev[N],top[N],siz[N],son[N];
struct Tree
{
	int l,r,s,d;
	#define l(i) t[i].l
	#define r(i) t[i].r
	#define s(i) t[i].s
	#define d(i) t[i].d
 }t[N<<2];
int find(int p){return p==prt[p]?p:prt[p]=find(prt[p]);}
inline void add(int a,int b)
{
	tot++;
	nxt[tot]=head[a];to[tot]=b;head[a]=tot;
}
void dfs1(int p,int f)
{
	dep[p]=dep[f]+1;fa[p]=f;siz[p]=1;
	for(int i=head[p];i;i=nxt[i])
	{
		int t=to[i];
		if(t==f) continue;
		dfs1(t,p);
		siz[p]+=siz[t];
		if(siz[t]>siz[son[p]]) son[p]=t;
	}
}
void dfs2(int p,int f,int tp)
{
	top[p]=tp;seg[p]=++seg[0];rev[seg[p]]=p;
	if(son[p]) dfs2(son[p],p,tp);
	for(int i=head[p];i;i=nxt[i])
	{
		int t=to[i];
		if(t==f||t==son[p]) continue;
		dfs2(t,p,t);
	}
}
void build(int k,int l,int r)
{
	l(k)=l,r(k)=r,s(k)=r-l+1,d(k)=0;
	if(l==r) return;
	int mid=l+r>>1;
	build(ls,l,mid);build(rs,mid+1,r);
}
inline void pushdown(int k)
{
	if(!d(k)) return;
	d(ls)=1;s(ls)=0;
	d(rs)=1;s(rs)=0;
}
void upt(int k,int x,int y)
{
	if(x>y) return;
	int l=l(k),r=r(k);
	if(l>=x&&r<=y)
	{
		s(k)=0;d(k)=1;
		return;
	}
	pushdown(k);
	int mid=l+r>>1;
	if(x<=mid) upt(ls,x,y);
	if(mid<y) upt(rs,x,y);
	s(k)=s(ls)+s(rs);
}
int que(int k,int x,int y)
{
	if(x>y) return 0;
	int l=l(k),r=r(k);
	if(l>=x&&r<=y) return s(k); 
	pushdown(k);
	int mid=l+r>>1,ans=0;
	if(x<=mid) ans=que(ls,x,y);
	if(mid<y) ans+=que(rs,x,y);
	return ans;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++) prt[i]=i;
	for(int i=1;i<=q;i++) 
	{
		cin>>sol[i][0]>>sol[i][1]>>sol[i][2];
		if(sol[i][0]==1)
		{
			int u=find(sol[i][1]),v=find(sol[i][2]);
			if(u!=v)
			{
				prt[u]=v;
				add(sol[i][1],sol[i][2]);
				add(sol[i][2],sol[i][1]);
			}
			else pd[i]=1;
		}
		else
		{
			int u=find(sol[i][1]),v=find(sol[i][2]);
			if(u==v) pd[i]=1; 
		}
	}
	for(int i=1;i<=n;i++) if(!fa[i]) dfs1(i,0);
	for(int i=1;i<=n;i++) if(!seg[i]) dfs2(i,0,i);
	build(1,1,n);
	for(int i=1;i<=q;i++)
	{
		if(sol[i][0]==1)
		{
			if(pd[i]==0) continue;
			int x=sol[i][1],y=sol[i][2],fx=top[x],fy=top[y];
			while(fx!=fy)
			{
				if(dep[fx]<dep[fy]) swap(x,y),swap(fx,fy);
				upt(1,seg[fx],seg[x]);
				x=fa[fx];fx=top[x]; 
			}
			if(dep[x]<dep[y]) swap(x,y);
			upt(1,seg[y]+1,seg[x]);
		}
		else
		{
			if(pd[i]==0){cout<<"-1\n";continue;}
			int x=sol[i][1],y=sol[i][2],fx=top[x],fy=top[y],ans=0;
			while(fx!=fy)
			{
				if(dep[fx]<dep[fy]) swap(x,y),swap(fx,fy);
				ans+=que(1,seg[fx],seg[x]);
				x=fa[fx],fx=top[x];
			}
			if(dep[x]<dep[y]) swap(x,y);
			ans+=que(1,seg[y]+1,seg[x]);
			cout<<ans<<'\n';
		}
	 } 
}

```
