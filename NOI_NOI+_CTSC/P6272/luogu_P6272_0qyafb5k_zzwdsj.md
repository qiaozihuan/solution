简要题解：出现的数字插入平衡树维护大小关系，每个结点维护有一个区间，左右儿子的区间分别是父节点区间的左右半边。取区间中点作为结点的权值，比较权值即可比较原数的大小关系。插入新数通过构成的数比较，每次旋转暴力重构子树内的区间和权值。

### 思路

单点修改、区间查询最大值，考虑使用线段树维护。发现唯一的问题是怎么比较两个位置的数的大小。

由于每次产生的新数都有前面的数拼接构成，如果我们能快速比较任意两个原本就有的数字的大小，就能比较新数和其他数的大小。

新定义的数大小不好比较，但自然数好比较。能不能考虑把新定义的数之间的比较转换为自然数之间的比较呢？（不懂为什么其他题解都用实数）具体来说，能不能建立一个新定义的数到自然数之间的映射，使得大小关系不变呢？

建立映射的一个很自然的想法就是映射到它的排名，但这样不好插入新数据。方便插入新数据，还能维护排名，想到了什么？平衡树！所有出现的数字插入平衡树，考虑对每个结点维护一个区间 $[L,R]$，把这个区间从中间分成两半（$[L,\lfloor\frac{L+R}{2}\rfloor]$，$[\lfloor\frac{(L+R)}{2}\rfloor+1,R]$）分别作为左右儿子的区间，取区间的中点 $\frac{L+R}{2}$ 作为这个数字映射到的自然数。由于平衡树深度小，区间不需要分太多次，只需要较小的值域就可以完成区间的分配。

考虑怎么动态维护这个区间。插入直接按照定义将每个数以二元组的形式比较，插入完在叶结点，直接把父节点区间切开分配就行了。接着考虑维护平衡的操作，替罪羊树的重构可以直接顺便重构区间，但我不喜欢~~其实是不会~~；FHQ Treap 的合并似乎不太好维护，至少我没想到不提高时间复杂度的做法；只剩旋转了，好像也不好直接维护，我们做一个大胆的决定：直接暴力重构子树内的区间和权值！可以证明至少 Treap 和红黑树这样做的时间复杂度是没有问题的。

### 时间复杂度证明

主要证明两个东西：每次插入旋转次数是 $O(1)$ 的、每次旋转的子树大小是 $O(\log n)$ 的。

#### Treap

设 $I(a,b)$，表示结点 $a$ 是否是结点 $b$ 的祖先，如果是值为 $1$，否则为 $0$。

记 $rk_x$ 为结点 $x$ 的排名，$key_x$ 为 $x$ 的权值。

有一个定理，这里称为祖先引理：$I(a,b)=1\Leftrightarrow a \text{ 在 }key\text{ 在 }a,b\text{ 之间的结点中优先级最大}$，本文讨论的 Treap 默认为大根堆。这里不讨论优先级相同的情况，因为实现里优先级出现相同也会用其他方法比出大小。

证明：

将 Treap 视为按优先级从高到低的顺序依次插入初始为空的 BST。假设 $key_a<key_b$，大于的情况类似。

设优先级最高的结点为 $x$，对于任意 $key$ 值在 $a,b$ 之间的结点 $y$，$y$ 一定会进入 $x$，的子树。否则 $y$ 一定在 $x$ 的某个祖先走向了与 $x$ 不同的分叉。设这个祖先为 $k$，则 $key_k$ 在 $key_x$ 和 $key_y$ 之间，所以 $key_k$ 在 $key_a$ 和 $key_b$ 之间。$k$ 是 $x$ 的祖先，优先级比 $x$ 高，这与 $x$ 是最高的矛盾。

- 必要性：如果 $a$ 的优先级不是最高的，设最高的为 $c$。$a,b$ 会分别进入 $c$ 的左右子树，与 $a$ 是 $c$ 的祖先矛盾。
- 充分性：$c$ 进入 $a$ 的子树，即 $a$ 是 $c$ 的祖先。

