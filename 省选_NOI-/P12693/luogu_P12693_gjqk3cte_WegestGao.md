# 简化题面

给你一个 $n$ 个节点的树，有 $q$ 次操作。对于 ``0`` 操作，需要对节点为 $x$ 的子树加上一个给定的 $k$ 数值；对于 ``1`` 操作，给定点对组数 $k$，设每组点对为 $u_i,v_i$，先求使两者连通的经过节点最少的路径所包含节点的权值的和，记为 $\operatorname{sum}(i)$，求
$$
result=\sum_{i=1}^{k}\operatorname{sum}(i).
$$

#### 提醒

- 本篇题解的数组美观起见都采用函数的形式记录。例子：如果一个数组是一维数组，名称为 $\texttt{abc}$，那么数组第 $i$ 号元素为 $\operatorname{abc}(i)$。
- 树链剖分、线段树不熟者慎入。如果没有学习过线段树，可以先去看一下[【模板】线段树1](https://www.luogu.com.cn/problem/P3372)（对于本篇题解，线段树知识点你只需要知道它的区间求和、区间查询即可）；如果没有学习过树链剖分，可以先去看一下[【模板】重链剖分/树链剖分](https://www.luogu.com.cn/problem/P3384)。

### 如果有任何问题，欢迎各位大神在评论区内批评指正！

# 思路解析

## 思维方向

这是一道用**树链剖分+线段树**解决的题目。何以见得？

- 本题目要求有多种操作，有经验的老手会发现对于这种给 $q$ 个操作的题目，很多情况下都适用线段树。当然，事实也的确如此。另外，面对此题数据，用更小的时间消耗，得到更庞大的整体答案，也是需要线段树的帮助的。

- 树链剖分是一个很广泛的应用。他最主要的特点是能快速求 LCA 一类及其衍生问题，同时也可以将树形结构转变为线性结构，使得空间简化，相应地时间也就简化。


## 题目讲解

### 前期工作

直接套模板。在建完树以后，我们进行两遍 DFS 进行预处理。第一遍 DFS，深度、父亲的递推式如下：

$$
\operatorname{dep}(u) \gets \operatorname{dep}(f)+1,
\\
\operatorname{fa}(u) \gets f,
$$

其中，$u$ 为该树上任意一点，由基本事实得其必然为该树任意一棵子树的根节点。同时，$v$ 是 $u$ 的子节点，$v$ 需要遍历 $u$ 的所有子节点。对于 $\operatorname{size}(u)$ 而言，除了基本形式外，若没有子节点 $v$ 满足 $\operatorname{fa}(v)=u$（即没有子节点），则对于该 $u$ 的所有任何子节点 $v$，都有 $\operatorname{size}(v)=0$。如下：

$$
\operatorname{size}(u) \gets \sum_{v \in \operatorname{son}(u)} \operatorname{size}(v)+1,
$$

同时，我们还需要得到重儿子。当且仅当 $\operatorname{size}(\operatorname{wc}(u))<\operatorname{size}(v)$ 时，使用以下转换条件：

$$
\operatorname{wc}(u) \gets v.
$$

这样，第一遍 DFS 就处理完了。第二遍 DFS，按照重儿子优先排序的已知 $u$ 可得到的 DFS 序、已知 DFS 序编号可得到树上对应 $u$ 节点的递推式在每次 $tot$ 自加以后如下所示：

$$
\operatorname{dfn}(u) \gets tot, \\
\operatorname{bdfn}(tot) \gets u, 
$$

而对于每个节点 $u$，如果 $v=\operatorname{wc}(u)$，那么

$$
\operatorname{top}(v) \gets \operatorname{top}(u),
$$

反之，只考虑 $u$ 子节点的情况，则有

$$
\operatorname{top}(v) \gets v.
$$

当然，为了方便，我们的代码按照 DFS 的特性，换一种更便捷的方式写：

```cpp
void dfs1(int u,int f){
    fa[u]=f;
    dep[u]=dep[f]+1;
    size[u]=1;//子树根节点是子树一部分，计算大小要带上子树祖宗
    for(int i=0;i<g[u].size();i++){
        int v=g[u][i];
        if(v==f) continue;
        dfs1(v,u);
        size[u]+=size[v];//众子孙，一个也不能少
        if(size[wc[u]]<size[v]) wc[u]=v;//长子要选好
    }
}
void dfs2(int u,int ff){//两个f，足以说明祖宗地位，可见其是每个链的祖宗
    dfn[u]=++tot;
    bdfn[tot]=u;//b，back，将dfs序的序号传回树上节点序号
    top[u]=ff;
    int v=wc[u];
    if(wc[u]!=0) dfs2(v,ff);//大儿子继承家业
    for(int i=0;i<g[u].size();i++){
        v=g[u][i];
        if(v==fa[u]||v==wc[u]) continue;
        dfs2(v,v);
    }
}
```

### 第一问

对于第一个问题，我们这里不多进行赘述。实际上，对于每个子树而言，根据 DFS 的性质就可以知道其 DFS 序一定是连续的。于是，对于子树的集体修改，就可以转换成对于线段树中

$$
\operatorname{dfn}(u),\operatorname{dfn}(u)+1,\operatorname{dfn}(u)+2,\dots,\operatorname{dfn}(u)+\operatorname{size}(u)-1
$$

区间的修改。代码如下：~~（甚至连剖分都没用上）~~

```cpp
void maketag(int u,int l,int r,int k){
    int len=(r-l+1+mod)%mod;//要mod到位
    tree[u]=(tree[u]+len*k+mod)%mod;
    lzytag[u]=(lzytag[u]+k+mod)%mod;
}
void pushup(int u){
    tree[u]=(tree[u*2]+tree[u*2+1]+mod)%mod;
}
void pushdown(int u,int l,int r){
    int mid=(l+r)/2;
    maketag(u*2,l,mid,lzytag[u]);
    maketag(u*2+1,mid+1,r,lzytag[u]);
    lzytag[u]=0;
}
bool InRange(int l,int r,int x,int y){
    if(l>=x&&r<=y) return true;
    else return false;
}
bool OutofRange(int l,int r,int x,int y){
    if(l>y||r<x) return true;
    else return false;
}
void update(int u,int l,int r,int x,int y,int k){
    if(InRange(l,r,x,y))
        maketag(u,l,r,k);
    else if(!OutofRange(l,r,x,y)){
        pushdown(u,l,r);
        int mid=(l+r)/2;
        update(u*2,l,mid,x,y,k);
        update(u*2+1,mid+1,r,x,y,k);
        pushup(u);
    }
}
void addtree(int u,int k){//k指加上的果子数，别搞混了
    update(1,1,n,dfn[u],dfn[u]+size[u]-1,k);
}
```

### 第二问

我们着重介绍第二个问题，现在我们知道了对于这个询问而言的 $k$ 个点对 $x_i,y_i$（遍历 $i$，从 $1$ 到 $k$），显然对于每个点对我们可以通过线段树查询，最后求和，得到

$$
\sum_{i=1}^{k}\operatorname{qry}(\operatorname{dfn}(x_i),\operatorname{dfn}(y_i)).
$$

但是，重要的事情说三遍，这是**错误的！错误的！错误的！**

因为会有**重复**的情况发生。为了解决这个问题，我们需要尝试去掉重复的部分。

怎么去重？从源头出发，将所有的重复部分去掉，保证只留一个部分。

具体地，对于每个点对 $x_i,y_i$，令其通过树链剖分的方式将该部分分成了 $p$ 个链，而 $\operatorname{qry}$ 操作需要做的就是将这些链整合起来。在这个过程中，我们可以进行一定的代码修改。本来，我们能得到的是原来的最顶部元素 $\operatorname{fa}(x)$ 和链中要计入的最底部元素 $x$。但是，我们现在并不是直接处理这两个量，而是将它们存储起来。这里推荐使用 vector 容器与结构体（包含 $l,r$，刚好用来表示一个区间）相结合，代码如下：

```cpp
void addquery(int x,int y){
    while(top[x]!=top[y]){
        if(dep[x]<dep[y]) swap(x,y);
        rec.push_back({dfn[top[x]],dfn[x]});
        x=fa[top[x]];
    }
    if(dep[x]>dep[y]) swap(x,y);
    rec.push_back({dfn[x],dfn[y]});
}
```

随后，我们就得到了一个包含所有询问链区间的数组。为了更好地进行去重操作，我们先对其进行排序。如果 $\operatorname{rec}(i)_l>\operatorname{rec}(i+1)_l$，为了保证 $\operatorname{rec}(i)_l<\operatorname{rec}(i+1)_l$，那么交换两元素（包括 $l,r$）。特殊地，如果 $\operatorname{rec}(i)_l=\operatorname{rec}(i+1)_l$，那么此时若 $\operatorname{rec}(i)_r>\operatorname{rec}(i+1)_r$，则交换两元素（同上）。

尝试对其**去重**。令 $cur$ 为当前累计状态的区间（结构体存储）。对于每个 $\operatorname{rec}(i)_l$，如果有 $\operatorname{rec}(i)_l>cur_r+1$，那说明 $\operatorname{rec}(i)$ 区间与 $cur$ 区间**相离**。那么此时，对于后者，我们就可以不管不顾无忧无虑地（**因为保证**这部分 $cur$ **不会发生重复**）将其添加到一个新的 vector 容器（仍然用结构体存储），这个作为最终需要处理的区间集合，记作 $\operatorname{ans}(j)$。于是，对于该集合（为了表达出来，引用了一个 $j$。实际上，我们在代码中是用 ``push_back()`` 进行操作。$j$ 默认自加），我们有

$$
\operatorname{ans}(j) \gets cur,
$$

同时，对于 $cur$，为了保证 $cur$ 的**时效性**（因为当前的 $cur$ 已经没用了，被存在了 $\operatorname{ans}(j)$ 中），我们也有

$$
cur \gets \operatorname{rec}(i).
$$

但是，如果 $\operatorname{rec}(i)_l \leq cur_r+1$，那说明 $\operatorname{rec}(i)$ 区间与 $cur$ 区间**相交或相邻**。为了确保我们统计的答案不会有漏网之鱼，则需要更新 $cur_r$，就有

$$
cur_r=\max(cur_r,\operatorname{rec}(i)_r).
$$

代码如下：

```cpp
bool cmp(const node &x,const node &y){
    if(x.l!=y.l) return x.l<y.l;
    else return x.r<y.r;
}
void delquery(){
    if(rec.empty()) return ;
    node cur=rec[0];
    for(int i=1;i<rec.size();i++){
        if(rec[i].l>cur.r+1){
            ans.push_back(cur);
            cur=rec[i];
        }
        else cur.r=max(cur.r,rec[i].r);
    }
    ans.push_back(cur);
}
```

于是，我们就得到了最终的不重复的区间集合 $ans$。

最后，定义这个集合的长度为 $L$，我们终于能放心大胆地进行

$$
\sum_{i=1}^{L}\operatorname{qry}(\operatorname{dfn}(x_i),\operatorname{dfn}(y_i))
$$

的操作了！代码如下：

```cpp
int query(int u,int l,int r,int x,int y){
    if(InRange(l,r,x,y)) return tree[u];
    else if(!OutofRange(l,r,x,y)){
        pushdown(u,l,r);
        int mid=(l+r)/2;
        return (query(u*2,l,mid,x,y)+query(u*2+1,mid+1,r,x,y)+mod)%mod;
    }
    else return 0;
}
void qry(){
    summ=0;
    for(int i=0;i<ans.size();i++){
        summ=(summ+query(1,1,n,ans[i].l,ans[i].r)+mod)%mod;
    }
}
```

~~望管理员大大通过！！！（干了我三个小时）~~

## [完整代码点这里](https://www.luogu.com.cn/paste/9jmv5pnn)

~~（马蜂良好，自认为可读性还是不差的）~~

### $\text{Update Records:}$

- $\texttt{20250721}$ 完成题解雏形
- $\texttt{20250722}$ 进一步完善题解说明，使其通俗易懂，增强了可读性、规范性与可理解性。
- $\texttt{20250723}$ 用了更详细的语言。同时更正了一些问题，例如将 $\operatorname{top}(v) \gets \operatorname{top}(v)$ 改正成 $
\operatorname{top}(v) \gets v$。
- $\texttt{20250820}$ 改正了部分下标使用错误或不规范。
