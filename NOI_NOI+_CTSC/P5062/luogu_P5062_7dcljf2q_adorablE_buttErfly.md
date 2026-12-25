好难。

当你出了平衡树裸题但想让选手强制使用红黑树：只需要直接把红黑树摆在题面里，然后询问红黑树上的一些东西就好了。

题意：给你一棵空红黑树，修改是插入一个数，查询是若插入 $1\sim x$ 的所有数，旋转次数总和，注意每次插入事实上没有插入。

想了很长时间怎么简单维护，发现不存在不用手搓红黑树的做法。

首先学会红黑树，这里红黑树是简化版的，因为只需要插入。我认为说明提示中写的很明白，所以就不说了。

插入直接手搓红黑树处理了就行。

查询的话，先考虑 $x=+\infty$ 的情况。

偷一下 OI-wiki 的图。

![](https://oi-wiki.org/ds/images/rbtree-insert-case2.svg)

这两种情况的贡献都算作 G 的贡献，也就是说我们的贡献只在黑点上，记贡献为 $c_i$。我们还要维护让一个节点变红的方案数，记为 $t_i$。

为了防止各种奇奇怪怪的情况，考虑将 NIL 节点显式建出来，这样就不用考虑什么只有左儿子，只有右儿子，没儿子这样的情况，更关键的是，我们的处理会考虑孙子节点，如果不建 NIL，这样就又会衍生出来各种神秘的问题，要分讨很多种情况，所以我们还是建出来比较好。

这样 pushup 的时候：

如果这个黑点是 NIL 的话，找到前后缀 $x,y$，那么有 $t_i=y-x,c_i=0$。

如果这个黑点的儿子全黑（NIL 算作黑点），那么 $t_i=c_i=0$，这是显然的。

如果左黑右红，显然 $t_i$ 还是 $0$，考虑红节点的两个儿子，红节点左儿子变成红色需要旋转两次，右儿子变成红色则只能旋转一次，所以 $c_i=2t_{r_{l_i}}+t_{r_{r_i}}$。

左红右黑同理，$t_i=0,c_i=t_{l_{l_i}}+2t_{l_{r_i}}$。

全红的话，如果这个节点的孙子中有一个变红了，这个节点就会变红，故 $t_i=t_{l_{l_i}}+t_{l_{r_i}}+t_{r_{l_i}}+t_{r_{r_i}}$，而显然 $c_i=0$，因为不会旋转。

然后维护一下子树内的和就做完了。

那 $x\neq+\infty$ 咋办？

其实也不难，找到 $x$ 对应红黑树上的节点，然后向上跳 pushup 重新更新 $t_i$ 和 $c_i$，不过只用更新 $\le x$ 的部分，一定记得在跑完答案之后再更新回去。

代码：

```
#include<bits/stdc++.h>
using namespace std;
int n,rt,idx;
struct node
{
	int l,r,fa,w,pr,col,t,c,sum;
}tr[400005];
int read()
{
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int getnul(){tr[++idx].col=-1;return idx;}
void pushnul(int u)
{
	int tmp=u,pr,sf;
	while(tr[tr[u].fa].r!=u)u=tr[u].fa;
	pr=u?tr[tr[u].fa].w:0;u=tmp;
	while(tr[tr[u].fa].l!=u)u=tr[u].fa;
	sf=u?tr[tr[u].fa].w:100000001;
	tr[u=tmp].pr=pr;tr[u].t=sf-pr;
}
void pushup(int u,int x=1,int y=1,int z=1)
{
	int l=tr[u].l,r=tr[u].r;
	int ll=tr[l].l,lr=tr[l].r;
	int rl=tr[r].l,rr=tr[r].r;
	if(tr[u].col)
	{
		tr[u].t=!tr[l].col*!tr[r].col*(tr[ll].t+tr[lr].t*x+tr[rl].t*y+tr[rr].t*z);
		tr[u].c=tr[l].col?!tr[r].col*(tr[rl].t*y*2+tr[rr].t*z):!!tr[r].col*(tr[ll].t+tr[lr].t*x*2);
	}
	tr[u].sum=tr[u].c+tr[l].sum+tr[r].sum;
}
void upload(int u){for(;u;u=tr[u].fa)pushup(u);}
void rotate(int u,int dir)
{
	int f=tr[u].fa,g=tr[f].fa;
	if(dir){tr[tr[u].r].fa=f;tr[f].l=tr[u].r;tr[u].r=f;}
	else   {tr[tr[u].l].fa=f;tr[f].r=tr[u].l;tr[u].l=f;}
	tr[f].fa=u;tr[u].fa=g;
	(g?(tr[g].l==f?tr[g].l:tr[g].r):rt)=u;
	pushup(f);pushup(u);pushup(g);
}
void balance(int u)
{
	for(;;)
	{
		int f=tr[u].fa,g=tr[f].fa;
		int h=(tr[g].l==f?tr[g].r:tr[g].l);
		if(u==rt||tr[f].col||!g)break;
		if(!tr[h].col)
		{
			tr[f].col=tr[h].col=1;tr[g].col=0;
			pushup(f);pushup(h);pushup(g);
			u=g;continue;
		}
		if(tr[g].l==f^tr[f].l==u){rotate(u,tr[g].r==f);swap(u,f);}
		rotate(f,tr[g].l==f);tr[g].col=0;tr[f].col=1;
		pushup(g);pushup(f);break;
	}
	tr[rt].col=1;
}
void insert(int w)
{
	for(int u=rt;;u=w>tr[u].w?tr[u].r:tr[u].l)if(!~tr[u].col)
	{
		tr[u].col=0;tr[u].w=w;
		tr[u].l=getnul();tr[u].r=getnul();
		tr[tr[u].l].fa=tr[tr[u].r].fa=u;
		pushnul(tr[u].l);pushnul(tr[u].r);
		balance(u);upload(u);return;
	}
}
int query(int w)
{
	int u=rt,ans=0,tmp,f,g,x,y;
	for(;~tr[u].col;u=w>tr[u].w?tr[u].r:tr[u].l);
	if(u==rt)return 0;tmp=u;
	tr[u].t=w-tr[u].pr;
	f=tr[u].fa;g=tr[f].fa;
	ans+=(tr[f].r==u)*tr[f].c;
	for(;;u=f,f=g,g=tr[g].fa)
	{
		int x=tr[f].r==u,y=tr[g].r==f;
		ans+=x*tr[tr[f].l].sum;if(!g)break;
		pushup(g,x|y,y,x&y);ans+=tr[g].c;
	}
	pushnul(tmp);
	upload(tr[tmp].fa);
	return ans;
}
int main()
{
	n=read();rt=getnul();pushnul(1);
	for(int i=1,op,x;i<=n;i++)
	{
		op=read();x=read();
		if(op==1)insert(x);
		else printf("%d\n",query(x));
	}
}
```
