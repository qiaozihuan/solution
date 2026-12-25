# P2596 [ZJOI2006] 书架 题解

-----------------

[题目传送门](https://www.luogu.com.cn/problem/P2596)。

现有的题解并没有我这种乱搞做法，所以我来讲讲。

时间复杂度同样是 $O(m\log n)$ 的。

前置知识：FHQ-Treap。

注：此做法想法由我产生、代码由我独立完成。感谢 @[acb437](https://www.luogu.com.cn/user/520359) 大佬提供思路指导。

----------------

## 题意

你要维护 $n$ 个元素，$n$ 个元素的编号构成 $1$ 到 $n$ 的排列，有以下操作：
- $\texttt{Top}$：将编号为 $x$ 的元素放在最前。
- $\texttt{Bottom}$：将编号为 $x$ 的元素放在最后。
- $\texttt{Insert}$：将编号为 $x$ 的元素拿出，并重新插入到 $t$ 个位置之前或之后。
- $\texttt{Ask}$：查询编号为 $x$ 的元素的排名 $-1$。
- $\texttt{Query}$：查询排名为 $x$ 的元素的编号。

**注意到题目中的 $t\in[-1,1]$，但是我这个做法可以解决任意合法的 $t$，下文将默认是任意的 $t$。**

--------------

## 思路

### step 1

考虑每个编号为 $i$ 的元素维护一个 $val_{i}$ 表示该元素的位置（排名）。

1. $\texttt{Top}$ 操作：

   令该元素排名为 $x$（查找该元素排名的方法将在后面 $\texttt{Ask}$ 操作讲）。

   所有 $val_i\in[1,x-1]$ 的元素的 $val_i+1$。

   该元素的 $val=1$。
2. $\texttt{Bottom}$ 操作：

   同理，令该元素排名为 $x$。
   
   所有 $val_i\in[x+1,n]$ 的元素的 $val_i-1$。

   该元素的 $val=n$。
3. $\texttt{Insert}$ 操作：

   令该元素排名为 $x$。

   - 若 $t>0$，所有 $val_i\in[x+1,x+t]$ 的元素的 $val_i-1$，该元素的 $val=x+t$；
   - 若 $t=0$，直接退出，不操作；
   - 若 $t<0$，所有 $val_i\in[x+t,x-1]$ 的元素的 $val_i+1$，该元素的 $val=x+t$。
4. $\texttt{Ask}$ 操作：

   我们这里默认 $\texttt{Ask}$ 操作返回的是排名，最后将答案 $-1$ 即可。

   令传入的编号为 $i$，由于所有位置（$val$）也构成排列，所以我们可以直接返回 $val_i$。
5. $\texttt{Query}$ 操作：

   等价于把所有 $val_i\in[1,x]$ 的 $i$ 取出来，查询其中最大的 $val_i$ 所对应的 $i$。

----------------

### step 2

**问题转化成我们需要维护一个数据结构，支持以下操作：**
- 将 $val\in[l,r]$ 的元素取出，进行 $+1$ 或 $-1$ 或查询取出后的最大的 $val$（其实就是 $r$）；
- 单点修改某个元素的 $val$。

大家看看是不是这样。

----------------

### step 3

然后我们考虑维护一颗 FHQ-Treap，**这颗平衡树上的节点编号就是输入的编号，每个节点维护一个 $val$ 代表位置**。

如样例：`1 3 2 7 5 8 10 4 9 6`：

节点 $1$ 的 $val=1$，节点 $3$ 的 $val=2$，节点 $2$ 的 $val=3$，节点 $7$ 的 $val=4$，$\dots$，节点 $6$ 的 $val=10$。

然后我们按照 $val$ 分裂，按照随机值 $rnk$ 合并即可。

由于只有 $+1$ 和 $-1$，修改前后的元素不会有大于 $1$ 的交，不会破坏 Treap 的性质。

故不需要平衡树启发式合并（~~好像叫这个名字吧~~），直接按照朴素合并的即可。

具体地：

- 区间修改时先分裂出区间，对区间根节点打懒标记即可。

- 查询最大时先分裂出区间，从区间根节点不断往右儿子走即可。

- 单点修改时把单点单独分出来，然后直接修改 $val$，不需要打标记，然后合并即可，注意要分裂出 $4$ 个区间才能满足合并的有序性。

---------------

### 一些细节

1. 由于我们是在区间 $+1$ 或 $-1$ **后**进行单点修改，**一定存在**两个相同的 $val$，单点修改时分裂出的单点**一定会有**两个，我们可以传入我们要修改的元素编号，先把两个的父子关系断开，对两个都判断一下是不是我们想要的那个点，必有一个是的，然后朴素合并。

2. $\texttt{Ask}$ 操作中要返回 $val_i$，由于懒标记的存在，我们得先从 $i$ 走到根节点，然后再从根节点走回 $i$，从根节点到 $i$ 这个过程需要不断 pushdown，相对于普通的 FHQ-Treap，我们还需维护每个节点的父亲 $fa_u$，然后递归暴力跳父亲即可实现以上内容。

---------------

## AC 代码（带注释）

注意到这种乱搞写法很难写，还需分类讨论大小关系，~~所以我就不放代码了~~。

~~那怎么行呢，总有一些人是想抄代码的对吧，我要成全他们。~~

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
int in()
{
	int k=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=8e4+10;
int n;
struct fhq_treap
{
private:
	struct node{int lc,rc,siz,val,rnk,tag,fa;}tr[N];
	#define lc(x) tr[x].lc
	#define rc(x) tr[x].rc
	#define fa(x) tr[x].fa
	int root=0;
	int newnode(int id,int val){tr[id]={0,0,1,val,rand(),0,0};return id;}
	void pushup(int x){tr[x].siz=tr[lc(x)].siz+tr[rc(x)].siz+1;}
	void pushdown(int x) // 下传标记
	{
		if(!tr[x].tag)return;
		if(lc(x))tr[lc(x)].tag+=tr[x].tag,tr[lc(x)].val+=tr[x].tag;
		if(rc(x))tr[rc(x)].tag+=tr[x].tag,tr[rc(x)].val+=tr[x].tag;
		tr[x].tag=0;
	}
	void split(int k,int &x,int &y,int v,int d=0) // 按 val 分裂
	{
		if(!k)return x=y=0,void();
		pushdown(k);
		if(tr[k].val<=v)
		{
			x=k,split(rc(x),rc(x),y,v,d+1);
			if(rc(x))fa(rc(x))=x;
		}
		else
		{
			y=k,split(lc(y),x,lc(y),v,d+1);
			if(lc(y))fa(lc(y))=y;
		}
		pushup(k);if(!d)fa(x)=fa(y)=0; // 有个小细节，由于我们要维护 fa，分裂出来的两颗子树的根是没有 fa 的，要清空
	}
	int merge(int x,int y) // 朴素的合并
	{
		pushdown(x),pushdown(y);
		if(!x||!y)return x|y;
		if(tr[x].rnk<tr[y].rnk)
		{
			rc(x)=merge(rc(x),y);
			if(rc(x))fa(rc(x))=x;
			pushup(x);return x;
		}
		else
		{
			lc(y)=merge(x,lc(y));
			if(lc(y))fa(lc(y))=y;
			pushup(y);return y;
		}
	}
	void add(int l,int r,int v) // 把 val 属于 [l,r] 的节点的 val 全部加上 v（v=1/-1）
	{
		int x,y,z;split(root,x,y,r),split(x,x,z,l-1);
		tr[z].tag+=v,tr[z].val+=v;
		root=merge(merge(x,z),y);
	}
	void change(int id,int v) // 单点赋值，要分讨大小
	{
		int a,b,c,d,val=tr[id].val;
		if(val<v) // a=[1,val-1],b=val,c=[val+1,v],d=[v+1,n]
		{
			split(root,a,b,val-1),split(b,b,c,val),split(c,c,d,v);
			assert(tr[b].siz==2);
			int x=b,y=lc(b)|rc(b); // 把 b 子树的两个节点拿出来，此时 lc(b) 和 rc(b) 必有一个是 0
			fa(y)=lc(x)=rc(x)=0; // 断绝父子关系
			if(x!=id)swap(x,y); // 令 x 为要修改的单点
			tr[x].val=v;
			root=merge(a,merge(y,merge(merge(c,x),d)));
		}
		else if(val>v) // a=[1,v],b=[v+1,val-1],c=val,d=[val+1,n]
		{
			split(root,a,b,v),split(b,b,c,val-1),split(c,c,d,val);
			assert(tr[c].siz==2);
			int x=c,y=lc(c)|rc(c); // 下面同理，不写注释了
			fa(y)=lc(x)=rc(x)=0;
			if(x!=id)swap(x,y);
			tr[x].val=v;
			root=merge(merge(a,x),merge(b,merge(y,d)));
		}
	}
public:
	void push_back(int id,int val){root=merge(root,newnode(id,val));} // 插入
	int ask(int s) // Ask 操作
	{
		if(fa(s))ask(fa(s)),pushdown(fa(s));
		return tr[s].val;
	}
	int query(int s) // Query 操作
	{
		int x,y;split(root,x,y,s);
		int ans=x;while(rc(ans))ans=rc(ans);
		assert(tr[ans].val==s);
		root=merge(x,y);return ans;
	}
	void top(int id){int s=ask(id);add(1,s-1,1),change(id,1);} // Top 操作
	void bottom(int id){int s=ask(id);add(s+1,n,-1),change(id,n);} // Bottom 操作
	void insert(int id,int t) // Insert 操作
	{
		if(!t)return; // t=0 不操作，退出
		int s=ask(id);
		if(t>0)add(s+1,s+t,-1),change(id,s+t); // 还要有恶心的分讨
		else add(s+t,s-1,1),change(id,s+t);
	}
}T;
int main()
{
	srand(time(0));
	n=in();int m=in();
	for(int i=1;i<=n;i++)T.push_back(in(),i);
	while(m--)
	{
		char c=getchar();
		while(!isalpha(c))c=getchar();
		int s=in();
		switch(c)
		{
			case 'T':T.top(s);break;
			case 'B':T.bottom(s);break;
			case 'I':T.insert(s,in());break;
			case 'A':out(T.ask(s)-1),putchar('\n');break; // 要 -1
			case 'Q':out(T.query(s)),putchar('\n');break;
			default:puts("What's this?");
		}
	}
	return 0;
}
```

时间复杂度 $O(m\log n)$。

还是有一点[难调](https://www.luogu.com.cn/record/list?pid=P2596&user=865625)的，放一个带调试信息的[版本](https://www.luogu.com.cn/record/204846904)。
