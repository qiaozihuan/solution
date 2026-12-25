本题极其考察代码能力。

思路：对于根 $r$，二分答案 $x$，进行以下操作：
1. 找到一个最深的点。
2. 找到其 $x-1$ 级祖先 $c$，然后建边 $r-c$，可以用线段树维护该操作。
3. 重复操作 $1$ 和 $2$，共 $k$ 次。
4. 判断最深的点的深度是否小于等于 $x$。

这样做单次复杂度为 $O(k\log n)$，现在关键在于如何快速切换根结点。那么我们就需要快速计算换根后新树的深度和新树的 $k$ 级祖先。
- 计算新树的深度：直接线段树，全局 $+1$，子树 $-2$ 即可。
- 计算新树的 $k$ 级祖先，就相当于 $r-u$ 路径上的一个点，我们分类讨论一下，具体的，记 $lc$ 表示 $r$ 和 $u$ 的最近公共祖先，处理答案在 $r-lc$ 路径上、答案在 $lc-u$ 路径上这两种情况即可。

这样写就能够实现 $O(nk\log^2n)$ 处理答案了。此外，我们注意到相邻节点的答案之差一定不超过 $1$，那么我们就能够做到 $O(nk\log n)$ 了。

代码非常难写：
```cpp
#include<bits/stdc++.h>
#define pa pair<int,int>
using namespace std;
const int N=200005,M=20;
int n,k,t,ans[N],XT[N<<2],tag[N<<2],pos[N<<2];
int be[N],en[N],up[N][M],dfncnt,sz[N],dep[N];
int rev[N];
vector<int>R[N];
inline int read()
{
	int x=0;char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c>='0'&&c<='9')
		x=(x<<1)+(x<<3)+c-'0',c=getchar();
	return x;
}
void build(int l,int r,int k)
{
	if(l==r)
	{
		pos[k]=l;
		return ;
	}
	int mid=(l+r)>>1;
	build(l,mid,k<<1),
	build(mid+1,r,k<<1|1);
}
void change(int l,int r,int k,int x,int y,int z)
{
	if(x<=l&&r<=y)
	{
		XT[k]+=z,
		tag[k]+=z;
		return ;
	}
	if(tag[k])
	{
		tag[k<<1]+=tag[k],
		XT[k<<1]+=tag[k];
		tag[k<<1|1]+=tag[k],
		XT[k<<1|1]+=tag[k];
		tag[k]=0;
	}
	int mid=(l+r)>>1;
	if(x<=mid) change(l,mid,k<<1,x,y,z);
	if(y>mid) change(mid+1,r,k<<1|1,x,y,z);
	if(XT[k<<1]<XT[k<<1|1])
		XT[k]=XT[k<<1|1],
		pos[k]=pos[k<<1|1];
	else XT[k]=XT[k<<1],
		pos[k]=pos[k<<1];
}
//pa query(int l,int r,int k,int x,int y,int z)
//{
//	if(x<=l&&r<=y)
//		return make_pair(XT[k],pos[k]);
//	if(tag[k])
//	{
//		tag[k<<1]+=tag[k],
//		XT[k<<1]+=tag[k];
//		tag[k<<1|1]+=tag[k],
//		XT[k<<1|1]+=tag[k];
//		tag[k]=0;
//	}
//	int mid=(l+r)>>1;pa ans;ans.first=0;
//	if(x<=mid) ans=max(ans,query(l,mid,k<<1,x,y,z));
//	if(y>mid) ans=max(ans,query(mid+1,r,k<<1|1,x,y,z));
//	return ans; 
//}
inline int lca(int x,int y)
{
	if(dep[x]<dep[y])
		swap(x,y);
	int cha=dep[x]-dep[y];
	for(int i=M-1;i>=0;i--)
		if((cha>>i)&1)
			x=up[x][i];
	if(x==y) return x;
	for(int i=M-1;i>=0;i--)
		if(up[x][i]!=up[y][i])
			x=up[x][i],
			y=up[y][i];
	return up[x][0];
}
inline int jump(int x,int k)
{
	for(int i=M-1;i>=0;i--)
		if((k>>i)&1)
			x=up[x][i];
	return x;
}
void add(int r,int u,int x)//以r为根，u子树+=x
{
	if(u==r)
	{
		change(1,n,1,1,n,x);
		return ;
	}else if(be[r]<be[u]||be[r]>en[u])
	{
		change(1,n,1,be[u],en[u],x);
		return ;
	}else
	{
		int v=jump(r,dep[r]-dep[u]-1);
		if(be[v]>1) change(1,n,1,1,be[v]-1,x);
		if(en[v]<n) change(1,n,1,en[v]+1,n,x);
	}
}
inline int jump(int r,int x,int k)
{
	int lc=lca(x,r),d1=dep[x]-dep[lc];
	if(k<=d1) return jump(x,k);
	else return jump(r,dep[r]-dep[lc]-(k-d1));
}
int st[N],stot;
inline int check(int r,int x)
{
	int can=0;stot=0;
	for(int i=1;i<=k;i++)
	{
		int maxx=XT[1],mpos=pos[1];
		if(maxx<=x)
		{
			can=1;
			break;
		}
		int mu=rev[mpos],dm=dep[r]+dep[mu]-2*dep[lca(r,mu)];
		int y=jump(r,mu,x-1);
		add(r,y,-n),st[++stot]=y;
	}
	if(XT[1]<=x)
		can=1;
	for(int i=1;i<=stot;i++)
		add(r,st[i],n);
	return can;
}
void DFS1(int f,int u)
{
	sz[u]=1,up[u][0]=f,
	dep[u]=dep[f]+1,
	be[u]=++dfncnt,
	rev[dfncnt]=u;
	change(1,n,1,be[u],be[u],dep[u]);
	for(int i=1;i<M;i++)
		up[u][i]=up[up[u][i-1]][i-1];
	for(int v:R[u])
	{
		if(v==f) continue;
		DFS1(u,v),
		sz[u]+=sz[v];
	}
	en[u]=dfncnt;
}
void DFS2(int f,int u)
{
	if(u!=1)
	{
		if(ans[f]-1>=1&&check(u,ans[f]-1))
			ans[u]=ans[f]-1;
		else if(check(u,ans[f]))
			ans[u]=ans[f];
		else if(check(u,ans[f]+1))
			ans[u]=ans[f]+1; 
	}
	for(int v:R[u])
	{
		if(v==f) continue;
		change(1,n,1,1,n,1);
		change(1,n,1,be[v],en[v],-2);
		DFS2(u,v);
		change(1,n,1,1,n,-1);
		change(1,n,1,be[v],en[v],2);
	}
}
int main()
{
	n=read(),k=read(),t=read();
	for(int i=1;i<n;i++)
	{
		int u=read(),v=read();
		R[u].push_back(v),
		R[v].push_back(u);
	}
	dep[1]=-1,build(1,n,1),DFS1(1,1);
	int l=1,r=n;
	while(l<=r)
	{
		int mid=(l+r)>>1;
		if(check(1,mid))
			ans[1]=mid,r=mid-1;
		else l=mid+1;
	}
	if(t==0)
	{
		printf("%d\n",ans[1]);
		return 0;
	}
	DFS2(1,1);
	for(int i=1;i<=n;i++)
		printf("%d ",ans[i]);
	putchar('\n');
	return 0;
}
```
