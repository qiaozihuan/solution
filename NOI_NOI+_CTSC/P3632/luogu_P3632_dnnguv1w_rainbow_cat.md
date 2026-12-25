印象很深的一道题，难在码量和建模，跑最短路反而是次要的，题解中间会穿插代码片段。    
首先肯定要对所有点作离散化，然后记录蜂巢的每一条边方便以后查询，并在最短路图上连接两点。
```cpp
cin>>stx>>sty>>edx>>edy>>n;
if(!mp[{stx,sty}])mp[{stx,sty}]=++pidx;
if(!mp[{edx,edy}])mp[{edx,edy}]=++pidx;	
for(int i=1;i<=n;i++)
{
	cin>>ax[i]>>ay[i]>>bx[i]>>by[i];
	if(ax[i]>bx[i])swap(ax[i],bx[i]);
	if(ay[i]<by[i])swap(ay[i],by[i]);
	yl[++idy]={by[i],ay[i],ax[i]};
	yl[++idy]={by[i],ay[i],bx[i]};
	xl[++idx]={ax[i],bx[i],ay[i]};
	xl[++idx]={ax[i],bx[i],by[i]};
	if(!mp[{ax[i],ay[i]}])mp[{ax[i],ay[i]}]=++pidx;
	if(!mp[{ax[i],by[i]}])mp[{ax[i],by[i]}]=++pidx;
	if(!mp[{bx[i],ay[i]}])mp[{bx[i],ay[i]}]=++pidx;
	if(!mp[{bx[i],by[i]}])mp[{bx[i],by[i]}]=++pidx;
//			cout<<ax[i]<<' '<<ay[i]<<' '<<mp[{ax[i],ay[i]}]<<' '<<pidx<<' '<<'\n';
	merge(mp[{ax[i],ay[i]}],mp[{bx[i],ay[i]}],bx[i]-ax[i]);
	merge(mp[{bx[i],ay[i]}],mp[{bx[i],by[i]}],ay[i]-by[i]);
	merge(mp[{bx[i],by[i]}],mp[{ax[i],by[i]}],bx[i]-ax[i]);
	merge(mp[{ax[i],by[i]}],mp[{ax[i],ay[i]}],ay[i]-by[i]);
}
//		cout<<eidx<<'\n';
for(int i=1;i<=idx;i++)xlv[i].clear();
for(int i=1;i<=idy;i++)ylv[i].clear();
sort(xl+1,xl+idx+1,cmp),sort(yl+1,yl+idy+1,cmp);
```
接下来考虑蜂巢之间如何连边。   
对于每个蜂巢的四个顶点和起点、终点，向四个方向飞行相交在别的蜂巢上的交点连边。   
同时，这些交点要和对应蜂巢边的两端连接。
这句话可能有些难以理解，看图更加清晰。   
![](https://cdn.luogu.com.cn/upload/image_hosting/stxvei2p.png)    
假如 $n \le 10^5$ 那就需要用扫描线，$n \le 10^3$ 可以直接枚举。   
```cpp
void uget(int x,int y)//向上
{
	int pos=0;
	for(int j=1;j<=idx;j++)
	{
		if(xl[j].st<=x&&x<=xl[j].ed&&xl[j].pos>y)
		{
			pos=j;
			break;
		}
	}
	if(!mp[{x,xl[pos].pos}])mp[{x,xl[pos].pos}]=++pidx;
	xlv[pos].insert({x,mp[{x,xl[pos].pos}]});
	if(pos)
	{
		merge(mp[{x,xl[pos].pos}],mp[{x,y}],xl[pos].pos-y);
		merge(mp[{x,xl[pos].pos}],mp[{xl[pos].st,xl[pos].pos}],xl[pos].st-x);
		merge(mp[{x,xl[pos].pos}],mp[{xl[pos].ed,xl[pos].pos}],xl[pos].ed-x);
	}
}
void dget(int x,int y)//向下
{
	int pos=0;
	for(int j=1;j<=idx;j++)if(xl[j].st<=x&&x<=xl[j].ed&&xl[j].pos<y)pos=j;
	if(!mp[{x,xl[pos].pos}])mp[{x,xl[pos].pos}]=++pidx;
	xlv[pos].insert({x,mp[{x,xl[pos].pos}]});
	if(pos)
	{
		merge(mp[{x,xl[pos].pos}],mp[{x,y}],xl[pos].pos-y);
		merge(mp[{x,xl[pos].pos}],mp[{xl[pos].st,xl[pos].pos}],xl[pos].st-x);
		merge(mp[{x,xl[pos].pos}],mp[{xl[pos].ed,xl[pos].pos}],xl[pos].ed-x);
	}
}
void lget(int x,int y)//向左
{
	int pos=0;
	for(int i=1;i<=idy;i++)if(yl[i].st<=y&&y<=yl[i].ed&&yl[i].pos<x)pos=i;
	if(!mp[{yl[pos].pos,y}])mp[{yl[pos].pos,y}]=++pidx;
	ylv[pos].insert({y,mp[{yl[pos].pos,y}]});
	if(pos)
	{
		merge(mp[{yl[pos].pos,y}],mp[{x,y}],yl[pos].pos-x);
		merge(mp[{yl[pos].pos,y}],mp[{yl[pos].pos,yl[pos].st}],y-yl[pos].st);
		merge(mp[{yl[pos].pos,y}],mp[{yl[pos].pos,yl[pos].ed}],y-yl[pos].ed);
	}
}
void rget(int x,int y)//向右
{
	int pos=0;
	for(int i=1;i<=idy;i++)
	{
		if(yl[i].st<=y&&y<=yl[i].ed&&yl[i].pos>x)
		{	
			pos=i;
			break;
		}
	}
	if(!mp[{yl[pos].pos,y}])mp[{yl[pos].pos,y}]=++pidx;
	ylv[pos].insert({y,mp[{yl[pos].pos,y}]});
	if(pos)
	{
		merge(mp[{yl[pos].pos,y}],mp[{x,y}],yl[pos].pos-x);
		merge(mp[{yl[pos].pos,y}],mp[{yl[pos].pos,yl[pos].st}],y-yl[pos].st);
		merge(mp[{yl[pos].pos,y}],mp[{yl[pos].pos,yl[pos].ed}],y-yl[pos].ed);
	}
}
```
接下来如果直接跑最短路就只有 $30$ 分，我们遗漏了一个细节，加入一条边上有多个交点，他们之间要互相连接。    
这里开一个动态数组记录每条边上的点，按对应坐标排序后，将相邻的连边。   
```cpp
for(int i=1;i<=idx;i++)
{
	pair<int,int>las={0,-1};
	for(auto j:xlv[i])
	{
		if(las.second!=-1)merge(j.second,las.second,j.first-las.first);
		las=j;
	}
}
for(int i=1;i<=idy;i++)
{
	pair<int,int>las={0,-1};
	for(auto j:ylv[i])
	{
		if(las.second!=-1)merge(j.second,las.second,j.first-las.first);
		las=j;
	}
}
```
此时只剩最后一点问题了，对于起点和终点，如果他们之间没有障碍且横竖坐标中有一个相同，则可以直接连边。   
完整代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int t,n,stx,sty,edx,edy,idx,idy,eidx,pidx,ax[2010],ay[2010],bx[2010],by[2010],elast[100010],dis[100010];
bool vis[100010];
struct edge{int st,ed,pos;}xl[200010],yl[200010];
struct edg{int x,y,z,pre;}e[100010];
struct node{int u,dis;};
bool cmp(edge x,edge y){return x.pos<y.pos;}
set<pair<int,int>>xlv[200010],ylv[200010];
map<pair<int,int>,bool>flag;
void merge(int x,int y,int z)
{
	if(flag[{x,y}]||x==y)return;
	e[++eidx]={x,y,abs(z),elast[x]};
	flag[{x,y}]=1;
	elast[x]=eidx;
	e[++eidx]={y,x,abs(z),elast[y]};
	flag[{y,x}]=1;
	elast[y]=eidx;
}
map<pair<int,int>,int>mp;
bool operator < (node x,node y){return x.dis>y.dis;}
priority_queue<node>q;
void uget(int x,int y)
{
	int pos=0;
	for(int j=1;j<=idx;j++)
	{
		if(xl[j].st<=x&&x<=xl[j].ed&&xl[j].pos>y)
		{
			pos=j;
			break;
		}
	}
	if(!mp[{x,xl[pos].pos}])mp[{x,xl[pos].pos}]=++pidx;
	xlv[pos].insert({x,mp[{x,xl[pos].pos}]});
	if(pos)
	{
		merge(mp[{x,xl[pos].pos}],mp[{x,y}],xl[pos].pos-y);
		merge(mp[{x,xl[pos].pos}],mp[{xl[pos].st,xl[pos].pos}],xl[pos].st-x);
		merge(mp[{x,xl[pos].pos}],mp[{xl[pos].ed,xl[pos].pos}],xl[pos].ed-x);
	}
}
void dget(int x,int y)
{
	int pos=0;
	for(int j=1;j<=idx;j++)if(xl[j].st<=x&&x<=xl[j].ed&&xl[j].pos<y)pos=j;
	if(!mp[{x,xl[pos].pos}])mp[{x,xl[pos].pos}]=++pidx;
	xlv[pos].insert({x,mp[{x,xl[pos].pos}]});
	if(pos)
	{
		merge(mp[{x,xl[pos].pos}],mp[{x,y}],xl[pos].pos-y);
		merge(mp[{x,xl[pos].pos}],mp[{xl[pos].st,xl[pos].pos}],xl[pos].st-x);
		merge(mp[{x,xl[pos].pos}],mp[{xl[pos].ed,xl[pos].pos}],xl[pos].ed-x);
	}
}
void lget(int x,int y)
{
	int pos=0;
	for(int i=1;i<=idy;i++)if(yl[i].st<=y&&y<=yl[i].ed&&yl[i].pos<x)pos=i;
	if(!mp[{yl[pos].pos,y}])mp[{yl[pos].pos,y}]=++pidx;
	ylv[pos].insert({y,mp[{yl[pos].pos,y}]});
	if(pos)
	{
		merge(mp[{yl[pos].pos,y}],mp[{x,y}],yl[pos].pos-x);
		merge(mp[{yl[pos].pos,y}],mp[{yl[pos].pos,yl[pos].st}],y-yl[pos].st);
		merge(mp[{yl[pos].pos,y}],mp[{yl[pos].pos,yl[pos].ed}],y-yl[pos].ed);
	}
}
void rget(int x,int y)
{
	int pos=0;
	for(int i=1;i<=idy;i++)
	{
		if(yl[i].st<=y&&y<=yl[i].ed&&yl[i].pos>x)
		{	
			pos=i;
			break;
		}
	}
	if(!mp[{yl[pos].pos,y}])mp[{yl[pos].pos,y}]=++pidx;
	ylv[pos].insert({y,mp[{yl[pos].pos,y}]});
	if(pos)
	{
		merge(mp[{yl[pos].pos,y}],mp[{x,y}],yl[pos].pos-x);
		merge(mp[{yl[pos].pos,y}],mp[{yl[pos].pos,yl[pos].st}],y-yl[pos].st);
		merge(mp[{yl[pos].pos,y}],mp[{yl[pos].pos,yl[pos].ed}],y-yl[pos].ed);
	}
}
void dijkstra()
{
	q.push({mp[{stx,sty}],0});
	dis[mp[{stx,sty}]]=0;
	while(q.size())
	{
		int u=q.top().u;
		q.pop();
		if(vis[u])continue;
		vis[u]=0;
		for(int i=elast[u];i;i=e[i].pre)
		{
			if(dis[e[i].y]>dis[u]+e[i].z)
			{
				dis[e[i].y]=dis[u]+e[i].z;
				q.push({e[i].y,dis[e[i].y]});
			}
		}
	}
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>t;
	while(t--)
	{
		q=priority_queue<node>();
		mp.clear();
		flag.clear();
		memset(elast,0,sizeof elast);
		memset(vis,0,sizeof vis);
		memset(dis,0x7f,sizeof dis);
		memset(e,0,sizeof e);
		memset(xl,0,sizeof xl);
		memset(yl,0,sizeof yl);
		idx=idy=eidx=pidx=0;
		cin>>stx>>sty>>edx>>edy>>n;
		if(!mp[{stx,sty}])mp[{stx,sty}]=++pidx;
		if(!mp[{edx,edy}])mp[{edx,edy}]=++pidx;	
		for(int i=1;i<=n;i++)
		{
			cin>>ax[i]>>ay[i]>>bx[i]>>by[i];
			if(ax[i]>bx[i])swap(ax[i],bx[i]);
			if(ay[i]<by[i])swap(ay[i],by[i]);
			yl[++idy]={by[i],ay[i],ax[i]};
			yl[++idy]={by[i],ay[i],bx[i]};
			xl[++idx]={ax[i],bx[i],ay[i]};
			xl[++idx]={ax[i],bx[i],by[i]};
			if(!mp[{ax[i],ay[i]}])mp[{ax[i],ay[i]}]=++pidx;
			if(!mp[{ax[i],by[i]}])mp[{ax[i],by[i]}]=++pidx;
			if(!mp[{bx[i],ay[i]}])mp[{bx[i],ay[i]}]=++pidx;
			if(!mp[{bx[i],by[i]}])mp[{bx[i],by[i]}]=++pidx;
//			cout<<ax[i]<<' '<<ay[i]<<' '<<mp[{ax[i],ay[i]}]<<' '<<pidx<<' '<<'\n';
			merge(mp[{ax[i],ay[i]}],mp[{bx[i],ay[i]}],bx[i]-ax[i]);
			merge(mp[{bx[i],ay[i]}],mp[{bx[i],by[i]}],ay[i]-by[i]);
			merge(mp[{bx[i],by[i]}],mp[{ax[i],by[i]}],bx[i]-ax[i]);
			merge(mp[{ax[i],by[i]}],mp[{ax[i],ay[i]}],ay[i]-by[i]);
		}
//		cout<<eidx<<'\n';
		for(int i=1;i<=idx;i++)xlv[i].clear();
		for(int i=1;i<=idy;i++)ylv[i].clear();
		sort(xl+1,xl+idx+1,cmp),sort(yl+1,yl+idy+1,cmp);
		if(stx==edx)
		{
			bool flag=1;
			for(int i=1;i<=idy;i++)
			{
				if(xl[i].st<=stx&&stx<=xl[i].ed&&min(sty,edy)<=xl[i].pos&&xl[i].pos<=max(sty,edy))flag=0;
			}
			if(flag)merge(mp[{stx,sty}],mp[{edx,edy}],sty-edy);
		}
		if(sty==edy)
		{
			bool flag=1;
			for(int i=1;i<=idx;i++)
			{
				if(yl[i].st<=sty&&sty<=yl[i].ed&&min(stx,edx)<=yl[i].pos&&yl[i].pos<=max(stx,edx))flag=0;
			}
			if(flag)merge(mp[{stx,sty}],mp[{edx,edy}],stx-edx);
		}
		for(int i=1;i<=n;i++)
		{
			uget(ax[i],ay[i]),lget(ax[i],ay[i]);
			uget(bx[i],ay[i]),rget(bx[i],ay[i]);
			dget(ax[i],by[i]),lget(ax[i],by[i]);
			dget(bx[i],by[i]),rget(bx[i],by[i]);
		}
		uget(stx,sty),dget(stx,sty),lget(stx,sty),rget(stx,sty);
		uget(edx,edy),dget(edx,edy),lget(edx,edy),rget(edx,edy);
		for(int i=1;i<=idx;i++)
		{
			pair<int,int>las={0,-1};
			for(auto j:xlv[i])
			{
				if(las.second!=-1)merge(j.second,las.second,j.first-las.first);
				las=j;
			}
		}
		for(int i=1;i<=idy;i++)
		{
			pair<int,int>las={0,-1};
			for(auto j:ylv[i])
			{
				if(las.second!=-1)merge(j.second,las.second,j.first-las.first);
				las=j;
			}
		}
		dijkstra();
		if(dis[mp[{edx,edy}]]==0x7f7f7f7f7f7f7f7f)cout<<"No Path";
		else cout<<dis[mp[{edx,edy}]];
		cout<<'\n';
	}
	return 0;
}
```
