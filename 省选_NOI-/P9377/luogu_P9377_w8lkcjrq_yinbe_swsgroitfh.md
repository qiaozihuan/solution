## 思路

最暴力思路：暴力连边，显然爆炸。

---



次暴力思路：考虑减少连边，建立一些辅助点优化建图，设 $(x,i,j)$ 表示修改了前 $i-1$ 位中的 $j$ 位目前的值是 $x$，考虑修改第 $i$ 位，于是显然有：

$$
\begin{align*}
x&\xrightarrow{0} (x,0,0)\\
\forall i<k,(x,i,j)&\xrightarrow{0} (x,i+1,j)\\
\forall i<k,(x,i,j)&\xrightarrow{0} (x\oplus 2^i,i+1,j+1)\\
(x,k,j)&\xrightarrow{a^j} x
\end{align*}
$$

此时边数为 $m+2^kk^2\approx 4\times 10^7$，依旧无法接受。

---

正解思路：在次暴力思路基础上进行优化，注意到大部分边的边权为 $0$，经常出现把一个点加入堆后下一个拿出来的又是它的情况，所以我们不必将所有点加入堆中维护，而是在取出堆顶 $x$ 后直接广搜拓展到 $(y,k,j)$ 后将 $y$ 加入堆中维护，这样就可以通过了。

## 代码

```cpp
#include<iostream>
#include<queue>
#include<vector>
#include<cstring>
using namespace std;
const int N=(1<<17)+5,M=4e5+5;
int n,k,m,s,t[20];
int tot,head[N],nxt[M<<1],ver[M<<1];
long long edge[M<<1],d[N];
bool vis[N],vis_extra[N][20][20];
void add(int x,int y,long long z)
{
	tot++;
	ver[tot]=y;
	edge[tot]=z;
	nxt[tot]=head[x];
	head[x]=tot;
}
struct node
{
	int x;
	long long w;
	const bool operator>(const node &o)const
	{
		return w>o.w;
	}
};
struct extra
{
	int	u,i,j;
};
priority_queue<node,vector<node>,greater<node> >pq;
int main()
{
	scanf("%d%d%d",&k,&m,&s);
	n=(1<<k);
	for(int i=1;i<=k;i++)
		scanf("%d",&t[i]);
	for(int i=1;i<=m;i++)
	{
		int x,y;
		long long z;
		scanf("%d%d%lld",&x,&y,&z);
		add(x,y,z);
		add(y,x,z);
	}
	memset(d,0x3f,sizeof(d));
	pq.push({s,0});
	d[s]=0;
	while(!pq.empty())
	{
		node a=pq.top();
		pq.pop();
		if(vis[a.x])
			continue;
		vis[a.x]=true;
		for(int i=head[a.x];i;i=nxt[i])
		{
			int y=ver[i],z=edge[i];
			if(d[y]>d[a.x]+z)
			{
				d[y]=d[a.x]+z;
				pq.push({y,d[y]});
			}
		}
		vis_extra[a.x][0][0]=true;
		queue<extra>q;
		q.push({a.x,0,0});
		while(!q.empty())
		{
			extra ex=q.front();
			q.pop();
			if(ex.i==k)
			{
				if(d[ex.u]>d[a.x]+t[ex.j])
				{
					d[ex.u]=d[a.x]+t[ex.j];
					pq.push({ex.u,d[ex.u]});
				}
			}
			else
			{
				if(!vis_extra[ex.u][ex.i+1][ex.j])
				{
					vis_extra[ex.u][ex.i+1][ex.j]=true;
					q.push({ex.u,ex.i+1,ex.j});
				}
				if(!vis_extra[ex.u^(1<<ex.i)][ex.i+1][ex.j+1])
				{
					vis_extra[ex.u^(1<<ex.i)][ex.i+1][ex.j+1]=true;
					q.push({ex.u^(1<<ex.i),ex.i+1,ex.j+1});
				}
			}
		}
	}
	for(int i=0;i<n;i++)
		printf("%lld ",d[i]);
	return 0;
}
```
