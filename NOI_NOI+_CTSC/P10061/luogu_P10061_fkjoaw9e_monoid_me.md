# [P10061 [SNOI2024] 矩阵](https://www.luogu.com.cn/problem/P10061)

以此篇题解谈两点：

1. 标记永久化与懒标记

2. 代码实现与封装

默认读者从其他题解中知道了本题的十字链表思想。

## 标记永久化与懒标记

懒标记其实是一种“摆烂”的思想，它可以理解为：既然我没办法在正确的复杂度内修改所有，那么我就只修改会对当前访问有影响的点，把修改操作均摊到每次访问的时候。

而标记永久化，是另外一种不同的思想：既然我没法维护原来的数据结构，那么我就维护数据结构**差分/前缀和**的形式，每次查询的时候用已有的信息**重新算出**当前的信息。

如线段树区间加区间求和的标记永久化相当于在说“访问这个节点的子树时默认加上 $len\times tag$”，这可以理解为一种特殊的“差分”。

回到本题，本题的十字链表中使用懒标记是极其困难的，而且具有较大的常数。

但是，我们考虑维护这个结构的差分信息，即维护：

- 当前节点四个邻居与自己权值的差

- 当前节点四个邻居与自己旋转标记的差

就可以较容易地实现。

## 代码实现与封装

相信不少人在看了题解那些冗长的代码就被吓怕了（比如我）。

但其实，只要分析清楚要维护什么，怎么维护，每次修改是在改什么，再加上**使用恰当的封装**，即可写出比较优雅的代码。

首先，十字链表的结构怎么定义？

我个人习惯上使用“类指针结构”维护较复杂的数据结构，所以我这样定义链表：

```cpp
template<typename T>
struct ptr{
	static T data[maxn*maxn];
	int p;
	T* operator->(){return &data[p];}
};

template<typename T>T ptr<T>::data[maxn*maxn];

struct Node{
	struct{
		ll val;
		int d;
		ptr<Node> x;
	}d[4];
};
```

其中，``ptr`` 是一个辅助类，实现了一个指针的抽象。

这样写可以让我们用指针的语法访问静态数组。

``Node`` 结构体中的 ``d`` 数组中，``val`` 是邻居与自己权值的差，``d`` 是邻居与自己旋转标记的差。

接下来，我们发现实现中要大量使用有关方向的信息，此时我们需要定义一个 ``enum`` 或者常量**而不是直接使用 $0/1/2/3$**。

```cpp
const int U=0,R=1,D=2,L=3;
```

然后，我们发现，由于我们这样维护，我们需要额外的变量来存这个节点实际的值（即原数据求前缀和的结果）。

此处很有封装的必要，于是我们实现一个 ``Iter`` 类表示节点的迭代器：

```cpp
struct Iter{
	ll val;
	int d;
	ptr<Node> x;
	Iter operator[](int dir){
		(dir+=d)&=3;
		return {
			val+x->d[dir].val,
			(d+x->d[dir].d)&3,
			x->d[dir].x
		};
	}
	auto& dir(int dir){return x->d[(d+dir)&3];}
};
```

其中 ``operator[]`` 返回四个邻居的迭代器，语法类似于 ``Iter a;a=a[L];``，而 ``dir`` 返回四个方向的 ``d`` 数组的引用，是迭代器修改原数据的接口。

此时，我们发现接下来的实现没有想象中的那么繁杂了，比如“按照坐标找迭代器”的实现 be like：

```cpp
int id(int x,int y){return x*(n+1)+y;}

Iter at(int x,int y){
	Iter it{};
	it.x={id(0,0)};
	rep(_,1,x) it=it[D];
	rep(_,1,y) it=it[R];
	return it;
}
```

然后就是旋转，我们考虑这样的矩形：

![](https://s2.loli.net/2024/12/08/LDVRHExBhGWjiml.jpg)

我们一开始先找到 $a,b,c,d$ 对应的节点，然后每次修改这 $8$ 个节点，使用一次循环完成整个旋转操作。

这样减少了实现的难度，同时可以充分刺激 CPU 并行。

然后我们就开始写...

```cpp
aa.dir(R)={d.val-aa.val,(d.d-aa.d+4+1)&3,d.x};
a.dir(L)={bb.val-a.val,(bb.d-a.d+4+3)&3,bb.x};
```

写到这里你破防了，难道真的要写 $8$ 个这样的语句吗？

我们发现，由于四个点的旋转对称性，我们只需要写 $1$ 条这样的语句，将其封装为宏或者 ``lambda`` 函数，直接调用即可。

``rotate`` 函数的完整实现如下。是不是没有想象的复杂呢？

```cpp
void rotate(pair<int,int> A,pair<int,int> B){
	assert(B.x-A.x==B.y-A.y);
	Iter a=at(A.x,A.y),b=at(B.x,A.y),c=at(B.x,B.y),d=at(A.x,B.y)
	rep(_,1,B.x-A.x+1){
		Iter aa=a[L],bb=b[D],cc=c[R],dd=d[U];

		auto mk1=[&](auto& aa,int R,auto& d){
			aa.dir(R)={d.val-aa.val,(d.d-aa.d+4+1)&3,d.x};
		};
		mk1(aa,R,d),mk1(bb,U,a),mk1(cc,L,b),mk1(dd,D,c);

		auto mk2=[&](auto& a,int L,auto& bb){
			a.dir(L)={bb.val-a.val,(bb.d-a.d+4+3)&3,bb.x};
		};
		mk2(a,L,bb),mk2(b,D,cc),mk2(c,R,dd),mk2(d,U,aa);

		a=a[D],b=b[R],c=c[U],d=d[L];
	}
}
```

``add`` 函数同理。此时我们发现找到 $a,b,c,d$ 四个节点的代码是相同的，因此可以使用宏：

```cpp
#define DEFINE_ITER() Iter a=at(A.x,A.y),b=at(B.x,A.y),c=at(B.x,B.y),d=at(A.x,B.y)
```

这是 ``add`` 函数的实现。由于这部分并不复杂，所以我并没有封装。

```cpp
void add(pair<int,int> A,pair<int,int> B,int val){
	DEFINE_ITER();
	rep(_,1,B.x-A.x+1){
		Iter aa=a[L],cc=c[R];
		aa.dir(R).val+=val,a.dir(L).val-=val;
		cc.dir(L).val+=val,c.dir(R).val-=val;
		a=a[D],c=c[U];
	}
	rep(_,1,B.y-A.y+1){
		Iter bb=b[D],dd=d[U];
		bb.dir(U).val+=val,b.dir(D).val-=val;
		dd.dir(D).val+=val,d.dir(U).val-=val;
		b=b[R],d=d[L];
	}
}
```

[完整代码](https://www.luogu.com.cn/paste/dup80zyg)，代码长度显著低于平均长度，仅 2.5K（不含缺省源）。

说句题外话，不少人有“封装会导致大常数”的错误认知。

实际上，C++ 一直以来的理念就是“零成本抽象”，即“抽象的使用不应该带来额外的运行时开销”。如果你的封装导致了大常数，只能说明你的封装不够好。~~（这也是 stl 函数异常难用的原因）~~

事实上，在 O2 的条件下，``operator->``，``dir`` 这类“小”函数会被直接内联，``lambda`` 会被直接展开，和直接写开没有区别。

这份代码由于“充分刺激 CPU 并行”，截至目前（$2024/12/8$），跑到了[第三优解](https://www.luogu.com.cn/record/193445680)。
