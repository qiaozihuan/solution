## 题目大意：

初始时给出包含 $n$ 个互不联通的点所组成的森林，然后给出一些操作：

操作一：在两个点连一条边；

操作二：询问当前点所在的树的重心，若这棵树存在两个重心，则编号较小的一个为此树的重心；

操作三：询问整片森林每棵树的重心的异或和。

## 题目分析：

根据本题的标签可以看到，此题将需要采用 LCT 来动态维护树的重心。所以建议先把 LCT 的基本操作弄明白，再来做此题。

把 LCT 的一些基本操作弄明白后，再回来看到这题，可以发现，操作一便是 LCT 的最基本的操作：连边；所以此题求解的关键即在如何用 LCT 来维护树的重心。

我们需要用到一些有关树的重心的一些性质：首先树的重心的定义为：在一棵树中，若当前节点的所有儿子中，最大的儿子节点数是当前这棵树中其他节点的最大儿子节点数中最小的，那么这个节点就为这颗树的重心。根据这个定义，我们可以推出一棵树的重心可能为一个，但最多仅有两个。根据题目的要求，如果存在两个重心的情况，就要找出编号更小的那个节点；解决这道题目还有一个关于树的重心的性质：连接两颗树后，新树的重心一定在原来两棵树的重心的链上。

根据上面的性质，我们就可以利用 LCT 的基本操作来解决这道题了。操作一：我们先把两个点连接上，然后维护新树的重心，把原来两个点所在的树的重心找出来，然后把这两个点接在一个 splay 上，然后我们就通过类似二分的方法在这条链上查找新的重心，设当前访问的节点为 $x$ ，如果左子树的节点和右子树的节点均小于等于整颗树的节点的一半，那么我们就可以知道当前节点为重心，否则如果左子树节点小于右子树，则往右递归查找，否则往左查找。因为树的重心和子树大小有关系，所以我们需要用到在 LCT 上维护当前节点的整个子树大小的操作，由于 LCT 可以直接进行子树大小相加减操作，所以我们只需要在 access 的时候，记录一下当前节点虚边子树的大小总和，最后加在当前节点中即为当前节点所有节点的大小。操作二：直接查找当前节点所在的树的重心即可；操作三：每次进行操作一，我们可以发现原来的两个重心被剔除，加入了新的重心，再利用异或和中两个相同的数异或为 $0$，所以在总答案上一起异或上那三个重心即为新的答案。

## Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,f[110000],ans;
struct ll
{
	int ls,rs,fa,sz,tg,sz2;
}tr[110000];
char ch[10];
int find(int x)
{
	if(f[x]==x)return x;
	else return f[x]=find(f[x]);
}
void ud(int x)
{
	if(!x)return;
	tr[x].sz=tr[tr[x].ls].sz+tr[tr[x].rs].sz+tr[x].sz2+1;
}
void pd(int x)
{
	if(!x)return;
	if(tr[x].tg)
	{
		swap(tr[x].ls,tr[x].rs);
		tr[tr[x].ls].tg^=1;
		tr[tr[x].rs].tg^=1;
		tr[x].tg=0;
	}
}
bool irt(int x)
{
	if(tr[tr[x].fa].ls==x||tr[tr[x].fa].rs==x)return 0;
	else return 1;
}
void work(int x)
{
	if(!irt(x))work(tr[x].fa);
	pd(x);
}
void zuo(int x)
{
	int y=tr[x].fa;
	int z=tr[y].fa;
	if(!irt(y))
	{
		if(tr[z].ls==y)tr[z].ls=x;
		else tr[z].rs=x;
	}
	tr[x].fa=z;
	tr[y].rs=tr[x].ls;
	if(tr[x].ls)tr[tr[x].ls].fa=y;
	tr[x].ls=y;
	tr[y].fa=x;
	ud(y);
	ud(x);
}
void you(int x)
{
	int y=tr[x].fa;
	int z=tr[y].fa;
	if(!irt(y))
	{
		if(tr[z].ls==y)tr[z].ls=x;
		else tr[z].rs=x;
	}
	tr[x].fa=z;
	tr[y].ls=tr[x].rs;
	if(tr[x].rs)tr[tr[x].rs].fa=y;
	tr[x].rs=y;
	tr[y].fa=x;
	ud(y);
	ud(x);
}
void sy(int x)
{
	work(x);
	while(!irt(x))
	{
		int y=tr[x].fa;
		if(irt(y))
		{
			if(tr[y].ls==x)you(x);
			else zuo(x);
		}
		else
		{
			int z=tr[y].fa;
			if(tr[z].ls==y&&tr[y].ls==x)you(y),you(x);
			else if(tr[z].ls==y&&tr[y].rs==x)zuo(x),you(x);
			else if(tr[z].rs==y&&tr[y].rs==x)zuo(y),zuo(x);
			else you(x),zuo(x);
		}
	}
}
void acs(int x)
{
	int y=0;
	while(x)
	{
		sy(x);
		tr[x].sz2=tr[x].sz2-tr[y].sz+tr[tr[x].rs].sz;
		tr[x].rs=y;
		ud(x);
		y=x;
		x=tr[x].fa;
	}
}
int frt(int x)
{
	acs(x);
	sy(x);
	pd(x);
	while(tr[x].ls)x=tr[x].ls,pd(x);
	return x;
}
void mrt(int x)
{
	acs(x);
	sy(x);
	tr[x].tg^=1;
}
void lk(int x,int y)
{
	if(frt(x)==frt(y))return;
	mrt(x);
	tr[x].fa=y;
	tr[y].sz2+=tr[x].sz;
}
int gg(int x)
{
	int fl=tr[x].sz%2;
	int k=tr[x].sz>>1,l,r,lm=0,rm=0,sl,sr,np=1e9;
	while(x)
	{
		pd(x);
		l=tr[x].ls;
		r=tr[x].rs;
		sl=tr[l].sz+lm;
		sr=tr[r].sz+rm;
		if(sl<=k&&sr<=k)
		{
			if(fl)
			{
				np=x;
				break;
			}
			else if(np>x)np=x;
		}
		if(sl<sr)lm+=tr[l].sz+tr[x].sz2+1,x=r;
		else rm+=tr[r].sz+tr[x].sz2+1,x=l;
	}
	sy(np);
	return np;
}
int main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)ans^=i,f[i]=i,tr[i].sz=1;
	while(m--)
	{
		int x,y;
		scanf("%s",ch);
		if(ch[0]=='A')
		{
			scanf("%d%d",&x,&y);
			lk(x,y);
			x=find(x);
			y=find(y);
			mrt(x);
			acs(y);
			sy(y);
			int nw=gg(y);
			ans=ans^x^y^nw;
			f[x]=f[y]=f[nw]=nw;
		}
		if(ch[0]=='Q')
		{
			scanf("%d",&x);
			printf("%d\n",find(x));
		}
		if(ch[0]=='X')printf("%d\n",ans);
	}
	return 0;
}
```
