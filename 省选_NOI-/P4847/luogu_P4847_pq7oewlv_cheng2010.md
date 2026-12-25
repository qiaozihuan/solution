# 题解：P4847 银河英雄传说V2

## 前言：
这道题是我第一道~~误交~~看过题面的紫题，就写一篇题解纪念一下吧。

## 一、题意
1. 将两段区间合并为一条区间；
2. 将一段区间分裂为两段区间；
3. 判断两点连通性及求两点之间路径上的点权值和。

## 二、思路
分裂？合并？FHQ_treap！

但是，treap 都是认父不认子，而操作都是对于某个节点，怎么办？

考虑维护每个节点的父亲，操作时，不断往上跳找根。

现在就来看看具体的过程吧！

- ##### 操作一

找到两个节点的根，直接合并。

- ##### 操作二
找到 $x$ 在子树中的排名，再按大小分裂。

- ##### 操作三
在分裂、合并时，维护一下区间和。

## 三、code
```cpp
#include<bits/stdc++.h>
#define tp_rt Tree.root
#define int long long//图省事
#define INF 21474836470000000
using namespace std;
const int N=1e6+7;
int n,m;
struct FHQ_treap
{
	int lson,rson,siz,rnd,val,sum;
	int fa; 
}tree[N];
struct FHQ_TREAP
{
	int cnt;
	int root;
	inline void change(int x)
	{
		tree[x].siz=tree[tree[x].lson].siz+tree[tree[x].rson].siz+1;
		tree[x].sum=tree[x].val;
		if(tree[x].lson) tree[x].sum+=tree[tree[x].lson].sum,tree[tree[x].lson].fa=x;
		if(tree[x].rson) tree[x].sum+=tree[tree[x].rson].sum,tree[tree[x].rson].fa=x;
	}
	inline int get_rt(int x)
	{
		while(tree[x].fa) x=tree[x].fa;
		return x;
	}
	inline void split_siz(int now,int key,int &x,int &y)
	{
		if(!now)
		{
			x=y=0;
			return;
		}
		if(tree[tree[now].lson].siz+1<=key)
		{
			x=now;
			split_siz(tree[now].rson,key-1-tree[tree[now].lson].siz,tree[now].rson,y);
		}
		else
		{
			y=now;
			split_siz(tree[now].lson,key,x,tree[now].lson);
		}
		change(now);
	}
	inline int merge(int x,int y)
	{
		if(!x||!y) return x|y;
		if(tree[x].rnd<tree[y].rnd)
		{
			tree[x].rson=merge(tree[x].rson,y);
			change(x);
			return x; 
		}
		tree[y].lson=merge(x,tree[y].lson);
		change(y);
		return y;
	}
	inline int kth(int now)
	{
		int cnt=tree[tree[now].lson].siz+1;
		while(now)
		{
			if(tree[tree[now].fa].rson==now)
			{
				cnt+=(tree[tree[tree[now].fa].lson].siz+1);
			}
			now=tree[now].fa;
		}
		return cnt;
	}
}Tree;
signed main()
{
	srand(time(NULL));
	scanf("%lld %lld",&n,&m);
	for(int i=1;i<=n;i++)
	{
		scanf("%lld",&tree[i].val);
		tree[i].sum=tree[i].val;
		tree[i].siz=1;
		tree[i].rnd=rand();
	}
	while(m--)
	{
		char opt;
		int x,y;
		cin>>opt;
		scanf("%lld",&x);
		if(opt=='M')
		{
			scanf("%lld",&y);
			int r1=Tree.get_rt(x);
			int r2=Tree.get_rt(y);
			if(r1!=r2) Tree.merge(r2,r1);//记得是插入到后面
		}
		else if(opt=='D')
		{
			int rt=Tree.get_rt(x),r1,r2;
			x=Tree.kth(x);
			Tree.split_siz(rt,x-1,r1,r2);
			tree[r1].fa=0;
			tree[r2].fa=0;
		}
		else if(opt=='Q')
		{
			scanf("%d",&y);
			int rt_x=Tree.get_rt(x),rt_y=Tree.get_rt(y),r1,r2,r3;
			if(rt_x!=rt_y)
			{
				puts("-1");
				continue;
			}
			int siz_x=Tree.kth(x);
			int siz_y=Tree.kth(y);
			if(siz_x>siz_y) swap(siz_x,siz_y);
			Tree.split_siz(rt_x,siz_y,r1,r3);
			Tree.split_siz(r1,siz_x-1,r1,r2);
			printf("%lld\n",tree[r2].sum);
			Tree.merge(Tree.merge(r1,r2),r3);
		}
	}
}
```
