# 题目大意

给你一个初始长度为 $n$ 的不定长数列 $a$，要求你完成以下操作。

- 给定 $p,x$，在 $a_p$ 后**插入**一个数 $x$。

- 给定 $p$，删除 $a_p$。

- 给定 $l,r,x$，对于每个 $l\le i\le r$，令 $a_i\gets a_i+x$。

- 给定 $l,r$，求出 $\min\limits_{l\le i\le r}a_i$。

- 给定 $l,r$，将 $a_{l\sim r}$ **翻转**。

- 给定 $l,r,x$，将 $a_{l\sim r}$ 轮换 $x$ 次；每次轮换，将 $a_r$ 移至 $a_l$，将 $a_{l\sim r-1}$ 整体向后平移一个位置。**不保证 $x\le r-l+1$**。

其中，$n\le 10^5$。

# 思路分析

前置知识：平衡树。

插入，删除，区间翻转，这些均为平衡树的基本操作。对于这种维护序列的问题，我们普遍使用无旋 Treap 或 Splay。本文使用无旋 Treap。

在每个节点上，我们分别维护这个节点的左儿子，右儿子，本身的权值，子树大小，子树内的最小权值，在原数列中的下标。

实际上，一个数在数列中的下标，即为它的左子树大小加 $1$。所以我们只需要按照原数列中的顺序合并节点即可，不需要维护下标。

插入，删除，区间 $\min$，只需要通过简单的 split 即可实现，我们把重点放在区间加，区间翻转和区间轮换上。

## 区间轮换

对于 $a_{l\sim r}$ 轮换 $x$ 次，如果满足 $x\le r-l+1$，实际上相当于**倒序**把 $a_{r-x+1\sim r}$ 的元素依次插入到队头，即把 $a_{r-x+1\sim r}$ 这一段整体平移到了 $a_{l,r-x}$ 之前。

我们可以先分裂出 $a_{l\sim r}$，再将这一段分成  $a_{l,r-x}$ 和 $a_{r-x+1\sim r}$ ，然后我们再将**后者和前者**合并，注意顺序是颠倒的，因为这两段内部的先后关系不变，但是两段整体发生了变化，所以直接交换后合并即可。

且我们是通过子树大小的方法表示下标，不需要进行额外的操作修改，这样会方便许多，注意特判 $x> r-l+1$ 的情况。



```cpp
if(op[1]=='R'&&op[4]=='O'){
	scanf("%lld %lld %lld",&l,&r,&k);
	k%=(r-l+1);
	if(k==0)continue;
	split(rt,r,x,y),split(x,l-1,z,x);
	int a,b;split(x,r-l+1-k,a,b);
	rt=merge(merge(z,merge(b,a)),y);
}
```

## 区间加

收到线段树的启发，我们同样可以把懒标记搬到平衡树上。

我们额外在每个节点上维护一个 $tag1$，表示整颗子树内部增加了 $tag1$，对于懒标记下传，和线段树类似，分别更新子节点本身的权值，子树内最小值和它的 $tag1$。

对于何时下传懒标记，如果我们要访问一个节点的子节点，就下放这个节点的懒标记，防止子节点的信息未被更新。

```cpp
if(op[1]=='A'){
	scanf("%lld %lld %lld",&l,&r,&k);
	split(rt,r,x,y),split(x,l-1,z,x);
	a[x].tag1+=k,a[x].mn+=k,a[x].v+=k;
	rt=merge(merge(z,x),y);
}
```

## 区间翻转

