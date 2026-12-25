# 题意：

写一个支持单点修改和单点查询一个序列某个历史版本的数据结构。

# 算法介绍：

什么是可持久化？可持久化指支持访问或修改数据结构的某一历史版本。

什么是线段树？不会请出门左转把[线段树](https://www.luogu.com.cn/problem/P3372)学了。

可持久化线段树，又称主席树，是一个支持访问或修改一个序列某一历史版本的数据结构。

暴力做法就是每次操作就把当前版本复制一遍，肯定过不了，

都说是线段树了，我们可以先把这个序列放到一个线段树上，考虑到线段树的性质，每一次单点修改会改变 $\log_2n$ 个点，同时为了记录这些历史版本，我们不能直接在线段树上进行修改，那怎么办呢，我们可以新建 $\log_2n$ 个点去存这些点改变后的值，

举个例子：

有一个长度为 $6$ 的序列，将它转换为线段树后修改第 $2$ 个点，这棵主席树就会长成下面这样，红色点就是需要新建的点。

![](https://pic1.imgdb.cn/item/684a9a9c58cb8da5c84808be.png)

~~图有点丑，别喷。~~

然后可以发现主席树的一些性质：

1. 每个孩子可以有多个父亲，但每个父亲最多有两个孩子；
2. 主席树有多个根，每个根对应一个历史版本。

所以我们不能用普通线段树的方式记录两个孩子，即左右儿子的编号不能为 $id\times2$ 和 $id\times2+1$，这个时候就要拿出动态开点这个东西了，同时线段树里每一个节点都要多记两个值，分别是左儿子的编号和右儿子的编号，

同时我们还要开一个数组记录每一个版本的根。

# 代码：

### 建树：

记得用动态开点，最开始建出的树对应版本 $0$。

```cpp
il void build(int &id,int l,int r)
{
	id=++cnt;//动态开点
	tree[id].l=l;
	tree[id].r=r;
	if(l==r)
	{
		tree[id].sum=read();
		return;
	}
	int mid=l+r>>1;
	build(tree[id].ls,l,mid);
	build(tree[id].rs,mid+1,r);
}
```

### 2. 新建节点：

直接将原来点的数据复制过去即可。

```cpp
il void new_node(int &x)
{
	tree[++cnt]=tree[x];
	x=cnt;
}
```
### 单点修改：

先将要修改的版本复制到当前版本在进行修改，其实就是把要修改的版本的根复制到当前版本的根，

还有被修改过的点需要全部重建，

就是在普通线段树的单点修改上加了一个新建节点。

```cpp
il void update(int &id,int p,int x)
{
	if(tree[id].l>p||tree[id].r<p)return;
	new_node(id);
	if(tree[id].l==tree[id].r)
	{
		tree[id].sum=x;
		return;
	}
	update(tree[id].ls,p,x);
	update(tree[id].rs,p,x);
}
```
### 单点查询：

几乎和普通线段树的单点查询一模一样，

注意此题查询操作也会产生新的版本。

```cpp
il int query(int id,int x)
{
	if(tree[id].l>x||tree[id].r<x)return 0;
	if(tree[id].l==tree[id].r)return tree[id].sum;
	return query(tree[id].ls,x)+query(tree[id].rs,x);
}
```

### 代码完全体：
```cpp
#include<bits/stdc++.h>
#define il inline
#define re register
using namespace std;
il int read()
{
	re int x=0,f=1;
	char c;
	while(!isdigit(c=getchar()))
	{
		if(c=='-')f=-1;
	}
	while(isdigit(c))
	{
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}
il void writing(re int x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>9)writing(x/10);
	putchar(x%10+48);
}
il void write(re int x)
{
	writing(x);
	puts(""); 
}
const int N=1000005;
struct node
{
	int ls,rs,sum,l,r;
}tree[N*30];
int cnt,root[N];
il void new_node(int &x)
{
	tree[++cnt]=tree[x];
	x=cnt;
}
il void build(int &id,int l,int r)
{
	id=++cnt;
	tree[id].l=l;
	tree[id].r=r;
	if(l==r)
	{
		tree[id].sum=read();
		return;
	}
	int mid=l+r>>1;
	build(tree[id].ls,l,mid);
	build(tree[id].rs,mid+1,r);
}
il void update(int &id,int p,int x)
{
	if(tree[id].l>p||tree[id].r<p)return;
	new_node(id);
	if(tree[id].l==tree[id].r)
	{
		tree[id].sum=x;
		return;
	}
	update(tree[id].ls,p,x);
	update(tree[id].rs,p,x);
}
il int query(int id,int x)
{
	if(tree[id].l>x||tree[id].r<x)return 0;
	if(tree[id].l==tree[id].r)return tree[id].sum;
	return query(tree[id].ls,x)+query(tree[id].rs,x);
}
signed main()
{
	int n=read(),Q=read();
	build(root[0],1,n);
	for(int i=1;i<=Q;i++)
	{
		int rt=read(),op=read(),x=read(),y;
		if(op==1)
		{
			y=read();
			root[i]=root[rt];
			update(root[i],x,y);
		}
		else
		{
			write(query(root[rt],x));
			root[i]=root[rt];
		}
	}
	return 0;
}
```

# 正确性证明：

### 时间复杂度：

1. 单点修改：每次修改一共要往下搜 $\log_2n$ 层，共要新建 $\log_2n$ 个点，新建节点 $O(1)$ ，单次时间复杂度为 $O(\log n)$；
2. 单点查询：一共要往下搜 $\log_2n$ 层，单次时间复杂度为 $O(\log n)$。
3. 建树：$O(n)$。

总共有 $m$ 次操作，一次建树，总时间复杂度为 $O(n+m\log n)$。

### 空间复杂度：
1. 建树：$O(n)$；
2. 单点修改：每次修改时要新建 $\log_2n$ 个点，单次空间复杂度为  $O(\log n)$。

总共有 $m$ 次操作，一次建树，总空间复杂度为 $O(n+m\log n)$。
