## 前言

本文所有代码全部定义在以下基础上：

```
#include<bits/stdc++.h>
using namespace std;
const int N=1000005;
struct node{
	int val,lc,rc;//lc,rc 分别指左右儿子
}tr[N*24];
#define ls tr[now].lc
#define rs tr[now].rc
int cnt=0;
```

## 可持久化数据结构的定义

可持久化数据结构总是可以保留每一个历史版本，并且支持操作的不可变特性。可持久化线段树又称主席树，是可持久化数据结构的一种。

## 可持久化线段树的应用场景

- [P3834 【模板】可持久化线段树 2](https://www.luogu.com.cn/problem/P3834)

这是个非常经典的可持久化权值线段树入门题——静态区间第 $k$ 小。

给定 $n$ 个整数构成的序列 $a$，将对于指定的闭区间 $[l, r]$ 查询其区间内的第 $k$ 小值。$n\le 2\times 10^5$。

最朴素的办法就是每次对 $[l,r]$ 排序，然后查询第 $k$ 大。这样的复杂度是 $\operatorname{O}(qn\log n)$ 的，不 TLE 才怪。

那我们怎么办呢？要运用可持久化线段树和线段树二分的结合，后面讲例题时我们再处理这个。

## 可持久化线段树的建树及插入

### 结构图解

![](https://cdn.luogu.com.cn/upload/image_hosting/apvysb7a.png)


如你所见，这是一颗非常普通的线段树的结构（初始值全为 $0$，区间求和）。

现在我们进行单点赋值。假如对 $1$ 位置赋值为 $3$，那么正常线段树我们直接做就行。

在可持久化线段树上，我们要保留历史版本。

![](https://cdn.luogu.com.cn/upload/image_hosting/scui0fbs.png)

保留上一个版本，我们直接在修改的地方新开一个节点。

那么如果我们要在最新版本的基础上，再对 $2$ 位置赋值为 $5$ 呢？

那么新建出来，主席树就长这样了。

![](https://cdn.luogu.com.cn/upload/image_hosting/qkggvl9n.png)

那假如说，我要在最新的版本的基础上，将 $8$ 位置赋值为 $6$，又应如何应对？

![](https://cdn.luogu.com.cn/upload/image_hosting/5o7xyt8c.png)

可以看出来，新的节点中，这次更改的子树挂到父节点上去，另外一个子树则是由基础版本的该子树顶上去。

由可持久化线段树每次更改都需要开新的节点，所以需要动态开点。

什么？你说，根节点怎么处理？怎么找到第 $i$ 个版本？没事的，直接开一个数组记录即可。

这就是可持久化线段树的建构原理。这样，我们可以写出代码。


### 代码实现

```
void build(int l,int r,int &now){//左端点 l，右端点 r，当前节点编号 now
/*
&now 意思是在本函数中 now 的值发生变化之后，调用函数的参数也跟着发生改变。
可以这么理解：
假如一开始 build(l,r,lson)（其中 lson 即左儿子但是没有赋值）。
那么动态开点，now 假如变为 2，那么传进来的 lson 也变为 2。
*/
	if(!now)now=++cnt;//没有这个点
	if(l==r){//叶子
		tr[now].val=a[l];
		return;
	}
	int mid=(l+r)>>1;
	build(l,mid,ls);
	build(mid+1,r,rs);
  //pushup(now);
  //这题（P3919）用不着 pushup，如果需要的话可以
}
void update(int &now,int lst,int l,int r,int pos,int val){
//当前节点 now，上一个版本对应节点 lst，左端点 l，右端点 r，修改的位置 pos 和修改的值 val
	now=++cnt;
	tr[now]=tr[lst];//拷贝一份
	if(l==r){
		tr[now].val=val;//直接修改
		return;
	}
	int mid=(l+r)>>1;
	if(pos<=mid)update(ls,tr[lst].lc,l,mid,pos,val);
	else update(rs,tr[lst].rc,mid+1,r,pos,val);
//修改左边或右边，另外一边因为从 lst 复制过来，所以与 lst 相同。
  //pushup(now);
	return;
}
```

## 可持久化线段树的查询

### 过程分析

一般是查询某个历史版本上某个点的值。这一部分非常简单了。

仍然是在线段树上递归，递归到指定位置为止，期间选择左儿子还是右儿子。

### 代码实现

参照代码理解。

```
int query(int &now,int lst,int l,int r,int pos){
//变量名同上文 update
	if(!now)now=++cnt;
	tr[now]=tr[lst];
	if(l==r)return tr[now].val;
	int mid=(l+r)>>1;
	if(pos<=mid)return query(ls,tr[lst].lc,l,mid,pos);
	else return query(rs,tr[lst].rc,mid+1,r,pos);//左还是右？根据 pos 选择。
}
```

## 可持久化线段树的时间复杂度分析

这个非常简单，显然是 $\operatorname{O}(n\log n)$ 的（递归 $\log n$ 层）。

## 可持久化线段树要开多少倍空间？

非常好问题。

我们修改一个节点，需要新建 $\log n$ 个节点。假设询问次数 $q$ 与 $n$ 同阶。

那么我们需要 $4n+q\log n$ 的空间，其中 $4n$ 是线段树本身就需要，$q\log n$ 是最多 $q$ 次修改，每次新建 $\log n$ 个节点。$q$ 和 $n$ 同阶，那么就需要 $(4+\log n)n$ 个节点。

假设 $n$ 和 $q$ 都是 $10^5$，那么大约需要 $21n$ 的空间。像这题，如果 $n=10^6$，那么就需要 $24n$ 的空间。亲测 $24n$ 可过。

实际上，做题时没有（或许吧）出题人会卡你的可持久化线段树空间。所以大家一般都开到 $32n$。



## 可持久化线段树的例题

### P3919 模板 1

上面已经分析过了。只需要额外写出主函数和头文件、变量定义部分即可。

贴一个主函数代码。

```
int n,q,rt[N],tot;//rt 即前面说过的记录根的数组
int main(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
	build(1,n,rt[0]);
	for(int opt,v,l,r;q;q--){
		scanf("%d%d%d",&v,&opt,&l);
		if(opt==1){
			scanf("%d",&r);
			update(rt[++tot],rt[v],1,n,l,r);
		}
		else{
			printf("%d\n",query(rt[++tot],rt[v],1,n,l));
		} 
	}
}
```

### P3834 模板 2

这就是上面我所说的应用场景。回顾一下：

这是个非常经典的可持久化权值线段树入门题——静态区间第 $k$ 小。

给定 $n$ 个整数构成的序列 $a$，将对于指定的闭区间 $[l, r]$ 查询其区间内的第 $k$ 小值。$n\le 2\times 10^5$。

#### 形态 1：区间起点为 1

不妨考虑 $[1,r]$ 怎么做。我们对原数组排序并离散化，建权值线段树。每次到 $i$，就在位置 $i$ 上加 $1$。

![](https://cdn.luogu.com.cn/upload/image_hosting/exslpgi3.png)

那么先插入 $1$。得到区间 $[1,1]$。

![](https://cdn.luogu.com.cn/upload/image_hosting/63pybdw0.png)

接着插入 $2$。得到 $[1,2]$。

![](https://cdn.luogu.com.cn/upload/image_hosting/sfvaz6e9.png)

如果插入 $3$ 和 $4$ 呢？（区间：$[1,4]$）

![](https://cdn.luogu.com.cn/upload/image_hosting/m1yderb3.png)


那么我们要查询区间第 $k$ 大，直接线段树二分（判断左儿子大小是否大于 $k$ 即可）。

#### 形态 2：区间起点不为 1

那么问题来到 $[l,r]$。

设当前线段树上区间 $[a,b]$。事实上，只需要分别考虑第 $l-1$ 和第 $r$ 版本上，左儿子的大小 $siz$，再判断 $siz_r-siz_{l-1}\ge k$ 是否成立（成立就向左，反之向右）。

原因是我们统计从 $1$ 加到 $r$（或 $l-1$），统计的是一个前缀 $[1,r]$（或 $[1,l-1]$）中值域 $[a,b]$ 的数的个数，相减就是 $[l,r]$ 的。

这样就做完了。

#### 代码实现

```
#include<bits/stdc++.h>
using namespace std;
const int N=200005;
struct node{
	int sum,lc,rc;
}tr[N<<5];
#define ls tr[now].lc
#define rs tr[now].rc
#define lls tr[lst].lc
#define lrs tr[lst].rc
void pushup(int now){
	tr[now].sum=tr[ls].sum+tr[rs].sum;
}
int cnt=0;
void build(int l,int r,int &now){
	now=++cnt;
	if(l==r){
		tr[now].sum=0;
		return;
	}
	int mid=(l+r)>>1;
	build(l,mid,ls);
	build(mid+1,r,rs);
	pushup(now);
}
void update(int &now,int lst,int l,int r,int pos,int val){
	now=++cnt;
	tr[now]=tr[lst];
	tr[now].sum+=val;
	if(l==r){
		return;
	}
	int mid=(l+r)>>1;
	if(pos<=mid)update(ls,tr[lst].lc,l,mid,pos,val);
	else update(rs,tr[lst].rc,mid+1,r,pos,val);
	return;
}
int query(int l,int r,int u,int v,int k){
	int mid=(l+r)>>1,x=(tr[tr[v].lc].sum-tr[tr[u].lc].sum);
	if(l==r)return l;
	if(x>=k)return query(l,mid,tr[u].lc,tr[v].lc,k);
	else return query(mid+1,r,tr[u].rc,tr[v].rc,k-x);
}
int n,q,a[N],b[N],rt[N];
int main(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		b[i]=a[i];
	}
	sort(b+1,b+n+1);
	int len=unique(b+1,b+n+1)-b-1;
	build(1,len,rt[0]);
	for(int i=1;i<=n;i++){
		a[i]=lower_bound(b+1,b+len+1,a[i])-b;
		update(rt[i],rt[i-1],1,len,a[i],1);
	}
	for(int l,r,k;q;q--){
		scanf("%d%d%d",&l,&r,&k);
		printf("%d\n",b[query(1,len,rt[l-1],rt[r],k)]);
	}
}
```
