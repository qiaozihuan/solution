## 前言
好久没写数据结构了，发现此标签竟然更新题目了，于是就写个**珂朵莉**找找手感（

本题解思路较为朴素，适合跟我一样的新手查看。

## 思路
首先观察题意，操作时同时受到【磁盘空间】和【占用情况】的限制，那么我们必然也需要至少两棵树来分别维护。

不过考虑到【恢复】操作还需要记录上次的占用情况，这里就不能**清零**了，似乎没办法跟【占用情况】一起维护，那怎么办？

简单，再来一棵树！

~~（其实我当时没想到似乎可以用负数标识，不过无所谓了）~~

新开的一棵树的操作跟【占用情况】的树一样，只不过是不参与**清零**操作，这样就可以准确记录每个位置（曾经）的占用情况了，代码实现几乎是复制粘贴也不难。

再看一下操作，全是区间推平，给我一个不用珂朵莉的理由 ~~（bushi~~

**这里默认大家都会写珂朵莉树，就不详细说明了，如果不会写可以左转搜一下**。

[珂朵莉](https://www.bilibili.com/video/BV17AR8YREeq/?spm_id_from=333.337.search-card.all.click)

~~（好了开玩笑的，想学去搜相关文章就行）~~

## 实现

既然都选用了珂朵莉树了，那很多操作都是显而易见的，基本就是模拟。

那操作一【写入】举例子，我们可以先从【占用情况】的树中从左至右依次遍历，直到遇到不属于自己能使用的空间或者遍历到底，然后把本次操作所能达到的 $r$ 记录下来，对三棵树都进行一次区间推平即可。

部分代码如下：
```cpp
//tree维护的是【磁盘空间】
//tree2维护的是【占用情况】
//tree3维护的是【历史占用】

void writein(int id,int l,int r,int x)
{
	IT itz=cut2(r+1),it=cut2(l);
	if (it->v != 0 and it->v != id)
	{
		write(-1);
		putchar('\n');
		return;
	}
	IT itr=it;
	while ((itr->v == 0 or itr->v == id) and itr!=itz)
	{
		itr++;
	}
	int fr=itr->l-1;
	tree2.erase(it,itr);
	tree2.insert(node(l,fr,id));
	IT itfr=cut(fr+1),itfl=cut(l);
	tree.erase(itfl,itfr);
	tree.insert(node(l,fr,x));
	IT itfr2=cut3(fr+1),itfl2=cut3(l);
	tree3.erase(itfl2,itfr2);
	tree3.insert(node(l,fr,id));
	write(fr);
	putchar('\n');
	return;
}
```

然后再看操作二【删除】，还是一样先在【占用情况】的树上扫一遍，判定一下能不能进行操作。

不过大家可能已经发现了，这里一直在暴力扫，而且根据题目的说明【删除】这里的推平操作是很有可能出不来的，那复杂度不是完蛋了吗？

哎，那这里就可以考虑加入**合并**优化。

- 如果本次判定结果是可以删除的，那很好，直接推平【占用情况】的树就行。
- 如果本次扫的过程中遇到了其他的 $id$ 占用，那么中止遍历，并且把从 $l$ 开始的那一块一直合并到当前块就行，能扫过来说明中间的占用都是当前的 $id$。

这样时间复杂度就有保证了，代码如下：
```cpp
void deleteall(int id,int l,int r)
{
	IT itz=cut2(r+1),it=cut2(l);
	IT itr=it;
	if (itr->v != id)
	{
      		  putchar('F'),putchar('A'),putchar('I'),putchar('L'),putchar('\n');
		return;
	}
	while (itr->v == id and itr!=itz)
	{
		itr++;
	}
	if (itr == itz)
	{
		putchar('O'),putchar('K'),putchar('\n');
		tree2.erase(it,itr);
		tree2.insert(node(l,r,0));
		return;
	}
	int fr=itr->l-1;
	tree2.erase(it,itr);
	tree2.insert(node(l,fr,id));
	putchar('F'),putchar('A'),putchar('I'),putchar('L'),putchar('\n');
	return;
}
```
对于操作三【恢复】也是一样的优化方式，需要注意的就是这里得同时经过【占用情况】和【历史占用】的判定，基本代码都是一样的就不放了。

最后一个单点查询想必也不必多说了，分讨一下就行。

最后附上完整代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define IT set<node>::iterator
inline void read(int &a)
{
	int s=0,w=1;
	char ch=getchar();
	while (ch < '0' or ch > '9')
	{
		if (ch == '-')
		{
			w=-1;
		}
		ch=getchar();
	}
	while (ch >= '0' and ch <= '9')
	{
		s=s*10+ch-'0';
		ch=getchar();
	}
	a=s*w;
}
void write(int x)
{
	if (x < 0)
	{
		putchar('-');
		x=-x;
	}
	if (x > 9)
	{
		write(x/10);
	}
	putchar(x%10+'0');
	return;
}
struct node//I LOVE CHTHOLLY FOREVER
{
	int l,r;
	mutable int v;
	node(int L,int R=-1,int V=0):l(L),r(R),v(V){}
	bool friend operator<(node a,node b)
	{
		return a.l < b.l;
	}
};
set<node> tree;//维护磁盘空间
set<node> tree2;//维护占用序列 
set<node> tree3;//回溯判定 
IT cut(int pos)
{
	IT it=tree.lower_bound(node(pos));
	if (it->l == pos)
	{
		return it;
	}
	it--;
	int fl=it->l,fr=it->r,fv=it->v;
	tree.erase(it);
	tree.insert(node(fl,pos-1,fv));
	return tree.insert(node(pos,fr,fv)).first;
}
IT cut2(int pos)
{
	IT it=tree2.lower_bound(node(pos));
	if (it->l == pos)
	{
		return it;
	}
	it--;
	int fl=it->l,fr=it->r,fv=it->v;
	tree2.erase(it);
	tree2.insert(node(fl,pos-1,fv));
	return tree2.insert(node(pos,fr,fv)).first;
}
IT cut3(int pos)
{
	IT it=tree3.lower_bound(node(pos));
	if (it->l == pos)
	{
		return it;
	}
	it--;
	int fl=it->l,fr=it->r,fv=it->v;
	tree3.erase(it);
	tree3.insert(node(fl,pos-1,fv));
	return tree3.insert(node(pos,fr,fv)).first;
}
void writein(int id,int l,int r,int x)
{
	IT itz=cut2(r+1),it=cut2(l);
	if (it->v != 0 and it->v != id)
	{
		write(-1);
		putchar('\n');
		return;
	}
	IT itr=it;
	while ((itr->v == 0 or itr->v == id) and itr!=itz)
	{
		itr++;
	}
	itr--;
	int fr=itr->r;
	itr++;
	tree2.erase(it,itr);
	tree2.insert(node(l,fr,id));
	IT itfr=cut(fr+1),itfl=cut(l);
	tree.erase(itfl,itfr);
	tree.insert(node(l,fr,x));
	IT itfr2=cut3(fr+1),itfl2=cut3(l);
	tree3.erase(itfl2,itfr2);
	tree3.insert(node(l,fr,id));
	write(fr);
	putchar('\n');
	return;
}
void deleteall(int id,int l,int r)
{
	IT itz=cut2(r+1),it=cut2(l);
	IT itr=it;
	if (itr->v != id)
	{
		putchar('F'),putchar('A'),putchar('I'),putchar('L'),putchar('\n');
		return;
	}
	while (itr->v == id and itr!=itz)
	{
		itr++;
	}
	if (itr == itz)
	{
		putchar('O'),putchar('K'),putchar('\n');
		tree2.erase(it,itr);
		tree2.insert(node(l,r,0));
		return;
	}
	//itr--;
	int fr=itr->l-1;
	//itr++;
	tree2.erase(it,itr);
	tree2.insert(node(l,fr,id));
	putchar('F'),putchar('A'),putchar('I'),putchar('L'),putchar('\n');
	return;
}
void rev(int id,int l,int r)
{
	IT itr=cut3(r+1),itl=cut3(l);
	if (itl->v != id)
	{
		putchar('F'),putchar('A'),putchar('I'),putchar('L'),putchar('\n');
		return;
	}
	for (IT it=itl;it != itr;it++)
	{
		if (it->v != id)
		{
			putchar('F'),putchar('A'),putchar('I'),putchar('L'),putchar('\n');
			//it--;
			int fr=it->l-1;
			//it++;
			tree3.erase(itl,it);
			tree3.insert(node(l,fr,id));
			return;
		}
	}
	IT itr2=cut2(r+1),itl2=cut2(l);
	if (itl2->v != 0)
	{
		putchar('F'),putchar('A'),putchar('I'),putchar('L'),putchar('\n');
		return;
	}
	for (IT it=itl2;it != itr2;it++)
	{
		if (it->v != 0)
		{
			putchar('F'),putchar('A'),putchar('I'),putchar('L'),putchar('\n');
			//it--;
			int fr=it->l-1;
			//it++;
			tree2.erase(itl2,it);
			tree2.insert(node(l,fr,0));
			return;
		}
	}
	IT itfr=cut2(r+1),itfl=cut2(l);
	tree2.erase(itfl,itfr);
	tree2.insert(node(l,r,id));
	putchar('O'),putchar('K'),putchar('\n');
	return;
}
void query(int pos)
{
	IT it=tree2.lower_bound(node(pos));
	if (it->l > pos)
	{
		it--;
	}
	if (it->v == 0)
	{
		write(0);
		putchar(' ');
		write(0);
		putchar('\n');
		return;
	}
	write(it->v);
	putchar(' ');
	IT it2=tree.lower_bound(node(pos));
	if (it2->l > pos)
	{
		it2--;
	}
	write(it2->v);
	putchar('\n');
	return;
}
int main()
{
	int n,m,k,id,l,r,x,p,opt;
	read(n),read(m),read(k);
	tree.insert(node(1,m,0));
	tree2.insert(node(1,m,0));
	tree3.insert(node(1,m,0));
	for (int chtholly = 1;chtholly <= k;chtholly++)
	{
		read(opt);
		if (opt == 0)
		{
			read(id),read(l),read(r),read(x);
			writein(id,l,r,x);
		}
		else if (opt == 1)
		{
			read(id),read(l),read(r);
			deleteall(id,l,r);
		}
		else if (opt == 2)
		{
			read(id),read(l),read(r);
			rev(id,l,r);
		}
		else
		{
			read(p);
			query(p);
		}
	}
	return 0;
 } 
```
