# P3960 [NOIP 2017 提高组] 列队 题解

[题目传送门](https://www.luogu.com.cn/problem/P3960)。

**请读者注意：**~~本题解采用动态开点线段树，但是写得很丑，不仅代码长还很慢。~~

~~但是优化空间很大，然而我比较懒，所以闲来无事的读者可以帮忙优化一下。~~

**~~因此，仅参考思路即可，不推荐看代码！！~~**

update on 2025-03-07：修了 $\LaTeX$，现在应该能过审了。

Fun Fact：

注意到我 2023-08-14 的时候不知道怎么想的，交了一发[暴力](https://www.luogu.com.cn/record/120814304)。

但是我又十分看不爽之前没有过的题，然后它正好也是我最喜欢的数据结构题，我决心今天把它过了。

然而调了一个上午（真的整个上午都在调），竟是因为……

--------------------

## 题意

给一个 $n\times m$ 的方阵，每次把元素 $(x,y)$ 拿出来。

然后向左对齐，此时空位在 $(x,m)$。再向前对齐，此时空位在 $(n,m)$，最后把这个元素放回 $(n,m)$。

问每一次的元素的编号是多少。刚开始元素 $(i,j)$ 的编号是 $(i-1)\times m+j$。

-----------------

## 思路

首先注意到向前对齐只会影响第 $m$ 列。

这时我们有一个初步的思路：对每一行维护一个长度为 $m-1$ 的数据结构，对最后一列再维护一个长度为 $n$ 的数据结构。

在这里，我们规定第 $i$ 行的数据结构叫做 $T_i$，最后一列的数据结构叫做 $T_{n+1}$。

注意到如果按照从左往右，从上到下的顺序，原题等价于：

不考虑 $y=m$（特判即可）：

1. 找到 $T_x$ 中排名为 $y$ 的元素的 $id$（记为 $ida$）并删除；
2. 找到 $T_{n+1}$ 中排名为 $x$ 的元素的 $id$（记为 $idb$）并删除；
3. 在 $T_x$ 的末尾插入 $id$ 为 $idb$ 的元素；
4. 在 $T_{n+1}$ 的末尾插入 $id$ 为 $ida$ 的元素。

是不是很像平衡树？但是我们事先不能全部把元素加进平衡树中（时空都不允许），这样的话找排名就很不方便。

考虑动态开点权值线段树。

可以这样考虑：

线段树叶子结点上维护一个 $id$（非叶子不维护）。

所有元素维护 $sum$ 表示前缀删除的元素个数和。

找到排名为 $k$ 的元素，线段树二分即可（具体地，二分出位置 $p$ 满足 $p-sum_p=k$）；

删除元素，先进行上面的操作，找到这个元素在线段树节点的编号，$sum\gets1$，$id\gets-1$（$\gets$ 是赋值符号，下同。）

插入元素，同样的，先找到元素，$id\gets v$。

就做完了，时间复杂度 $O(q\log\max\{n,m\})$，常数极大。

--------------

## 一些细节

我们需要 $\texttt{pushup}$，由于是维护前缀和，$tr[x].sum\gets tr[rs(x)].sum$ 即可。

我们需要 $\texttt{modify}$，由于是单点加，维护前缀和，所以要把单点到 $N$ 的所有元素加，也就是区间修改。

我们需要 $\texttt{querysum}$，单点查询对应的 $sum$。

我们需要 $\texttt{putid}$，把线段树节点的第 $p$ 位置的 $id$ 赋为 $v$。

我们需要 $\texttt{findid}$，找到线段树节点的第 $p$ 位置的 $id$。

我们需要 $\texttt{kth}$，用于找到排名为 $k$ 的元素在线段树上的位置。由于我们不能二分到一个已经被删除的位置，我们还要维护区间删除个数和 $delsum$。

以上都是线段树的内容。

我们还需要一个 $\texttt{getid}$，找到方阵中 $(x,y)$ 的 $id$。

为了应对中间删除的元素，由于不好描述，$\texttt{getid}$ 伪代码如下（不考虑 $y=m$）：

```cpp
k=kth(rt[x],y);
id=findid(rt[x],k);
if(id==0)return (x-1)*m+y+querysum(rt[x],k); // 会有没找到的情况！！！此时对应地往后移。
else return id;
```

**还有！如果有多颗线段树，动态开点线段树的 $cnt$ 要先设为 $n$（本代码中是 $n+1$）！！！我就因为这一个错误调了一个上午！**（根据写法不同也会有区别。）

--------------

## AC 代码

```cpp
// 我怎么 2023 年还交了一发暴力啊
// 虽然但是我现在来写，也调了很久
// 警示后人：如果有多颗线段树，动态开点线段树的 cnt 要先设为 n（本代码中是 n+1）
// 警示后人：十年 oi 一场空，不开 ll 见祖宗
// 我删去了调试信息和 assert，要看调试信息的看我之前的提交记录
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
#define int long long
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
const int N=3e5+10;
struct Seg
{
	struct node{int lc,rc,sum,lazy,delsum,id;}tr[N*80];
	#define lc tr[x].lc
	#define rc tr[x].rc
	void pushup(int x){tr[x].sum=tr[rc].sum,tr[x].delsum=tr[lc].delsum+tr[rc].delsum;}
	#define mid ((l+r)>>1)
	int cnt=0;
	void pushdown(int x,int l,int r)
	{
		if(!lc)lc=++cnt;
		if(!rc)rc=++cnt;
		if(!tr[x].lazy)return;
		tr[lc].lazy+=tr[x].lazy,tr[lc].sum+=tr[x].lazy;
		tr[rc].lazy+=tr[x].lazy,tr[rc].sum+=tr[x].lazy;
		tr[x].lazy=0;
	}
	void modify(int &x,const int ql,const int qr,const int v,int l=1,int r=(N<<1))
	{
		if(l>=ql&&r<=qr)return tr[x].lazy+=v,tr[x].sum+=v,void();
		pushdown(x,l,r);
		if(ql<=mid)modify(lc,ql,qr,v,l,mid);
		if(qr>mid)modify(rc,ql,qr,v,mid+1,r);
		pushup(x);
	}
	int querysum(int &x,const int p,int l=1,int r=(N<<1))
	{
		if(l==r)return tr[x].sum;
		pushdown(x,l,r);
		if(p<=mid)return querysum(lc,p,l,mid);
		else return querysum(rc,p,mid+1,r);
	}
	void putid(int &x,const int p,const int id,int l=1,int r=(N<<1))
	{
		if(!x)x=++cnt;
		if(l==r)
		{
			tr[x].id=id;
			if(id==-1)tr[x].delsum=1;
			return;
		}
		if(p<=mid)putid(lc,p,id,l,mid);
		else putid(rc,p,id,mid+1,r);
		pushup(x);
	}
	int findid(int x,const int p,int l=1,int r=(N<<1))
	{
		if(!x)return 0;
		if(l==r)return tr[x].id;
		if(p<=mid)return findid(lc,p,l,mid);
		else return findid(rc,p,mid+1,r);
	}
	int kth(int &x,const int k,int l=1,int r=(N<<1))
	{
		if(l==r)return l;
		pushdown(x,l,r);
		if(mid-tr[lc].sum>=k&&tr[lc].delsum<(mid-l+1))return kth(lc,k,l,mid);
		else return kth(rc,k,mid+1,r);
	}
	void insert(int &x,int p,const int id){p=kth(x,p);putid(x,p,id);}
	void erase(int &x,int p){p=kth(x,p);putid(x,p,-1),modify(x,p,N<<1,1);}
}T;int root[N];
int n,m;
int getid(int x,int y)
{
	if(y==m)
	{
		int k=T.kth(root[n+1],x);
		int id=T.findid(root[n+1],k);
		if(id==0)
		{
			int s=T.querysum(root[n+1],k);
			return (x+s)*m;
		}
		else return id;
	}
	int k=T.kth(root[x],y);
	int id=T.findid(root[x],k);
	if(id==0)
	{
		int s=T.querysum(root[x],k);
		return (x-1)*m+y+s;
	}
	else return id;
}
signed main()
{
	n=in(),m=in();int q=in();
	for(int i=1;i<=n+1;i++)root[i]=i;
	T.cnt=n+1;
	while(q--)
	{
		int x=in(),y=in();
		if(y==m)
		{
			int id=getid(x,y);T.erase(root[n+1],x);
			T.insert(root[n+1],n,id);
			out(id),putchar('\n');
			continue;
		}
		int ida=getid(x,y);T.erase(root[x],y);
		int idb=getid(x,m);T.erase(root[n+1],x);
		T.insert(root[x],m-1,idb),T.insert(root[n+1],n,ida);
		out(ida),putchar('\n');
	}
	return 0;
}
```

让你们看看我之前调试的时候的[代码](https://www.luogu.com.cn/record/206215023)。

-----------------

如有错误或者不清楚，欢迎评论。
