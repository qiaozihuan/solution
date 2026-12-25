特别裸的 LCT。

题目中 $C \leq 10$，那么就对每一个颜色开一个 LCT，每次修改对应颜色即可，再记一下每个点在每个颜色的度数和两个点连接的边的颜色即可。

对于输出 `Error 1.` 的情况，即在颜色 $w$ 的情况下至少一个点的度数等于 $2$。

对于输出 `Error 2.` 的情况，即在颜色 $w$ 的情况下两个点是联通的。

如果没有问题，就断掉原先 $u,v$ 所在颜色的边，再建一条边即可。记得更新度数。

最后一切套板子即可，详细见代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e4+10;
#define lc(p) tr[id][p].ch[0]
#define rc(p) tr[id][p].ch[1]
#define fa(p) tr[id][p].f
struct node{int ch[2],f,s,tag;}tr[11][N];int v[N],rd[11][N];
map<pair<int,int>,int>mp;
bool notrt(int id,int p){return (lc(fa(p))==p)||(rc(fa(p))==p);}
void pushup(int id,int p){tr[id][p].s=max({tr[id][lc(p)].s,v[p],tr[id][rc(p)].s});}
void pushdown(int id,int p)
{
	if(tr[id][p].tag)
	{
		swap(lc(p),rc(p));
		tr[id][lc(p)].tag^=1;tr[id][rc(p)].tag^=1;
		tr[id][p].tag=0;
	}
}
void pushall(int id,int x)
{
	if(notrt(id,x))pushall(id,fa(x));
	pushdown(id,x);
}
void rotate(int id,int x)
{
	int y=fa(x),z=fa(y),k=rc(y)==x;
	if(notrt(id,y))tr[id][z].ch[rc(z)==y]=x;fa(x)=z;
	tr[id][y].ch[k]=tr[id][x].ch[k^1];fa(tr[id][x].ch[k^1])=y;
	tr[id][x].ch[k^1]=y;fa(y)=x;
	pushup(id,y);pushup(id,x);
}
void splay(int id,int x)
{
	pushall(id,x);
	while(notrt(id,x))
	{
		int y=fa(x),z=fa(y);
		if(notrt(id,y))((rc(y)==x)^(rc(z)==y))?rotate(id,x):rotate(id,y);
		rotate(id,x);
	}
}
void access(int id,int x)
{
	for(int y=0;x;)
	{
		splay(id,x);
		rc(x)=y;
		pushup(id,x);
		y=x;x=fa(x);
	}
}
void makert(int id,int x)
{
	access(id,x);
	splay(id,x);
	tr[id][x].tag^=1;
}
void split(int id,int x,int y)
{
	makert(id,x);
	access(id,y);
	splay(id,y);
}
int findrt(int id,int x)
{
	access(id,x);
	splay(id,x);
	while(lc(x))pushdown(id,x),x=lc(x);
	splay(id,x);
	return x;
}
void link(int id,int x,int y)
{
	makert(id,x);
	if(findrt(id,y)!=x)
		fa(x)=y;
}
void cut(int id,int x,int y)
{
	makert(id,x);
	if(findrt(id,y)==x&&fa(y)==x&&!lc(y))
		fa(y)=0,pushup(id,x);
}
int main()
{
	int n,m,c,k;cin>>n>>m>>c>>k;
	for(int i=1;i<=n;i++)
	{
		cin>>v[i];
		for(int j=1;j<=c;j++)tr[j][i].s=v[i];
	}
	for(int i=1;i<=m;i++)
	{
		int x,y,w;cin>>x>>y>>w;w++;
		mp[{x,y}]=mp[{y,x}]=w;
		link(w,x,y);
		rd[w][x]++,rd[w][y]++;
	}
	while(k--)
	{
		int op,x,y,k;cin>>op;
		if(op==0)
		{
			cin>>x>>y;
			for(int i=1;i<=c;i++)makert(i,x);
			v[x]=y;
			for(int i=1;i<=c;i++)pushup(i,x);
		}
		if(op==1)
		{
			cin>>x>>y>>k;k++;
			if(!mp[{x,y}])
			{
				cout<<"No such edge."<<'\n';
				continue;
			}
			if(rd[k][x]>=2||rd[k][y]>=2)
			{
				if(mp[{x,y}]==k)cout<<"Success."<<'\n';
				else cout<<"Error 1."<<'\n';
				continue;
			}
			makert(k,x);
			if(findrt(k,y)==x)
			{
				if(mp[{x,y}]==k)cout<<"Success."<<'\n';
				else cout<<"Error 2."<<'\n';
				continue;
			}
			cut(mp[{x,y}],x,y);rd[mp[{x,y}]][x]--,rd[mp[{x,y}]][y]--;
			link(k,x,y);mp[{x,y}]=mp[{y,x}]=k;rd[k][x]++;rd[k][y]++;			
			cout<<"Success."<<'\n';
		}
		if(op==2)
		{
			cin>>k>>x>>y;k++;
			makert(k,x);
			if(findrt(k,y)!=x)
			{
				cout<<-1<<'\n';
				continue;
			}
			split(k,x,y);
			cout<<tr[k][y].s<<'\n';
		}
	}
	return 0;
}
