# 前置知识（鲜花）

为什么我们需要广义 SAM？

答案是刻画子串，所谓刻画，就是用一个东西来描述代表另一个东西，比如，在广义 SAM 上我们将子串用 DAG 上的路径与树上的链来代表。对子串的操作就变成了树上，DAG 上操作。

为什么不用 ACAM（AC 自动机）？

SAM 相对 ACAM 有以下优势：

1. 对后缀或者前缀的刻画更为精细，ACAM 上的后缀由失配树刻画，但是并不精细，它只刻画了 **作为前缀出现的后缀** 而意味着你无法求解如两个前缀的最长公共后缀这样的问题。

2. 给满足 endpos 集合相同的后缀划入同一个节点，这使得信息被大大压缩。比如在求解只属于一个串的字串时可以做到 $O(len \sqrt {len})$。

但是由于信息的压缩，在某些 dp 时可能还是需要用到 ACAM。

# 简单回顾 SAM 

$len_x$ 为点 $x$ 代表的最长后缀长度，$fa_x$ 为 $x$ 在 parent 树上的父亲。

已知串 $S$ 的 SAM，如何构造 $S+c$ 的 SAM？

找到一个节点 $u$ 使得 $len_{u} = |S|$。

考虑在 parent 树上 $u$ 的所有祖先包含 $S$ 的所有真后缀。

在这条路径上显然应当是满足所有深度大于 $t$ 的点没有 $c$ 这条出边。

新建一个点 $p$ 使得其 $len_{p} = len_{u} + 1$ 等于说是包括了 $c$。

让所有没有 $c$ 这条出边的点向 $p$ 连一条 $c$ 的边。

到此为止 DAG 的维护就完成了。

接下来考虑维护 parent 树与 endpos。

大力分讨。

1. 假设所有点都向 $p$ 连边，就说明 $c$ 根本就没出现过，那么其所有后缀的 endpos 都是 $len_{p}$ 那么将 $p$ 在 parent 树上的父亲改为根即可。

2. 假设存在点向 $p$ 连边，找到第一个存在向 $c$ 的边的点 $x$，假设其向 $c$ 的边指向 $q$，假若 $len_{x} + 1 = len_{q}$，直接令 $fa_{p} = q$。因为 $p$ 最长只能跳这来。

3. 假若 $len_{x} + 1 \not = len_{q}$ 那就有点麻烦，那么此时需要分裂 $q$，假设你分裂出了新点 $nq$，直接令 $SAM_{nq} = SAM_{q}$，然后手动将 $len_{nq} = len_x + 1$，然后让 $fa_q = nq$，然后让 $fa_p = nq$。但是此时 DAG 的性质又挂了，我们需要把所有 $x$ 的祖先当中原本指向 $q$ 的点全部指向 $nq$。

至此你发现 parent 树和 endpos 全部维护好了。

# 广义 SAM 的构造

考虑新插入字符串时回到根，并在插入字符时特判，假若需要插入的点已经存在，令其为 $u$，上一个插入的点（若此时插入的是第一个点则为根）为 $lst$，分讨：

1. $len_u = len_{lst} + 1$ 所有性质依然满足，什么都不做。

2. 不满足上一条的话则将 $u$ 分裂为两个点，仿照上一个分讨的最后一个情况处理。

复杂度为插入字符串长度之和乘字符集大小。

放一下代码：

```cpp
struct SAM{
    int len,fa;
    int son[26];
}nd[maxn]; 
int tot,lst;
void ins(char c){
    if(nd[lst].son[c-'a']!=0){
        int q=nd[lst].son[c-'a'],v=lst;
        if(nd[q].len==nd[v].len+1){
            lst=q;
            return ;    
        }
        int nq=++tot;
        lst=nq;
        nd[nq]=nd[q];
        nd[nq].len=nd[v].len+1;
        nd[q].fa=nq;
        while(v!=0&&nd[v].son[c-'a']==q) nd[v].son[c-'a']=nq,v=nd[v].fa;
        return ;
    }
    int u=++tot,v=lst;
    nd[u].len=nd[lst].len+1;
    lst=u;
    while(v!=0&&nd[v].son[c-'a']==0) nd[v].son[c-'a']=u,v=nd[v].fa;
    if(v==0){
        nd[u].fa=1;
        return ;
    }else{
        int q=nd[v].son[c-'a'];
        if(nd[v].len+1==nd[q].len){
            nd[u].fa=q;
            return ;
        }else{
            int nq=++tot;
            nd[nq]=nd[q];
            nd[nq].len=nd[v].len+1;
            nd[u].fa=nq;
            nd[q].fa=nq;
            while(v!=0&&nd[v].son[c-'a']==q) nd[v].son[c-'a']=nq,v=nd[v].fa;
            return ;
        }
    }
}
int rt;
void insert(string s){
    lst=rt;
    for(char x:s) ins(x);
}
```
