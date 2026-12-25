### 简要题意

一个 $x_{\max} \times y_{\max}$ 的网格图，从 $0$ 开始标号，你需要支持打开一个窗口，关闭一个打开的窗口，重新设置一个打开的窗口的长宽，横向或纵向移动一个打开的窗口（可能带动其他窗口移动），输出错误信息，最后给出所有打开的窗口的信息。

### 思路

注意较小的命令数目，于是我们可以暴力处理前三种命令，现在考虑如何实现第四种命令。

对于第四种命令，我们可以对其进行建图。具体地，对于一个窗口（以下说的窗口指的是打开的窗口），与将其按照命令平移后会碰到的窗口连一条有向边，边权为平移到刚好相邻需要平移的距离。接着我们跑一遍最短路，计算合法的平移距离并实现即可。

### 代码

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=300;
int max_x,max_y,tot;
struct node
{
	int x,y,w,h;
}p[N];
namespace graph
{
	struct edge
	{
		int v,w,nxt;
	}e[N*N];
	int head[N],tot;
	int dis[N];
	bitset<N>vis;
	void add(int u,int v,int w)
	{
		e[++tot]={v,w,head[u]};
		head[u]=tot;
	}
	void init(bool op,bool pp,int n)
	{
		tot=0;
		for(int i=1;i<=n;i++)
			head[i]=-1;
		for(int i=1;i<=n;i++)
			dis[i]=1e9+1;
		for(int i=1;i<=n;i++)
			vis[i]=0;
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)
				if(i!=j&&(pp?(p[i].x<p[j].x)==op&&p[i].y+p[i].h>p[j].y&&p[i].y<p[j].y+p[j].h:(p[i].y<p[j].y)==op&&p[i].x+p[i].w>p[j].x&&p[i].x<p[j].x+p[j].w))
					add(i,j,pp?op?p[j].x-(p[i].x+p[i].w):p[i].x-(p[j].x+p[j].w):op?p[j].y-(p[i].y+p[i].h):p[i].y-(p[j].y+p[j].h));
	}
	void dij(int s,int lim)
	{
		priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>>pq;
		dis[s]=0;
		pq.push({0,s});
		while(!pq.empty())
		{
			auto [d,u]=pq.top();
			pq.pop();
			if(vis[u]) continue;
			vis[u]=1;
			for(int i=head[u];~i;i=e[i].nxt)
			{
				int v=e[i].v,w=e[i].w;
				if(dis[v]>dis[u]+w&&dis[u]+w<=lim)
				{
					dis[v]=dis[u]+w;
					pq.push({dis[v],v});
				}
			}
		}
	}
}
using graph::dis;
using graph::vis;
using graph::init;
using graph::dij;
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>max_x>>max_y;
	for(int t=1;;t++)
	{
		string op;
		if(!(cin>>op)) break;
		if(op=="OPEN")
		{
			int x,y,w,h;
			cin>>x>>y>>w>>h;
			bool ok=true;
			for(int i=1;i<=tot&&ok;i++)
				if(x+w>p[i].x&&x<p[i].x+p[i].w&&y+h>p[i].y&&y<p[i].y+p[i].h) ok=false;
			if(!ok||x+w>max_x||y+h>max_y) cout<<"Command "<<t<<": OPEN - window does not fit\n";
			else p[++tot]={x,y,w,h};
		}
		else if(op=="CLOSE")
		{
			int x,y;
			cin>>x>>y;
			int pos=-1;
			for(int i=1;i<=tot&&pos==-1;i++)
				if(x>=p[i].x&&x<p[i].x+p[i].w&&y>=p[i].y&&y<p[i].y+p[i].h) pos=i;
			if(!(~pos)) cout<<"Command "<<t<<": CLOSE - no window at given position\n";
			else
			{
				for(int i=pos;i<tot;i++)
					p[i]=p[i+1];
				tot--;
			}
		}
		else if(op=="RESIZE")
		{
			int x,y,w,h;
			cin>>x>>y>>w>>h;
			int pos=-1;
			for(int i=1;i<=tot&&pos==-1;i++)
				if(x>=p[i].x&&x<p[i].x+p[i].w&&y>=p[i].y&&y<p[i].y+p[i].h) pos=i;
			if(!(~pos)) cout<<"Command "<<t<<": RESIZE - no window at given position\n";
			else
			{
				bool ok=true;
				for(int i=1;i<=tot&&ok;i++)
					if(pos!=i&&p[pos].x+w>p[i].x&&p[pos].x<p[i].x+p[i].w&&p[pos].y+h>p[i].y&&p[pos].y<p[i].y+p[i].h) ok=false;
				if(!ok||p[pos].x+w>max_x||p[pos].y+h>max_y) cout<<"Command "<<t<<": RESIZE - window does not fit\n";
				else p[pos]={p[pos].x,p[pos].y,w,h};
			}
		}
		else
		{
			int x,y,dx,dy;
			cin>>x>>y>>dx>>dy;
			int pos=-1;
			for(int i=1;i<=tot&&pos==-1;i++)
				if(x>=p[i].x&&x<p[i].x+p[i].w&&y>=p[i].y&&y<p[i].y+p[i].h) pos=i;
			if(!(~pos)) cout<<"Command "<<t<<": MOVE - no window at given position\n";
			else
			{
				if(!dx&&!dy) continue;
				bool op=dx>0||dy>0;//往大
				bool pp=dx==0?0:1;//水平
				int left=pp?abs(dx):abs(dy);
				init(op,pp,tot);
				dij(pos,left);
				int w=0;
				pos=-1;
				for(int i=1;i<=tot;i++)
					if(vis[i])
					{
						if(op&&pp&&left-dis[i]+p[i].x+p[i].w>max_x) left-dis[i]+p[i].x+p[i].w-max_x>w?w=left-dis[i]+p[i].x+p[i].w-max_x,pos=i:0;
						if(op&&!pp&&left-dis[i]+p[i].y+p[i].h>max_y) left-dis[i]+p[i].y+p[i].h-max_y>w?w=left-dis[i]+p[i].y+p[i].h-max_y,pos=i:0;
						if(!op&&pp&&p[i].x-(left-dis[i])<0) left-dis[i]-p[i].x>w?w=left-dis[i]-p[i].x,pos=i:0;
						if(!op&&!pp&&p[i].y-(left-dis[i])<0) left-dis[i]-p[i].y>w?w=left-dis[i]-p[i].y,pos=i:0;
					}
				if(w) cout<<"Command "<<t<<": MOVE - moved "<<left-w<<" instead of "<<left<<"\n",left-=w;
				for(int i=1;i<=tot;i++)
					if(vis[i]) left-dis[i]<0?0:pp?p[i].x+=(op?1:-1)*(left-dis[i]):p[i].y+=(op?1:-1)*(left-dis[i]);
			}
		}
	}
	cout<<tot<<" window(s):\n";
	for(int i=1;i<=tot;i++)
		cout<<p[i].x<<" "<<p[i].y<<" "<<p[i].w<<" "<<p[i].h<<"\n";
	return 0;
}
```
:::

命令数和窗口数同价，记为 $n$，前三种命令单次执行是 $O(n)$ 的，第四种命令单次执行是 $O(n^2)$ 的，总的时间复杂度为 $O(n^3)$，可以接受。
