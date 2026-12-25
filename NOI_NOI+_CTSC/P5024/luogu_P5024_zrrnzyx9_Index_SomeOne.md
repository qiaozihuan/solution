## 形式化题意
给定一个有 $n$ 个点的数，进行 $m$ 次查询，每次查询再要求固定两点是否被选的最小权点覆盖。\
点覆盖：对于任意一天边，满足连接的两点中至少有一个点被选。
## 思路
### 朴素 dp
如果不考虑 $m$ 个要求，本题存在一个朴素的树形 dp，$dp_{i,0/1}$ 表示在 $i$ 的子树内是否取点 $i$ 的最小值，可以得到 dp 的转移方程
$$
dp_{i,0}=\sum_{u\in son_i}dp_{u,1}
$$
$$
dp_{i,1}=val_i+\sum_{u\in son_i}\min(dp_{u,0},dp_{u,1})
$$
其中 $val_i$ 是点 $i$ 的权值，$son_i$ 是点 $i$ 的子节点的集合。再考虑如何控制一个点是否被选，我们可以将一定被选的点的权值修改为 $-\infty$，一定不被选的点的权值修改为 $+\infty$，这样就可以使点按照要求进行选择。注意在得到的结果的基础上，还要再加上修改为 $-\infty$ 的点所损失的值，即 $val_u+\infty$。不可能的情况是只有被一条边连接的两个点同时被要求不选，直接特判即可。我们可以直接在查询时修改点权，在进行一次 dp，总复杂度为 $O(nm)$。
### 动态 dp
动态 dp 的思路是用矩阵来描述 dp 的转移操作，从而达到只修改较少的点来加速 dp 的目的。常用的思路就是将树分割成链，矩阵描述链中的递推关系。将连接同一条链中的点的边称作实边，连接链与链的点称作虚边。设点 $i$ 的实儿子为 $v$，$son_i$ 为点 $i$ 虚儿子的集合，可以得到点 $i$ 与实儿子 $v$ 的递推矩阵

$$
\begin{bmatrix}
dp_{i,0}\\
dp_{i,1}
\end{bmatrix}
=
\begin{bmatrix}+\infty&\sum_{u\in soni}dp_{u,1}\\
val_i+\sum_{u\in son_i}\min(dp_{u,0},dp_{u,1})&val_i+\sum_{u\in son_i}\min(dp_{u,0},dp_{u,1})\end{bmatrix}\times\begin{bmatrix}dp_{v,0}\\
dp_{v,1}
\end{bmatrix}
$$

这里对矩阵乘法 $AB=C$ 的定义进行了修改

$$
C_{i,j}=\min_{k=1}^n(A_{i,k}+B_{k,j})
$$

