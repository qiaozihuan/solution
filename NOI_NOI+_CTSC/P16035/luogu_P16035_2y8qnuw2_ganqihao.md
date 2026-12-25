### 观前提醒

一个喜欢用链存图的人居然从来不会链式前向星，因此本题解的存图方式如下：

```cpp
int l[N],ne[N],head[N],tail[N],idx;
void con(int u,int v){
    idx++;
    l[idx]=v;
    if(head[u]) ne[tail[u]]=idx;
    else head[u]=idx;
    tail[u]=idx;
}
```

### 树形结构更新

考虑暴力做，每次遍历当前点的所有子节点，把所有子节点的信息更新到当前节点上。

问题很明显，权值的合并很容易，但是树形结构的更新需要遍历子节点的子节点。要使暴力做法挂掉，可以造一棵用一条链连着一朵菊花的树。

![](https://cdn.luogu.com.cn/upload/image_hosting/jeri9etz.webp)

每次合并倒数第二层的节点，可以发现更新树形结构都需要遍历所有底层节点。

这就是本做法的来源，寻找一个可以快速删除节点的数据结构。

用链存图好玩呐，得玩。

发现链表可以实现直接把一条链拼接到另一条链后面，而不需要访问链上内容。

由于每个节点最多只会被删除一次，并更新其父亲。所以总共的链转移次数不超过树边，复杂度得证。

```cpp
int i=head[u];
head[u]=tail[u]=0;
for(;i;i=ne[i]){
    int v=l[i];
    if(!head[v]) continue;
    if(!head[u]) head[u]=head[v];
    else ne[tail[u]]=head[v];
    tail[u]=tail[v];
}
```

询问的 $d_i$ 都比较简单，直接遍历子节点并统计更新即可。

### 深度更新

每次删除一个节点，以该节点为根的子树上的非根节点的深度都会减一。考虑到题目不会询问不存在的节点，因此修改那些节点的深度不会影响到答案。

显然可以把树用 DFS 序维护。

令 $dfn_u$ 为 DFS 过程中第一次访问到节点 $u$ 的次序，那么整棵子树的节点编号都会落在 $[dfn_u,dfn_u+sz_u-1]$ 内。

```cpp
int son[N],dfn[N],dfncnt,sz[N],dep[N];
void dfs(int u){
    dfncnt++;
    dfn[u]=dfncnt;
    sz[u]=1;
    for(int i=head[u];i;i=ne[i]){
        int v=l[i];
        dep[v]=dep[u]+1;
        dfs(v);
        sz[u]+=sz[v];
        son[u]++;
    }
}//这段代码顺手维护了一点东西，无伤大雅，son[u]是操作一输出的的子文件夹数量，dep[u]是操作二输出的访问次数。
```

现在要把整颗子树除了根节点都减一，即使 dfn 数组中 $[dfn_u+1,dfn_u+sz_u-1]$ 的位置的权值都减一。

若要使数组 $A$ 在区间 $[l,r]$ 内的所有元素减一，只需修改其差分数组 $B$。具体的，令 $B_l \gets B_l-1$，并令 $B_{r+1} \gets B_{r+1}+1$。此后，$A_i$ 的值可以通过差分数组的前缀和求得，即 $A_i=\displaystyle\sum_{j=1}^{i}B_j$。

单点修改区间求和，这部分可以参考[树状数组 2](https://www.luogu.com.cn/problem/P3368)。

这版代码维护的是一段区间的点的被减次数，直接修改 $dep$ 的版本我也放了，在后面。

```cpp
int tr[N];

int lowbit(int x){
    return x&-x;
}
void add(int x,int v){
    while(x<=n) tr[x]+=v,x+=lowbit(x);
}
int query(int x){
    int res=0;
    while(x) res+=tr[x],x^=lowbit(x);
    return res;
}
```

```cpp
//操作一
add(dfn[u]+1,-1);
add(dfn[u]+sz[u],1);
//操作二
print(dep[u]+query(dfn[u]))
```

这是直接树状数组维护 $dep$ 的写法

```cpp
int dep[N];
int lowbit(int x){
    return x&-x;
}
void add(int u,int x){
    while(u<=n) dep[u]+=x,u+=lowbit(u);
}
int query(int u){
    int res=0;
    while(u) res+=dep[u],u^=lowbit(u);
    return res;
}

int son[N],dfn[N],dfncnt,sz[N];
void dfs(int u){
    dfncnt++;
    dfn[u]=dfncnt;
    sz[u]=1;
    for(int i=head[u];i;i=ne[i]){
        int v=l[i];
        dep[dfncnt+1]=dep[dfn[u]]+1;//dfncnt=dfn[v]+1
        dfs(v);
        sz[u]+=sz[v];
        son[u]++;
    }
}
```

注意我这里修改了 $dep$ 数组的含义，改为了 $dep_{dfn_u}$。

下面的线性建树参考于 [oi-wiki](https://oi.wiki/ds/fenwick/#thetan-%E5%BB%BA%E6%A0%91)。
理论上是预处理前缀和，由于维护的是差分数组，因此 $dep$ 数组就是它差分数组的前缀和，所以只剩一行了。

```cpp
dfs(1);
for(int i=n;i>=1;i--) dep[i]-=dep[i-lowbit(i)];
```

```cpp
//操作一同上
add(dfn[u]+1,-1);
add(dfn[u]+sz[u],1);
//操作二
print(query(dfn[u]));
```

[AC 记录](https://www.luogu.com.cn/record/305587788)。
人帅常数小，反正跑的比其他三篇题解快。