[其实就是这个](https://www.luogu.com.cn/problem/P3391)。

对一棵平衡树整体翻转，等价于让这个平衡树内的每个节点都交换它的左右儿子。

这样我们也可以使用懒标记维护数列。


```cpp
if(op[1]=='R'&&op[4]=='E'){
	scanf("%lld %lld %lld",&l,&r,&k);
	split(rt,r,x,y),split(x,l-1,z,x);
	a[x].tag2^=1;//同一节点没有必要翻转两次
	rt=merge(merge(z,x),y);
}
```

然后我们就可以愉快的切了这道题啦，时间复杂度 $O(n\log n)$。

# Code


```cpp
#include <iostream>
#include <cstdio>
#include <cstdlib>
#define int long long
#define ls a[p].l
#define rs a[p].r
using namespace std;
const int N=2e5+10,inf=1e15+10;
int n,m,rt,tot;
struct node{
	int l,r,siz,v,mn,dat,tag1,tag2;//tag1 +,tag2 翻转 
}a[N];
int New(int val){//新建节点
	++tot;
	a[tot].l=0,a[tot].r=0;
	a[tot].v=a[tot].mn=val,a[tot].siz=1;
	a[tot].tag1=a[tot].tag2=0;
	a[tot].dat=rand();
	return tot;
}
void up(int p){//更新信息
	a[p].siz=a[ls].siz+a[rs].siz+1;
	a[p].mn=min(min(a[ls].mn,a[rs].mn),a[p].v);
}
void down(int p){//下穿标记
	if(a[p].tag1){//下穿加法标记
		int v=a[p].tag1;
		a[ls].tag1+=v,a[ls].v+=v,a[ls].mn+=v;
		a[rs].tag1+=v,a[rs].v+=v,a[rs].mn+=v;
		a[p].tag1=0;
	}
	if(a[p].tag2){//下传翻转标记
		a[ls].tag2^=1,a[rs].tag2^=1,swap(ls,rs),a[p].tag2=0;
	}
}
void split(int p,int k,int &x,int &y){//分裂
	if(!p)return x=y=0,void();
	down(p);//记得下传
	if(a[ls].siz>=k){
		split(ls,k,x,a[y=p].l);
		up(y);return;//记得更新
	}else{
		split(rs,k-a[ls].siz-1,a[x=p].r,y);
		up(x);return;
	}
	return;
}
int merge(int x,int y){
	if(!x||!y)return x+y;
	if(a[x].dat>a[y].dat){
		down(x),a[x].r=merge(a[x].r,y),up(x);//记得下传和更新
		return x;
	}else{
		down(y),a[y].l=merge(x,a[y].l),up(y);
		return y;
	}
}
signed main(){
	scanf("%lld",&n);
	a[0].mn=a[0].v=inf;//初始化
	for(int i=1,x;i<=n;i++){
		scanf("%lld",&x);
		rt=merge(rt,New(x));
	}
	scanf("%lld",&m);
	while(m--){
		char op[10];
		int l,r,k,x,y,z;
		scanf("%s",op+1);
		if(op[1]=='A'){//区间加
			scanf("%lld %lld %lld",&l,&r,&k);
			split(rt,r,x,y),split(x,l-1,z,x);
			a[x].tag1+=k,a[x].mn+=k,a[x].v+=k;
			rt=merge(merge(z,x),y);
		}
		if(op[1]=='R'&&op[4]=='E'){//区间翻转
			scanf("%lld %lld %lld",&l,&r,&k);
			split(rt,r,x,y),split(x,l-1,z,x);
			a[x].tag2^=1;
			rt=merge(merge(z,x),y);
		}
		if(op[1]=='R'&&op[4]=='O'){//区间轮换
			scanf("%lld %lld %lld",&l,&r,&k);
			k%=(r-l+1);
			if(k==0)continue;
			split(rt,r,x,y),split(x,l-1,z,x);
			int a,b;split(x,r-l+1-k,a,b);
			rt=merge(merge(z,merge(b,a)),y);
		}
		if(op[1]=='I'){//插入
			scanf("%lld %lld",&l,&k);
			split(rt,l,x,y);
			rt=merge(merge(x,New(k)),y);
		}
		if(op[1]=='D'){//删除
			scanf("%lld %lld",&l);
			split(rt,l,x,y),split(x,l-1,x,z);
			rt=merge(x,y);
		}
		if(op[1]=='M'){//查询 min
			scanf("%lld %lld",&l,&r);
			split(rt,r,x,y),split(x,l-1,z,x);
			printf("%lld\n",a[x].mn);
			rt=merge(merge(z,x),y);
		}
	}
	return 0;
}
```

如有错误，请指出。
