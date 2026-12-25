本题的思考分为两个部分，第一个部分是如何求出连通边集最小大小，第二部分是如何在线维护这个大小。

# 求连通点边集最小大小

我们可以将问题转化成以一个异象石点所在点为起点，如何以最少的步数将所有点遍历最后回到起点。

![](https://cdn.luogu.com.cn/upload/image_hosting/ynn5goyg.png)

如图，最少步数的走法是从 $1$ 开始，然后绕着所有异象石的外围走一圈，也就是将异象石按 dfs 序的顺序走一遍，这样所用的步数其实就是我们要求的这个边集大小的两倍，我们只要统计这个步数最后 $\div 2$ 即可。

# 动态统计的方法

我们可以用 set 等数据结构来维护。

- 当异象石的点集为空时，显然加入点时不会影响答案。
- 当异象石的点集不为空时，加入一个点就是将答案加上它分别与左右两个异象石的距离并减去左右两个异象石互相的距离，删除异象石则反之。特别的，我们将点集看作一个**环**，所以如果插入或删除的点位于排序后的最左边或最右边，那么它的左边点或右边点为最右点或最左点。

两个点的距离我们可以用 LCA（最近公共祖先）维护。

# 具体实现

先建树，再预处理树上每个点的 dfs 序，然后在线处理询问即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=415411;
int n,q,a[N],head[N],id,ne[N],to[N],w[N],dep[N],fa[N][21],dfn[N],dis[N],tot,ans;//dfn是dfs序，dis是到根的距离
struct node{
	int x;
};
set<node>s;
inline bool operator<(node a,node b){return dfn[a.x]<dfn[b.x];}
inline void add(int x,int y,int z){to[++id]=y,w[id]=z,ne[id]=head[x],head[x]=id;}
inline void swaps(int &x,int &y){x^=y,y^=x,x^=y;}
inline int getdis(int x,int y,int t){return dis[x]+dis[y]-(dis[t]<<1);}
void dfs(int u)
{
	dep[u]=dep[fa[u][0]]+1,dfn[u]=++tot;
	for(int i=1;i<=20;i++)fa[u][i]=fa[fa[u][i-1]][i-1];
	for(int i=head[u],v=to[head[u]];i;i=ne[i],v=to[i])if(v!=fa[u][0])fa[v][0]=u,dis[v]=dis[u]+w[i],dfs(v);
}
inline int lca(int x,int y)
{
	if(dep[x]<dep[y])swaps(x,y);
	for(int i=20;~i;i--)if(dep[fa[x][i]]>=dep[y])x=fa[x][i];
	if(x==y)return x;
	for(int i=20;~i;i--)if(fa[x][i]!=fa[y][i])x=fa[x][i],y=fa[y][i];
	return fa[x][0];
}
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1,x,y,z;i<n;i++)
	{
		cin>>x>>y>>z;
		add(x,y,z),add(y,x,z);
	}
	dfs(1);
	cin>>q;
	while(q--)
	{
		static set<node>::iterator it,ed;
		static char op;
		static node x,l,r;
		static int t;
		cin>>op;
		if(op=='+')
		{
			cin>>x.x;
			if(s.size()==1llu)
			{
				t=lca(s.begin()->x,x.x);
				ans=getdis(x.x,s.begin()->x,t)<<1;
			}else if(s.size()>1)
			{
				if(x<*s.begin()||*s.rbegin()<x)
				{
					l=*s.begin(),r=*s.rbegin();
				}else
				{
					it=s.lower_bound(x);
					r=*it;
					it--;
					l=*it;
				}//找新异象石的目标左右点
				t=lca(l.x,x.x);
				ans+=getdis(x.x,l.x,t);
				t=lca(r.x,x.x);
				ans+=getdis(x.x,r.x,t);
				t=lca(l.x,r.x);
				ans-=getdis(l.x,r.x,t);
			}
			s.insert(x);
		}else if(op=='-')
		{
			cin>>x.x;
			it=s.find(x),ed=s.end();
			if(s.size()==1llu||s.size()==2llu)ans=0;
			else
			{
				ed--;
				if(it==s.begin())
				{
					ed=s.begin(),r=*s.rbegin();
					ed++;
					l=*ed;
				}else if(it==ed)
				{
					l=*s.begin(),ed--;
					r=*ed;
				}else
				{
					it++;
					r=*it;
					it--,it--;
					l=*it;
					it++;
				}
				t=lca(l.x,x.x);
				ans-=getdis(x.x,l.x,t);
				t=lca(r.x,x.x);
				ans-=getdis(x.x,r.x,t);
				t=lca(l.x,r.x);
				ans+=getdis(l.x,r.x,t);
			}
			s.erase(it);
		}else
		{
			cout<<ans/2<<"\n";//最后答案除以2
		}
	}
}
```
