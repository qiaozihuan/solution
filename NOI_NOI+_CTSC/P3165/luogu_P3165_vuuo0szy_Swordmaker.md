## 背景
这道题的 splay 解法相信大家已经很了解了。然而，作为一个刚学 splay 没多久的蒟蒻，我在写这道题时遇到了一个比较玄学的问题，因此来和大家分享下自己的情况，希望帮助到更多的人。~~顺便安利一下自己的码风~~。

## 感谢
感谢机房同学 @[Thomas_Liu](https://www.luogu.com.cn/user/1531023) 以及 @[CT2324](https://www.luogu.com.cn/user/1300702) 和我讨论了好几个小时才解决这个问题。

## 问题
一开始，我写了这样一份代码，由于篇幅所限，这里仅展示几个有关的函数：
```cpp
inline void pushdown(int x)
{
	if(tree[x].tag)
	{
		tree[ls(x)].tag^=1,tree[rs(x)].tag^=1;
		swap(ls(x),rs(x));
		tree[x].tag^=1;
	}
}
void splay(int x,int top)
{
	if(!top) root=x;
	while(fa(x)!=top)
	{
		int f=fa(x),ff=fa(f);
		if(ff!=top) ident(x,f)^ident(f,ff)?rotate(x):rotate(f);
		rotate(x);
	}
}
signed main()
{
	n=read();
	for(int i=2;i<=n+1;i++)
	{
		a[i].val=read(),a[i].pos=i;
	}
	a[1].val=-inf,a[1].pos=1,a[n+2].val=inf,a[n+2].pos=n+2;
	sort(a+1,a+n+3);
	root=build(1,n+2,0);
	for(int i=2;i<=n+1;i++)
	{
		splay(a[i].pos,0);
		int pos=tree[ls(root)].siz+1;
		spaceput(pos-1);
		rev(i,pos);
	}
	return 0;
}
```
然后在本地测试运行时直接 TLE 了，根本跑不下去。
然后很神奇的一点是，如果把 pushdown 函数换成这样：
```cpp
inline void pushdown(int x)
{
	if(x&&tree[x].tag)//注意这里！！！ 
	{
		tree[ls(x)].tag^=1,tree[rs(x)].tag^=1;
		swap(ls(x),rs(x));
		tree[x].tag^=1;
	}
}
```
就不会 TLE 了，而是会 WA 好多。

那么为什么会出现这样的情况呢？

经过我和上面提到的两位大佬的讨论，我们的思考结果如下：

因为我在建树时，是这样的：
```cpp
int build(int l,int r,int f)
{
	if(l>r) return 0;
	int mid=(l+r)>>1;
	fa(mid)=f,ls(mid)=build(l,mid-1,mid),rs(mid)=build(mid+1,r,mid),tree[mid].tag=0;
	pushup(mid);
	return mid;
}
```
可以看到，我**并没有**对叶子结点进行任何特殊的处理，因此，所有叶子结点的**并不存在的儿子**和根结点**并不存在的父亲**的编号相同，都是 $0$。

然后，在 pushdown 时可能到了**叶子结点**，对叶子结点的空儿子进行了懒标记异或，使得编号为 $0$ 的结点在异或后**有了懒标记**。而上文已经提到，根节点的父亲编号也为 $0$，在下一次 pushdown 时，如果仍访问到空结点，则由于根结点父亲懒标记的存在，**整棵树**就会被下传懒标记并反转！

于是，如果你不想在 pushdown 函数里判断，你也可以干类似于下面的操作：
```cpp
root=build(1,n+2,n+10);//将根的编号和其他空结点编号进行区分
for(int i=2;i<=n+1;i++)
{
	splay(a[i].pos,n+10);
	int pos=tree[ls(root)].siz+1;
	spaceput(pos-1);
	rev(i,pos);
}
```
并将所有 splay 中填 $0$ 的地方改为根结点的编号。

以上是关于是否 TLE 的问题，接下来，我们来解决如何将程序改正确的问题。

很多题解与讨论版都在强调一定要在 rotate 或 splay 函数中进行 pushdown 操作，但并没有说为什么。于是，下面来说一下我们的理解：

先结合一下样例，我们的数组内排完序是这样的：
```
val：-inf 1 2 3 4 5 6 inf
pos:   1  5 7 2 3 4 6  8
```

然后，回到 build 函数：
```cpp
int build(int l,int r,int f)
{
	if(l>r) return 0;
	int mid=(l+r)>>1;
	fa(mid)=f,ls(mid)=build(l,mid-1,mid),rs(mid)=build(mid+1,r,mid),tree[mid].tag=0;
	pushup(mid);
	return mid;
}
```
我们钦定左儿子的值小于根的值小于下标，在这个过程中，我们实际上是在根据 $pos$ 来建树。在每次查询时通过将查询的树 splay 换到根，统计左子树大小的方式来回答询问。

那么为何要在 splay 或 rotate 进行 pushdown 呢？

让我们回到题目本身。我们要输出的是第 $i$ 次第 $i$ 低的元素的位置，而上文已经提到过我们查询的方法，即通过 splay 换根操作，统计左子树大小的方式来查询。这样在查询时，整棵树实际上**只是打上了懒标记**而已，并**没有**实际上真正地**翻转整棵树**。换句话说，也就是没有执行题目中机械臂的操作，而只是通过标记来记录了操作。此时，这棵树的结构如果对应到序列的话，是对应着上一次排完序的结果，未对序列翻转操作进行维护。所以，显而易见会答案错误。

因此，我们可以在 splay 里这么做：
```cpp
void splay(int x,int top)
{
	if(!top) root=x;
	while(fa(x)!=top)
	{
		int f=fa(x),ff=fa(f);
		pushdown(ff),pushdown(f),pushdown(x);
		if(ff!=top) ident(x,f)^ident(f,ff)?rotate(x):rotate(f);
		rotate(x);
	}
}
```
也可以在 rotate 函数中维护：
```cpp
void rotate(int x)
{
	int f=fa(x),ff=fa(f),k=ident(x,f);
	pushdown(x),pushdown(f),pushdown(ff);
	connect(tree[x].s[k^1],f,k);
	connect(x,ff,ident(f,ff));
	connect(f,x,k^1);
	pushup(f),pushup(x);
}
```
这样如果不写挂的话应该就过了。

## code
```cpp
#include<bits/stdc++.h>
#define int long long
//#define getchar getchar_unlocked
//#define putchar putchar_unlocked
inline int read()
{
	int x=0,f=1;
	char c=getchar();
	while(c>'9'||c<'0')
	{
		if(c=='-') f=0;
		c=getchar();
	}
	while(c>='0'&&c<='9')
	{
		x=(x<<3)+(x<<1)+(c^48);
		c=getchar();
	}
	return f?x:-x;
}
inline void write(int x)
{
	if(x<0) x=-x,putchar('-');
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
inline void spaceput(int x)
{
	write(x);
	putchar(' ');
}
using namespace std;
constexpr int inf=1e14;
constexpr int N=1e5+5;
int n,tot,idx,root;
struct node
{
	int val,pos;
	friend bool operator < (node A,node B)//重载小于号，保证排序完值相等的元素相对位置大小不变 
	{
		if(A.val!=B.val) return A.val<B.val;
		return A.pos<B.pos;
	}
}a[N];
struct splaytree
{
	int s[2],fa,siz,tag;
}tree[N];
#define fa(x) tree[x].fa
#define ls(x) tree[x].s[0]
#define rs(x) tree[x].s[1]
namespace SplayTree
{
	inline void pushup(int x)
	{
		tree[x].siz=tree[ls(x)].siz+tree[rs(x)].siz+1;
	}
	inline void pushdown(int x)
	{
		if(x&&tree[x].tag)
		{
			tree[ls(x)].tag^=1,tree[rs(x)].tag^=1;
			swap(ls(x),rs(x));
			tree[x].tag^=1;
		}
	}
	inline int ident(int x,int f)
	{
		return rs(f)==x;
	}
	inline void connect(int x,int f,int k)
	{
		tree[f].s[k]=x,fa(x)=f;
	}
	void rotate(int x)
	{
		int f=fa(x),ff=fa(f),k=ident(x,f);
		pushdown(x),pushdown(f);
		connect(tree[x].s[k^1],f,k);
		connect(x,ff,ident(f,ff));
		connect(f,x,k^1);
		pushup(f),pushup(x);
	}
	void splay(int x,int top)
	{
		if(!top) root=x;
		while(fa(x)!=top)
		{
			int f=fa(x),ff=fa(f);
			pushdown(ff),pushdown(f),pushdown(x);
			if(ff!=top) ident(x,f)^ident(f,ff)?rotate(x):rotate(f);
			rotate(x);
		}
	}
	int build(int l,int r,int f)
	{
		if(l>r) return 0;
		int mid=(l+r)>>1;
		fa(mid)=f,ls(mid)=build(l,mid-1,mid),rs(mid)=build(mid+1,r,mid),tree[mid].tag=0;
		pushup(mid);
		return mid;
	}
	int findx(int x)
	{
		int now=root;
		while(1)
		{
			pushdown(now);
			if(x<=tree[ls(now)].siz) now=ls(now);
			else
			{
				x-=tree[ls(now)].siz+1;
				if(!x) return now;
				now=rs(now);
			}
		}
	}
	void rev(int x,int y)
	{
		int l=x-1,r=y+1;
		l=findx(l),r=findx(r);
		splay(l,0),splay(r,l);
		tree[ls(rs(root))].tag^=1; 
	}
}
using namespace SplayTree;
signed main()
{
	n=read();
	for(int i=2;i<=n+1;i++)
	{
		a[i].val=read(),a[i].pos=i;
	}
	a[1].val=-inf,a[1].pos=1,a[n+2].val=inf,a[n+2].pos=n+2;
	sort(a+1,a+n+3);
	root=build(1,n+2,0);
	for(int i=2;i<=n+1;i++)
	{
		splay(a[i].pos,0);
		int pos=tree[ls(root)].siz+1;
		spaceput(pos-1);
		rev(i,pos);
	}
	return 0;
}
```

## 总结
关于本题中 splay 易错的几个点，可以看[这篇文章](https://www.cnblogs.com/CT2324/p/18957165)来注意。

这次调代码花了挺长时间，但也注意到了写 splay 时很多平时不会注意到的小细节，感觉挺有用的，所以来分享给大家。

感谢阅读！