也就是将加法换成了 $\min$ 运算，乘法换成了加法，这样就可以使上面的方程成立。可以发现这个矩阵只与虚儿子和自身的值有关，我们只需要维护链上矩阵的积就可以了。这里有多种数据结构可以选用，以 lct 为例。
### lct
lct 是一种用来解决动态树问题的数据结构，将树选择性的拆成链，用 splay 来维护每一条链。要注意区分原树和由 splay 组成的辅助数。
#### access
在原树中将一个点到根的路径设置为一条链。这个操作会更改点的虚实关系，所以在更改虚实边的时候，需要更新父节点的矩阵。这是这一部分代码
```cpp
void access(int x){
    for(int s=0;x;s=x,x=tree[x].f){
        splay(x);
        tree[x].v.b+=min(tree[tree[x].s[1]].sum.c,tree[tree[x].s[1]].sum.d)-min(tree[s].sum.c,tree[s].sum.d);
        tree[x].v.c+=min(min(tree[tree[x].s[1]].sum.a,tree[tree[x].s[1]].sum.b),min(tree[tree[x].s[1]].sum.c,tree[tree[x].s[1]].sum.d))-min(min(tree[s].sum.a,tree[s].sum.b),min(tree[s].sum.c,tree[s].sum.d));
        tree[x].v.d+=min(min(tree[tree[x].s[1]].sum.a,tree[tree[x].s[1]].sum.b),min(tree[tree[x].s[1]].sum.c,tree[tree[x].s[1]].sum.d))-min(min(tree[s].sum.a,tree[s].sum.b),min(tree[s].sum.c,tree[s].sum.d));
        tree[x].s[1]=s,pushup(x);
    }
    return;
}
```
其中 `tree[x].s` 是儿子，`tree[x].v` 是这一节点维护的矩阵， `tree[x].sum` 是这一节点维护的矩阵积。\
\
而其他部分更改很少，可以参考[模板](https://www.luogu.com.cn/problem/P3690)\
\
对于每一次更改点权，可以用 access 函数让目标节点与根在同一条链上，再用 splay 让目标节点成为辅助树的根，这样就可以直接修改目标节点的矩阵，而不对其他节点造成影响。
```cpp
void revise(int x,int v){
    access(x),splay(x);
    tree[x].v.c+=v-val[x],tree[x].v.d+=v-val[x],val[x]=v;
    pushup(x);
    return;
}
```
在得到结果后，也可以使用这个函数将点权还原。\
\
lct 单次访问复杂度为 $O(\log n)$，有 $m$ 次访问，所以总复杂度为 $O(m\log n)$。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 100000
#define inf 214748364800000
using namespace std;
struct Matrix{int a,b,c,d;};
Matrix operator*(Matrix const &x,Matrix const &y){
    Matrix z;
    z.a=min(x.a+y.a,x.b+y.c),z.b=min(x.a+y.b,x.b+y.d),z.c=min(x.c+y.a,x.d+y.c),z.d=min(x.c+y.b,x.d+y.d);
    return z;
} //定义矩阵和矩阵乘法
struct Node{
    int s[2],f,size,tag;
    Matrix v,sum;
    Node(){s[1]=s[0]=f=size=tag=0,sum=v={};}
};
int n,m,ux,uy,ua,ub,tmp[N+5],val[N+5],f[N+5][2]={},ans;
Node tree[N+5];
vector<int>edge[N+5];
bool get(int x){return x==tree[tree[x].f].s[1];}
bool isroot(int x){return x!=tree[tree[x].f].s[0]&&x!=tree[tree[x].f].s[1];} //判断这个点是否是这颗splay的根
void pushup(int x){
    tree[x].sum=tree[tree[x].s[0]].sum*tree[x].v*tree[tree[x].s[1]].sum;
    tree[x].size=1+tree[0tree[x].s[0]].size+tree[tree[x].s[1]].size;
    return;
} //更新这个点的数据
void pushdown(int x){ //用于放下标记的函数，在本题没用
    if(!tree[x].tag)return;
    if(tree[x].s[0])tree[tree[x].s[0]].tag^=1;
    if(tree[x].s[1])tree[tree[x].s[1]].tag^=1;
    swap(tree[tree[x].s[0]].s[0],tree[tree[x].s[0]].s[1]);
    swap(tree[tree[x].s[1]].s[0],tree[tree[x].s[1]].s[1]);
    tree[x].tag=0;
    return;
}
void update(int x){
    if(!isroot(x))update(tree[x].f);
    pushdown(x);
    return;
} //同样用于放下标记
void rot(int x){
    int fx=tree[x].f,ffx=tree[fx].f,gx=get(x);
    if(!isroot(fx))tree[ffx].s[get(fx)]=x; //注意这里是!isroot(fx)而不是fx!=0
    if(tree[x].s[gx^1])tree[tree[x].s[gx^1]].f=fx;
    tree[fx].s[gx]=tree[x].s[gx^1],tree[x].s[gx^1]=fx;
    tree[fx].f=x,tree[x].f=ffx,pushup(fx),pushup(x);
    return;
} //旋转操作
void splay(int x){
    update(x);
    for(int f=tree[x].f;f=tree[x].f,!isroot(x);rot(x)){
        if(!isroot(f))rot(get(f)==get(x)?f:x); //同样注意是!isroot(fx)而不是fx!=0
    }
    return;
} //splay操作
void access(int x){
    for(int s=0;x;s=x,x=tree[x].f){
        splay(x);
        tree[x].v.b+=min(tree[tree[x].s[1]].sum.c,tree[tree[x].s[1]].sum.d)-min(tree[s].sum.c,tree[s].sum.d);
        tree[x].v.c+=min(min(tree[tree[x].s[1]].sum.a,tree[tree[x].s[1]].sum.b),min(tree[tree[x].s[1]].sum.c,tree[tree[x].s[1]].sum.d))-min(min(tree[s].sum.a,tree[s].sum.b),min(tree[s].sum.c,tree[s].sum.d));
        tree[x].v.d+=min(min(tree[tree[x].s[1]].sum.a,tree[tree[x].s[1]].sum.b),min(tree[tree[x].s[1]].sum.c,tree[tree[x].s[1]].sum.d))-min(min(tree[s].sum.a,tree[s].sum.b),min(tree[s].sum.c,tree[s].sum.d));
        //更新矩阵值
        tree[x].s[1]=s,pushup(x);
    }
    return;
} //将目标点与根节点成为一条链
void build(int x){
    tree[x].size=1,f[x][1]=val[x];
    for(int i:edge[x]){
        if(i==tree[x].f)continue;
        tree[i].f=x,build(i);
        f[x][0]+=f[i][1],f[x][1]+=min(f[i][0],f[i][1]);
    }
    tree[x].v={inf,f[x][0],f[x][1],f[x][1]},pushup(x);
    return;
} //设置初值
void revise(int x,int v){
    access(x),splay(x); //旋转到根
    tree[x].v.c+=v-val[x],tree[x].v.d+=v-val[x],val[x]=v; //更新矩阵值
    pushup(x);
    return;
} //修改点权
int read(){
    int f=1,g=0;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-')f=-1;
        ch=getchar();
    }
    while('0'<=ch&&ch<='9'){
        g=g*10+ch-'0';
        ch=getchar();
    }
    return f*g;
}
void print(int x){
    if(x<0){
        putchar('-');
        x*=-1;
    }
    if(x>9)print(x/10);
    putchar(x%10+'0');
    return;
}
main(){
    n=read(),m=read(),read();
    tree[0].sum=tree[0].v={0,inf*10,inf*10,0};
    for(int i=1;i<=n;i++)tmp[i]=val[i]=read();
    for(int i=1;i<n;i++){
        ux=read(),uy=read();
        edge[ux].push_back(uy);
        edge[uy].push_back(ux);
        //邻接矩阵存图
    }
    build(1); //建树
    for(int i=1;i<=m;i++){
        ua=read(),ux=read(),ub=read(),uy=read();
        revise(ua,(ux?-inf:inf)),revise(ub,(uy?-inf:inf));
        access(1),splay(1);
        ans=min(min(tree[1].sum.a,tree[1].sum.b),min(tree[1].sum.c,tree[1].sum.d));
        ans+=(ux+uy)*inf+ux*tmp[ua]+uy*tmp[ub];
        if(ans<=10000000000ll)print(ans); //这里与题解中使用了不同的方法，但也正确
        else print(-1);
        putchar('\n');
        revise(ub,tmp[ub]),revise(ua,tmp[ua]); //注意顺序与修改时相反
    }
    return 0;
}
```