由于优先级独立分配 $key$ 在 $a,b$ 中的结点优先级最高的概率都是相等的，所以 $E[I(a,b)]=P(I(a,b))=\frac{1}{\left|rk_a-rk_b\right|+1}$。

于是我们可以写出结点 $x$ 深度的期望 $E[dep_x]=\sum_{i=1}^n \frac{1}{\left|rk_x-rk_i\right|+1}-1=\sum_{i=1}^n \frac{1}{\left|rk_x-i\right|+1}-1=H_{rk_i}+H_{n-rk_i+1}-2$（深度从 $0$ 开始），其中 $H_i$ 表示调和级数，即 $H_i=\sum_{j=1}^i\frac{1}{j}$。

定义结点 $x$ 的左脊柱为它先往左走，再一直往右走形成的路径；右脊柱为它先往右走，再一直往左走形成的路径。

##### 旋转次数是 $O(1)$ 的：

每次旋转 $x$ 的父节点将 $x$ 向上调整会让 $x$ 的左脊柱或右脊柱长度 $+1$（图 1），所以 $x$ 向上调整的旋转次数等于左右脊柱长度之和。

![图1加载不出来](https://cdn.luogu.com.cn/upload/image_hosting/w3wan7st.png)\
图 1

于是只需要计算左右脊柱期望和就行了。先定义一个外结点。沿着排名为 $i$ 的结点的左脊柱走，如果某个要走的位置没有了结点，在那个位置放置一个虚拟结点，这个结点就是外节点 $i$。特别的，外节点 $n+1$ 定义为在排名为 $n$ 的结点的右儿子处放置的虚拟结点。（图 2）![图2加载不出来](https://cdn.luogu.com.cn/uploadyouyu_hosting/9ig3obsf.png)\
图 2

记第 $i$ 个外节点为 $v_i$。容易发现，排名为 $i$ 的结点的左脊柱长度等于 $dep_{v_{rk_x}}-dep_x-1$，右脊柱长度等于 $dep_{v_{rk_x+1}}-dep_x-1$。现在只需要计算外节点的深度期望了，我们可以把外节点 $i$ 看成一个 $key$ 排名为 $i$，优先级无穷小的结点插入 Treap。直接套用祖先引理，由于外节点 $i$ 不可能成为优先级最大的结点，$E[I(a,v_i)]=P(I(a,v_i))=\frac{1}{\left|rk_a-i\right|}$，注意此时新加了一个结点，原排名在 $i$ 及以后的结点排名都会 $+1$。

不难推出 $E[dep_{v_x}]=\sum_{i=1}^{x-1}\frac{1}{x-i}+1+\sum_{i=x+1}^{n}\frac{1}{i-x}-1=H_{x-1}+H_{n-x+1}$。（深度从 $0$ 开始）

最后就可以计算结点 $x$ 的左右脊柱期望长度和了 $E[dep_{v_{rk_x}}]-E[dep_x]-1+E[dep_{v_{rk_x+1}}]-E[dep_x]-1=2-\frac{1}{rk_x}-\frac{1}{n-rk_x+1}\le2$，于是每个结点的期望旋转次数 $\le 2$。

##### 每次旋转的子树大小是 $O(\log n)$ 的：

根据祖先引理直接计算节点 $x$ 的子树大小，记为 $size_x$。

$E[size_x]=\sum_{i=1}^{n}\frac{1}{\left|rk_i-rk_x\right|}=H_{rk_i}+H_{n-rk_i+1}-2\le2H_n$ 也就是 $O(\log n)$。发现计算出的 $size$ 期望与 $dep$ 期望相同，其实很好理解，每个节点会对它所以祖先的 $size$ 产生 $1$ 的贡献，深度多大就产生多少贡献，所以 $size$ 的期望自然就等于 $dep$ 的期望。

#### 红黑树

这里只证明右倾红黑树（等价于 2-3 树）。

既然等价于 2-3 树，那直接分析 2-3 树。

##### 旋转次数是 $O(1)$ 的：

设势能函数 $\Phi$ 为树中 3 结点的数量。考虑一次插入，如果没有产生分裂，那么就是把一个 2 结点变成了 3 结点，摊还代价为 $1$；如果分裂了，设分裂次数为 $k$，分裂到最顶上产生的贡献为 $\delta$，$\delta=1$（分裂停止于一个 2 结点）或 $0$（分裂到了根结点），摊还代价为 $k+(-k+\delta)=\delta\le1$。

综上，由于势能非负，得到的均摊时间复杂度 $O(1)$ 是实际代价的上界，所以实际旋转次数为 $O(1)$。2-3 树的一次分裂对于右倾红黑树的常数次旋转，所以右倾红黑树实际旋转次数为 $O(1)$。

##### 每次旋转的子树大小是 $O(\log n)$ 的：

这一部分暂时不会证，以后再补。

### 代码

放一个 AA 树的代码：

:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
template<class T,int N>
class AA
{
    int rt,tot;
    struct node
    {
        int v;int x,y,lc,rc,lv;
        node(){}
        node(int mid,T p,T q):v(mid),x(p),y(q),lc(0),rc(0),lv(1){}
    }a[N+5];
    inline void update(int x,int l,int r)
    {
        if(!x)return;
        a[x].v=(l+r>>1);
        update(a[x].lc,l,(l+r>>1)),update(a[x].rc,(l+r>>1),r);
    }
    inline void split(int &x,int l,int r)
    {
        int t=a[x].rc;
        if(!x||a[x].lv!=a[a[t].rc].lv)return;
        a[x].rc=a[t].lc,a[t].lc=x;
        a[t].lv++;
        update(x=t,l,r);
    }
    inline void skew(int &x,int l,int r)
    {
        int t=a[x].lc;
        if(!x||a[x].lv!=a[a[t].lc].lv)return;
        a[x].lc=a[t].rc,a[t].rc=x;
        update(x=t,l,r);
    }
    int _insert(T p,T q,int &x,int l,int r)
    {
        if(!x)return a[x=++tot]={(l+r>>1),p,q},x;
        int ret{};
        if(p==a[x].x&&q==a[x].y)return x;
        else if(v(p)<v(a[x].x)||(p==a[x].x&&v(q)<v(a[x].y)))ret=_insert(p,q,a[x].lc,l,(l+r>>1));
        else ret=_insert(p,q,a[x].rc,(l+r>>1),r);
        skew(x,l,r),split(x,l,r);
        return ret;
    }
    public:int v(int x){return x?a[x].v:-1;}
    int insert(T x,T y){return _insert(x,y,rt,0,INT_MAX/2);}
};
AA<int,500000>t;
int n,q,l,r,x,a[100005];
char op;
#define mid (l+r>>1)
template<class T,int N>
class tree
{
    int v[N*3];
    int merge(int x,int y) 
    {
        if(a[x]==a[y])return min(x,y);
        return (t.v(a[x])>t.v(a[y])?x:y);
    }
    public:void update(int x,int l=1,int r=N,int rt=1)
    {
        if(x<l||r<x)return;
        if(l==r)return v[rt]=l,void();
        update(x,l,mid,rt<<1),update(x,mid+1,r,rt<<1|1);
        v[rt]=merge(v[rt<<1],v[rt<<1|1]);
    }
    int query(int x,int y,int l=1,int r=N,int rt=1)
    {
        if(y<l||r<x)return 0;
        if(x<=l&&r<=y)return v[rt];
        return merge(query(x,y,l,mid,rt<<1),query(x,y,mid+1,r,rt<<1|1));
    }
};
#undef mid
tree<int,500000>tr;
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie();
    t.insert(0,0);
    cin>>n>>q;
    fill(a+1,a+n+1,1);
    for(int i=1;i<=n;i++)tr.update(i);
    while(q--&&cin>>op>>l>>r)
        if(op=='C')
        {
            cin>>x;
            a[x]=t.insert(a[l],a[r]),tr.update(x);
        }
        else cout<<tr.query(l,r)<<'\n';
    return 0;
}
```
:::
