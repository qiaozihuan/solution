~~太好了是有一堆水蓝的树链剖分~~

部分采自本人的[另一篇专栏](https://www.luogu.com.cn/article/5fxdcss7)。

### 树链剖分

树链剖分是什么？

你可以理解为就是把一棵树剖开，分割成许多链，它将树反映为序列，使得很多处理线性结构的工具能在树上应用，如线段树。

良好的剖分方法能使这些工具加个 $\log$ 就用在树上，比如**重链剖分**。

### 重链剖分

#### 算法介绍

可以理解为一种 dfs 方法得到的 dfs 序（再剖分成一些向上的链），具体地，对于每个结点，定义它所有孩子里子树大小最大的为它的“重孩子”（有多个取一个，其它的为轻孩子）。dfs 时总遵循第一个搜重孩子的原则。

如图所示，这是对一棵树进行的重链剖分，其中连向重孩子的边（黑边）组成的链被称为重链，而连向轻孩子的边（红边）被称为轻边。

![重剖示意图](https://cdn.luogu.com.cn/upload/image_hosting/vjuruj3z.png)

以最上面的结点为根，则图中序号是一种合法的重剖序。不难发现，每个重链上的所有结点在生成的序列中仍然是挨在一起的。这意味着什么？我们可以对它们进行一些整体操作！

更重要一点的是，可以证明在任意一个结点向根的路径上，重链和轻边条数，均不超过 $\log n$。

#### 正确性证明

考虑一颗满二叉树，此时轻孩子的子树大小和重孩子的是一样的，而这时树高是 $\log n$，且有叶子到根的路径上全是轻边。而当树改变时，由于重剖会优先选择子树大的，所以轻边的数量只会更少。

然后还有一条结论，就是结点到根的路径上，重链的条数不会超过轻边条数加 $1$。试想当每两条重链有一个轻边隔开，如果少一条轻边则就会有两条重链连到一起。

我们定义 $top_x$ 代表结点 $x$ 所在重链的链头（不在重链上则为 $x$，特别地，根结点的链头初始要设为本身），每次都跳到链头，跑的次数不就可以 $n \rightarrow \log$ 了吗？

通常我们对树进行重链剖分可以用两遍 dfs。第一遍可以求出每个结点的深度、子树大小以及重孩子，第二遍则可以先搜重孩子形成重链，记录每个点的链头。第二遍搜索的 dfs 序便是重剖序。

#### 代码实现

```cpp
vector<int>a;
void dfs1(int x){
	deep[x]=deep[fa[x]]+1;
	siz[x]=1;
	for(int u:e[x]){
		if(u==fa[x])continue;
		fa[u]=x;
		dfs1(u);
		siz[x]+=siz[u];
		if(siz[u]>siz[wc[x]])wc[x]=u;//重孩子
	}
}
void dfs2(int x){
	a.push_back(x);//记录重剖序
	if(!wc[x])return;//说明没有子结点了
	top[wc[x]]=top[x];
	dfs2(wc[x]);
	for(int u:e[x]){
		if(u==fa[x]||u==wc[x])continue;
		top[u]=u;
		dfs2(u);
	}
}
dfs1(s);
top[s]=s;
top2(s);
```

#### 经典应用

重链剖分可以用来求 LCA，这种方法比树上倍增的常数要小。

根据上面的方法，求 $\operatorname{LCA}(x,y)$ 经过的路径（即从 $x$ 到 $y$）可以转化为从 $x$ 到 $\operatorname{LCA}(x,y)$ 和从 $y$ 到 $\operatorname{LCA}(x,y)$ 两条路径。所以重剖求 LCA 的时间复杂度也是 $O(\log n)$ 的。而且这只是上界，实际中随机出现的树很难顶到 $\log$ 的级别。

重链剖分求 LCA 的具体步骤如下：

1. 如果 $top_x=top_y$，则 $x$ 和 $y$ 在同一重链上。$\operatorname{LCA}(x,y)$ 即为深度较小者。

2. 否则选择 $x$ 和 $y$ 中链头深度较大的（此处以 $x$ 为例），使 $x \leftarrow f\!a_{top_x}$；

3. 重复操作 1、2。

另一个常用的操作是重链剖分配合线段树，也就是本题的内容。

### 例题讲解

题目传送门：[P3384 【模板】重链剖分/树链剖分](https://www.luogu.com.cn/problem/P3384)

本题要我们实现四种操作，但是实际上只有前两种依赖重链剖分，后两种任意的 dfs 序皆可行。

#### 初始化

我们先通过两遍 dfs 进行剖分，然后建立基于树剖序的线段树：

```cpp
#include<iostream>
#include<vector>
#define p_b push_back
using namespace std;
const int N=1e5+1;
int n,m,r,a[N],ts[N],L[N<<2],R[N<<2];
long long p,s[N<<2],lzy[N<<2];
int fa[N],deep[N],siz[N],wc[N],top[N];
vector<int>e[N],tl;
void dfs1(int x){
    deep[x]=deep[fa[x]]+1;
    siz[x]=1;
    for(int u:e[x]){
        if(u==fa[x])continue;
        fa[u]=x;
        dfs1(u);
        siz[x]+=siz[u];
        if(siz[u]>siz[wc[x]])wc[x]=u;
    }
}
void dfs2(int x){
    ts[x]=tl.size();
    tl.p_b(x);
    if(wc[x]){
        top[wc[x]]=top[x];
        dfs2(wc[x]);
        for(int u:e[x]){
            if(u==fa[x]||u==wc[x])continue;
            top[u]=u;
            dfs2(u);
        }
    }
}
```

建立线段树时，在最底层赋值出一定要将 dfs 序转换成原来的编号。

```cpp
void pushup(int u){
    s[u]=(s[u<<1]+s[u<<1|1])%p;
}
void build(int u,int l,int r){
    L[u]=l,R[u]=r;
    if(l==r)s[u]=a[tl[l]];
    else{
        int mid=(l+r)>>1;
        build(u<<1,l,mid);
        build(u<<1|1,mid+1,r);
        pushup(u);
    }
}
void maketag(int u,long long x){
    (lzy[u]+=x)%=p;
    (s[u]+=x*(R[u]-L[u]+1))%=p;
}
void pushdown(int u){
    if(lzy[u]){
        maketag(u<<1,lzy[u]);
        maketag(u<<1|1,lzy[u]);
        lzy[u]=0;
    }
}
void update(int u,int l,int r,long long x){
    if(l<=L[u]&&R[u]<=r)maketag(u,x);
    else if(L[u]<=r&&l<=R[u]){
        pushdown(u);
        update(u<<1,l,r,x);
        update(u<<1|1,l,r,x);
        pushup(u);
    }
}
long long query(int u,int l,int r){
    if(l<=L[u]&&R[u]<=r)return s[u]%p;
    if(L[u]>r||R[u]<l)return 0;
    pushdown(u);
    return (query(u<<1,l,r)+query(u<<1|1,l,r))%p;
}
```

#### 操作 1

要求给从 $x$ 到 $y$ 的每个结点都增加 $z$，正好是我们上面讲过的 LCA 经过的两条路径。

采用同样的步骤，每经过一条链就用线段树整体增加。最后增加 $top$ 相同的那一段。

```cpp
int x,y,z;
cin>>x>>y>>z;
z%=p;//先 % 为敬（防止溢出）
while(top[x]!=top[y]){
    if(deep[top[x]]<deep[top[y]])swap(x,y);
    update(1,ts[top[x]],ts[x],z);
    x=fa[top[x]];
}
if(deep[x]>deep[y])swap(x,y);
update(1,ts[x],ts[y],z);
```

#### 操作 2

从修改改成了求和。同样使用线段树如法炮制，每经过一条链就让答案加上即可。

```cpp
int x,y;
cin>>x>>y;
long long ans=0;
while(top[x]!=top[y]){
    if(deep[top[x]]<deep[top[y]])swap(x,y);
    (ans+=query(1,ts[top[x]],ts[x]))%=p;
    x=fa[top[x]];
}
if(deep[x]>deep[y])swap(x,y);
cout<<(ans+query(1,ts[x],ts[y]))%p<<'\n';
```

#### 操作 3

这个操作就跟重链无关了。不难发现，dfs 的定义使得在一颗子树内的所有结点 dfs 序的编号总是连续的。因此我们可以直接用线段树增加：区间左界为子树根的 dfs 序编号，右界为左界加上子树大小。

```cpp
int x,z;
cin>>x>>z;
z%=p;
update(1,ts[x],ts[x]+siz[x]-1,z);
```

#### 操作 4

跟操作 3 方法一样。

```cpp
int x;
cin>>x;
cout<<query(1,ts[x],ts[x]+siz[x]-1)%p<<'\n';
```

这样，我们就做完这道蓝色的模板了。~~然后你就会发现还有一堆蓝色的板子等你去刷~~

#### 完整代码

```cpp
#include<iostream>
#include<vector>
#define p_b push_back
using namespace std;
const int N=1e5+1;
int n,m,r,a[N],ts[N],L[N<<2],R[N<<2];
long long p,s[N<<2],lzy[N<<2];
int fa[N],deep[N],siz[N],wc[N],top[N];
vector<int>e[N],tl;
void dfs1(int x){
    deep[x]=deep[fa[x]]+1;
    siz[x]=1;
    for(int u:e[x]){
        if(u==fa[x])continue;
        fa[u]=x;
        dfs1(u);
        siz[x]+=siz[u];
        if(siz[u]>siz[wc[x]])wc[x]=u;
    }
}
void dfs2(int x){
    ts[x]=tl.size();
    tl.p_b(x);
    if(wc[x]){
        top[wc[x]]=top[x];
        dfs2(wc[x]);
        for(int u:e[x]){
            if(u==fa[x]||u==wc[x])continue;
            top[u]=u;
            dfs2(u);
        }
    }
}
void pushup(int u){
    s[u]=(s[u<<1]+s[u<<1|1])%p;
}
void build(int u,int l,int r){
    L[u]=l,R[u]=r;
    if(l==r)s[u]=a[tl[l]];
    else{
        int mid=(l+r)>>1;
        build(u<<1,l,mid);
        build(u<<1|1,mid+1,r);
        pushup(u);
    }
}
void maketag(int u,long long x){
    (lzy[u]+=x)%=p;
    (s[u]+=x*(R[u]-L[u]+1))%=p;
}
void pushdown(int u){
    if(lzy[u]){
        maketag(u<<1,lzy[u]);
        maketag(u<<1|1,lzy[u]);
        lzy[u]=0;
    }
}
void update(int u,int l,int r,long long x){
    if(l<=L[u]&&R[u]<=r)maketag(u,x);
    else if(L[u]<=r&&l<=R[u]){
        pushdown(u);
        update(u<<1,l,r,x);
        update(u<<1|1,l,r,x);
        pushup(u);
    }
}
long long query(int u,int l,int r){
    if(l<=L[u]&&R[u]<=r)return s[u]%p;
    if(L[u]>r||R[u]<l)return 0;
    pushdown(u);
    return (query(u<<1,l,r)+query(u<<1|1,l,r))%p;
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m>>r>>p;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1,u,v;i<n;i++){
        cin>>u>>v;
        e[u].p_b(v),e[v].p_b(u);
    }
    dfs1(r);
    tl.p_b(0);
    top[r]=r;
    dfs2(r);
    build(1,1,n);
    for(short opt;m--;){
        cin>>opt;
        if(opt==1){
            int x,y,z;
            cin>>x>>y>>z;
            z%=p;
            while(top[x]!=top[y]){
                if(deep[top[x]]<deep[top[y]])swap(x,y);
                update(1,ts[top[x]],ts[x],z);
                x=fa[top[x]];
            }
            if(deep[x]>deep[y])swap(x,y);
            update(1,ts[x],ts[y],z);
        }
        else if(opt==2){
            int x,y;
            cin>>x>>y;
            long long ans=0;
            while(top[x]!=top[y]){
                if(deep[top[x]]<deep[top[y]])swap(x,y);
                (ans+=query(1,ts[top[x]],ts[x]))%=p;
                x=fa[top[x]];
            }
            if(deep[x]>deep[y])swap(x,y);
            cout<<(ans+query(1,ts[x],ts[y]))%p<<'\n';
        }
        else if(opt==3){
            int x,z;
            cin>>x>>z;
            z%=p;
            update(1,ts[x],ts[x]+siz[x]-1,z);
        }
        else if(opt==4){
            int x;
            cin>>x;
            cout<<query(1,ts[x],ts[x]+siz[x]-1)%p<<'\n';
        }
    }
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/203587560)。

### 巩固习题

~~其实就是水题啦~~

- [P3833 [SHOI2012] 魔法树](https://www.luogu.com.cn/problem/P3833)

- [P3178 [HAOI2015] 树上操作](https://www.luogu.com.cn/problem/P3178)

- [P2590 [ZJOI2008] 树的统计](https://www.luogu.com.cn/problem/P2590)

- [P3038 [USACO11DEC] Grass Planting G](https://www.luogu.com.cn/problem/P3038)

这题求的是边权，边转点之后其实是一样的。

- [P4116 Qtree3](https://www.luogu.com.cn/problem/P4116)

- [P2146 [NOI2015] 软件包管理器](https://www.luogu.com.cn/problem/P2146)

- [P1505 [国家集训队] 旅游](https://www.luogu.com.cn/problem/P1505)

***

- [P3703 [SDOI2017] 树点涂色](https://www.luogu.com.cn/problem/P3703)

- [P4211 [LNOI2014] LCA](https://www.luogu.com.cn/problem/P4211)

- [P3401 洛谷树](https://www.luogu.com.cn/problem/P3401)
