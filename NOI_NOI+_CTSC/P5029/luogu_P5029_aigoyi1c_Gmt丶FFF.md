网络流是显然的，建超级源点 $s$ 向 $1$ 连边，流量为 $n$，$k$ 向超级汇点连边，流量为 $n$，对于每一个询问，建立一个超级点，将所有符合的点向超级点连边，再用超级点向每个能变成的点连边，由于要满足流量限制，拆点建边，流量为 $l$ 即可。

前三组询问明显都等价于第四组询问，所以只需要处理第四组询问即可，那么区间给区间连边，可以看出是线段树优化建图，第一棵树子节点向父亲建边，第二棵树父亲向子节点建边，流量都为 $inf$，然后第一棵树向询问超级点建边，超级点再向第二棵树建边即可。

然后跑 dinic，看是否满流即可。

复杂度：$O(k^2m\log(k))$（网络流玄学复杂度，反正能过）。

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<queue>
using namespace std;
const int N=1e5+5;
struct node
{
	int to,data,next;
}a[40*N];
struct node2
{
	int ls,rs;
}f[8*N];
queue<int>q;
int cnt,h[8*N],cnp,n,m,k,rt[2],dis[8*N],s,t;
bool vis[8*N];
inline void addedge(int x,int y,int k)
{
//	if(x==18||y==18)
//	cout<<x<<" "<<y<<" "<<k<<endl;
	a[cnt]={y,k,h[x]};
	h[x]=cnt++;
	a[cnt]={x,0,h[y]};
	h[y]=cnt++;
}
inline int ls(int x)
{
	if(!f[x].ls)f[x].ls=++cnp;
	return f[x].ls;
}
inline int rs(int x)
{
	if(!f[x].rs)f[x].rs=++cnp;
	return f[x].rs;
}
void build(int x,int y,int l,int r)
{
	if(l==r)return addedge(y,x,1e9);
	int mid=(l+r)>>1;
	build(ls(x),ls(y),l,mid);
	build(rs(x),rs(y),mid+1,r);
	addedge(f[x].ls,x,1e9);
	addedge(f[x].rs,x,1e9);
	addedge(y,f[y].ls,1e9);
	addedge(y,f[y].rs,1e9);
	addedge(y,x,1e9);
}
void update1(int x,int l,int r,int nl,int nr,int k)
{
	if(l>=nl&&r<=nr)
	{
		addedge(x,k,1e9);
		return;
	}
	int mid=(l+r)>>1;
	if(mid>=nl)update1(ls(x),l,mid,nl,nr,k);
	if(mid<nr)update1(rs(x),mid+1,r,nl,nr,k);
}
void update2(int x,int l,int r,int nl,int nr,int k)
{
	if(l>=nl&&r<=nr)
	{
		addedge(k,x,1e9);
		return;
	}
	int mid=(l+r)>>1;
	if(mid>=nl)update2(ls(x),l,mid,nl,nr,k);
	if(mid<nr)update2(rs(x),mid+1,r,nl,nr,k);
}
int search(int x,int l,int r,int nl)
{
	if(l==r)return x;
	int mid=(l+r)>>1;
	if(mid>=nl)return search(ls(x),l,mid,nl);
	return search(rs(x),mid+1,r,nl);
}
bool bfs()
{
	memset(dis,0,sizeof(dis));
	q.push(s);
	dis[s]=1;
	while(!q.empty())
	{
		int x=q.front();
		q.pop();
		for(int i=h[x];i!=-1;i=a[i].next)
		{
			if(!a[i].data)continue;
			if(!dis[a[i].to])
			{
				dis[a[i].to]=dis[x]+1;
				q.push(a[i].to);
			}
		}
	}
	return dis[t];
}
int dfs(int x,int num)
{
	if(x==t)return num;
	if(vis[x])return 0;
	vis[x]=1;
	for(int i=h[x];i!=-1;i=a[i].next)
	{
		if(!a[i].data||dis[a[i].to]!=dis[x]+1)continue;
		int res=dfs(a[i].to,min(num,a[i].data));
		if(res)
		{
			a[i].data-=res;
			a[i^1].data+=res;
			return res;
		}
	}
	return 0;
}
int main()
{
	memset(h,-1,sizeof(h));
	scanf("%d%d%d",&n,&m,&k);
	cnp=2;
	build(rt[0]=1,rt[1]=2,1,k);
	for(int i=1;i<=m;i++)
	{
		int opt,sum;
		scanf("%d%d",&opt,&sum);
		int num=++cnp;
		int num2=++cnp;
		addedge(num,num2,sum);
		if(opt==1)
		{
			int x,y;
			scanf("%d%d",&x,&y);
			update1(rt[0],1,k,x,x,num);
			update2(rt[1],1,k,y,y,num2);
		}
		if(opt==2)
		{
			int l,r,x;
			scanf("%d%d%d",&l,&r,&x);
			update1(rt[0],1,k,l,r,num);
			update2(rt[1],1,k,x,x,num2);
		}
		if(opt==3)
		{
			int l,r,x;
			scanf("%d%d%d",&x,&l,&r);
			update1(rt[0],1,k,x,x,num);
			update2(rt[1],1,k,l,r,num2);
		}
		if(opt==4)
		{
			int l,r,x,y;
			scanf("%d%d%d%d",&x,&y,&l,&r);
			update1(rt[0],1,k,x,y,num);
			update2(rt[1],1,k,l,r,num2);
		}
	}
	s=++cnp,t=++cnp;
	addedge(s,search(rt[0],1,k,1),n);
	addedge(search(rt[0],1,k,k),t,n);
	int res=0;
//	cout<<s<<" "<<t<<endl;
	while(bfs())
	{
		memset(vis,0,sizeof(vis));
		int num=dfs(s,1e9);
		while(num)memset(vis,0,sizeof(vis)),res+=num,num=dfs(s,1e9);
	}
	printf("%d",res);
	return 0;
}
```
