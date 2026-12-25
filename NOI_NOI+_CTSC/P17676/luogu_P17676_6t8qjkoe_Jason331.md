极具教育意义的好题，虽然可能因为过于繁琐被骂。

**更棒的线段树操作，尽在本题解中！**

本题解旨在学习 P2572 中[小粉兔的题解](https://www.luogu.com.cn/article/7dnx35wf)，介绍一种好写好调好用并且跑得不慢的线段树写法，这在复杂线段树操作的题目中极为有用。

作为写法好调的例子，作者本人写完本题代码后的调试时间小于十分钟。

### 前置知识

- 带懒标记的线段树
- 初中（小学也可？）几何知识

## 解法

前面的部分就快速讲讲，重点在后面。

我们可以将一个点绕另一个点旋转的过程转换为一个点绕原点旋转，只需要以旋转中心为原点建立坐标系然后算出相对坐标即可。

这里以顺时针旋转 $90$ 度为例：先画个图。

![](https://cdn.luogu.com.cn/upload/image_hosting/o4zajs0z.webp)

非常直观，点 $(x,y)$ 绕原点顺时针旋转 $90$ 度后会到达 $(y,-x)$。

让我们拓展到更一般的情况，点 $(x,y)$ 绕点 $(x',y')$ 顺时针旋转 $90$ 度。

先算出相对坐标 $(x - x',y - y')$，然后套用之前的结论，转到了 $(y - y',x' - x)$，然后转换回来就是答案：$(y + x' - y',x' + y' - x)$。

类似地，可以分析出点 $(x,y)$ 绕点 $(x',y')$ 顺时针旋转 $180$ 度后到达 $(2x' - x,2y' - y)$，点 $(x,y)$ 绕点 $(x',y')$ 顺时针旋转 $270$ 度后到达 $(y' + x' - y,x - x' + y')$。

然后最小矩形覆盖是容易转化的，容易发现最靠左、最靠上、最靠下、最靠右的点限定了矩形的范围，于是我们只需要维护两个坐标的全局最大最小值就行了。

发现旋转事实上是交换两个坐标、某个坐标加一个数、某个坐标取相反数这三个操作的复合。

于是，题意就转化为如下内容：

> 写一个数据结构维护二维平面上的若干个点，以初始给定的编号为下标，支持以下操作：
>
> 1. 某个坐标进行区间加；
> 2. 某个坐标进行区间取相反数；
> 3. 区间交换两个坐标；
> 4. 查询全局某个坐标的最大值、最小值。

容易想到使用线段树维护。

首先，我们使用结构体来存储线段树的一个节点，这既能方便我们进行后续的操作，也在大部分时候比每个信息单开数组跑得快。

```cpp line-numbers
struct seg
{
    int minx,miny,maxx,maxy,xadd,yadd;// 两个加法标记
    bool xf,yf,swp;// 两个取反标记和交换标记

    seg(int a = inf,int b = inf,int c = -inf,int d = -inf,int e = 0,int f = 0,bool g = 0,bool h = 0,bool i = 0)
    : minx(a),miny(b),maxx(c),maxy(d),xadd(e),yadd(f),xf(g),yf(h),swp(i) {}
}
```

然后我们设计下传顺序，我一般将更平凡易于维护的操作放在后面，这样一般能写得更短，**这里使用先交换、后取反、最后加的下传顺序**。

对于多个标记，需要记住，**对先下传的标记操作需要维护对后下传标记的影响，而反之不用**。可以理解为：修改先下传的标记，相当于你跨越了时间线去修改前面的内容，所以要考虑到对后方操作的影响才能保持结果正确，而反之不用。

我们对于每种操作，都写一个打标记的函数，因为取反和加法会分别在两个坐标上进行，所以我使用了宏定义进行简化，不过使用大小为 $2$ 的数组加传下标也是不错的选择。还可以写一个清空标记的函数，push\_down 用。

```cpp line-numbers
struct seg
{
    int minx,miny,maxx,maxy,xadd,yadd;
    bool xf,yf,swp;

    seg(int a = inf,int b = inf,int c = -inf,int d = -inf,int e = 0,int f = 0,bool g = 0,bool h = 0,bool i = 0)
    : minx(a),miny(b),maxx(c),maxy(d),xadd(e),yadd(f),xf(g),yf(h),swp(i) {}
    void clear_tag() {xadd = yadd = xf = yf = swp = 0;}
    void make_swap() {swap(minx,miny),swap(maxx,maxy),swap(xadd,yadd),swap(xf,yf),swp = !swp;}
    // 在宏定义中 a##b 表示直接将 a 和 b 代表的字面量直接拼接起来
    #define flip(p) void flip##p() \
        {p##f = !p##f,swap(min##p,max##p),min##p = -min##p,max##p = -max##p,p##add = -p##add;}
    #define add(p) void add##p(int v) {p##add += v,max##p += v,min##p += v;}
    flip(x) flip(y) add(x) add(y)
}
```

接下来看看怎么实现修改操作，你以为我会每个操作写一个函数处理？那太麻烦了，我们直接在结构体内部实现一个函数 `seg::make(seg tag)`，表示将节点 tag 内部的标记施加到当前节点上。这个函数不仅能用于 push\_down，还能让我们只写一个 modify 函数，不同的操作只需要新建一个空的 seg，将我们需要的标记打上后直接传进去做区间修改就好了。

```cpp line-numbers
struct seg
{
    void make(seg tag)
    {
        if(tag.swp) make_swap();
        if(tag.xf) flipx(); if(tag.yf) flipy();
        addx(tag.xadd),addy(tag.yadd);
    }
};


#define ls (x << 1)
#define rs (x << 1 | 1)

void push_down(int x) {sl[ls].make(sl[x]),sl[rs].make(sl[x]),sl[x].clear_tag();}

void modify(int x,int l,int r,int ml,int mr,seg tag)
{
    if(r < ml || l > mr) return;
    if(ml <= l && r <= mr) return sl[x].make(tag);
    const int mid = (l + r) >> 1;
    push_down(x);
    modify(ls,l,mid,ml,mr,tag),modify(rs,mid + 1,r,ml,mr,tag);
    push_up(x);
}
```

查询操作也是同理，我们只需要写一个将两个节点的信息合并的函数，这个函数不仅能用于 push\_up，还能让我们只写一个 query 函数就能查询到区间内的四个信息。这里直接重载 seg 的加法运算符，非常方便且直观。

然而我写完 query 才想起来这题只需要全局查询，这直接取根节点信息就完事了，并不需要区间查，然后就白写了，不过可以展示一下这种写法的方便性。

```cpp line-numbers
seg operator +(seg a,seg b)
{
    return seg(min(a.minx,b.minx),min(a.miny,b.miny),max(a.maxx,b.maxx),max(a.maxy,b.maxy));
}

#define ls (x << 1)
#define rs (x << 1 | 1)

void push_up(int x) {sl[x] = sl[ls] + sl[rs];}

seg query(int x,int l,int r,int fl,int fr)
{
    if(r < fl || l > fr) return seg();
    if(fl <= l && r <= fr) return sl[x];
    const int mid = (l + r) >> 1;
    push_down(x);
    return query(ls,l,mid,fl,fr) + query(rs,mid + 1,r,fl,fr);
}
```

build 函数是容易的，就不说了。

于是这题我们就愉快的做完了！

什么？你说写挂了需要调试怎么办？结构体存储能够让我们方便的调取节点内部的信息，于是你可以写一个输出信息的调试函数。

```cpp line-numbers
struct seg
{
    void print() 
    {
        printf("max (%d,%d) min (%d,%d) add (%d,%d) filp (%d,%d) swp %d\n",
            maxx,maxy,minx,miny,xadd,yadd,(int)xf,(int)yf,(int)swp);
    }
};
```

:::success[[AC code](https://www.luogu.com.cn/record/302548818)]
声明：此代码并没有进行特别压行，就是我第一次 AC 的代码。

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;

constexpr int N = 200015,SEG = 1 << 19 ^ 15,inf = 1e9;

struct seg
{
    int minx,miny,maxx,maxy,xadd,yadd;
    bool xf,yf,swp;

    seg(int a = inf,int b = inf,int c = -inf,int d = -inf,int e = 0,int f = 0,bool g = 0,bool h = 0,bool i = 0)
    : minx(a),miny(b),maxx(c),maxy(d),xadd(e),yadd(f),xf(g),yf(h),swp(i) {}
    void clear_tag() {xadd = yadd = xf = yf = swp = 0;}
    void make_swap() {swap(minx,miny),swap(maxx,maxy),swap(xadd,yadd),swap(xf,yf),swp = !swp;}
    #define flip(p) void flip##p() \
        {p##f = !p##f,swap(min##p,max##p),min##p = -min##p,max##p = -max##p,p##add = -p##add;}
    #define add(p) void add##p(int v) {p##add += v,max##p += v,min##p += v;}
    flip(x) flip(y) add(x) add(y)

    void make(seg tag)
    {
        if(tag.swp) make_swap();
        if(tag.xf) flipx(); if(tag.yf) flipy();
        addx(tag.xadd),addy(tag.yadd);
    }

    void print() 
    {
        printf("max (%d,%d) min (%d,%d) add (%d,%d) filp (%d,%d) swp %d\n",
            maxx,maxy,minx,miny,xadd,yadd,(int)xf,(int)yf,(int)swp);
    }
};

seg operator +(seg a,seg b)
{
    return seg(min(a.minx,b.minx),min(a.miny,b.miny),max(a.maxx,b.maxx),max(a.maxy,b.maxy));
}

int n,q;
seg sl[SEG];
pair <int,int> nl[N];

#define ls (x << 1)
#define rs (x << 1 | 1)

void push_up(int x) {sl[x] = sl[ls] + sl[rs];}
void push_down(int x) {sl[ls].make(sl[x]),sl[rs].make(sl[x]),sl[x].clear_tag();}

void build(int x,int l,int r)
{
    if(l == r) return sl[x] = seg(nl[l].first,nl[l].second,nl[l].first,nl[l].second),void();
    const int mid = (l + r) >> 1;
    build(ls,l,mid),build(rs,mid + 1,r);
    push_up(x);
    // printf("sl[%d] : ",x),sl[x].print();
}

void modify(int x,int l,int r,int ml,int mr,seg tag)
{
    if(r < ml || l > mr) return;
    if(ml <= l && r <= mr) return sl[x].make(tag);
    const int mid = (l + r) >> 1;
    push_down(x);
    modify(ls,l,mid,ml,mr,tag),modify(rs,mid + 1,r,ml,mr,tag);
    push_up(x);
}

int main()
{
    scanf("%d %d",&n,&q);
    for(int i = 1;i <= n;i++)
        scanf("%d %d",&nl[i].first,&nl[i].second);
    build(1,1,n);
    while(q--)
    {
        int l,r,x,y,a;
        scanf("%d %d %d %d %d",&l,&r,&x,&y,&a);
        if(a == 90) modify(1,1,n,l,r,seg(0,0,0,0,x - y,x + y,0,1,1));
        if(a == 180) modify(1,1,n,l,r,seg(0,0,0,0,2 * x,2 * y,1,1,0));
        if(a == 270) modify(1,1,n,l,r,seg(0,0,0,0,x + y,y - x,1,0,1));
        printf("%lld\n",1ll * (sl[1].maxx - sl[1].minx) * (sl[1].maxy - sl[1].miny));
    }
    return 0;
}
```
:::

### 后记

希望更多 oier 能优雅地掌握线段树这一基础但不简单的数据结构。

另外提一点，可以用矩阵维护，虽然常数会比较大，可能需要卡常。

~~不是感觉实现难度真没紫吧，远不如猪国杀。~~

如有助，勿忘赞。
