[P11127 [ROIR 2024] 二叉树的遍历 (Day 2)](https://www.luogu.com.cn/problem/P11127)

---

### 题目大意
每个节点都有一个值，决定了其子树内不同的遍历方式。初始时所有点默认为前序遍历。接下来若干次操作，要么修改一段连续编号的点的遍历方式，要么查询某个点在当前遍历方式中的位置。

### 解题思路
题目所求的也就是有多少个点在它之前被遍历。

首先回顾三种遍历方式：

- 前序遍历：父亲节点在前，然后是左儿子，最后是右儿子；
- 中序遍历：左儿子在前，然后是父亲节点，最后是右儿子；
- 后序遍历：左儿子在前，然后是右儿子，最后是父亲节点。

不难发现，左儿子是一定在右儿子之前被遍历到的。也就是说，左子树对右子树的贡献是一定的。这部分可以进行预处理。

接下来是与每个点值有关的情况。现在假设节点 $y$ 对节点 $x$ 有贡献，分为以下两种情况讨论：

1.  $y$ 在 $x$ 的子树内；
2.  $x$ 在 $y$ 的子树内。

首先看情况 $1$。记节点 $x$ 的值为 $op_x$，则 $y$ 对 $x$ 有贡献又分为以下两种情况：

1. $op_x=-1$；
2. $op_x=0$ 且 $y$ 在 $x$ 的右子树内。

显然 $op_x=1$ 时 $y$ 对 $x$ 一定没有贡献。

可以发现，在这种情况中，$x$ 的子树的总贡献只取决于 $op_x$ 的值，$x$ 子树的大小和 $x$ 右子树的大小。显然这部分是很好计算和预处理的，无需动态维护。

接下来看情况 $2$。其实与情况 $1$ 类似，记 $y$节点的值为 $op_y$，则 $y$ 对 $x$ 有贡献分为以下两种情况。

1. $op_y=1$；
2. $op_y=0$ 且 $x$ 在 $y$ 的右子树内。
   
显然 $op_y=-1$ 时 $y$ 对 $x$ 一定没有贡献。

但是这种情况又与上一种情况略有不同。节点 $x$ 可以拥有很多祖先，而祖先的值可能在随时变化。因此这一部分是不好计算的，需要进行动态维护的。

先总结一下节点 $y$ 对节点 $x$ 有贡献的几种情况：

- $y$ 在 $x$ 的子树内，贡献根据 $op_x$ 决定；
- 存在节点 $z$ 使得节点 $y$ 在其左子树内，而 $x$ 在其右子树内；
- $y$ 是 $x$ 的祖先，贡献根据 $op_y$ 决定。

其中前两种贡献可以预处理得到，最后一种贡献要进行动态维护。由于 $op_y=0$ 和 $op_y=-1$ 的贡献不一样，我们拆成两部分进行维护。

接下来考虑对最后一种贡献的维护方式。看见区间修改可能会想到线段树或者树链剖分，但是由于节点的编号在一棵给定的树上不一定是连续的，所以这种数据结构并不能很方便地维护题目所给定的操作。因此考虑**按节点编号分块**。

我们对块也进行分类讨论：整块与散块。

先说整块。根据上面的分析，对于每个块我们需要知道这些信息：块 $B$ 内有多少节点是 $x$ 的祖先，以及节点 $x$ 在块 $B$ 内多少节点的右子树上。我们分别记作 $anc_{B,x}$ 和 $rt_{B,x}$。这两个值可以通过预处理快速求得。

接下来是对散块的处理。由于散块内节点的值不统一，无法用预处理快速计算。因此定义 $f(x)$ 表示所有散块对节点 $x$ 的贡献，动态维护 $f(x)$。

### 实现方法
首先是预处理部分。对树做一次遍历即可求得 dfs 序，子树大小及第二类贡献（存在节点 $z$ 使得节点 $y$ 在其左子树内，而 $x$ 在其右子树内）。在得到 dfs 序后，就可以很方便地使用差分求出前面所说的 $anc_{B,x}$ 和 $rt_{B,x}$。

最重要的是如何动态维护 $f(x)$。当有节点的值发生变化时，我们应当对应地更新 $f(x)$。记旧的值为 $op_1$，新的值为 $op_2$，则：

- 若 $op_1=-1$，移除其对子树的贡献；
- 若 $op_1=0$，移除其对右子树的贡献；
- 若 $op_2=-1$，增加其对子树的贡献；
- 若 $op_2=0$，增加其对右子树的贡献。

这相当于在 dfs 序上的区间加减操作。由于修改为 $O(n\sqrt n)$，而查询为 $O(n)$，于是可以采用**分块差分**进行维护。这样可以将总的复杂度做到 $O(n\sqrt n)$。

::::info[分块差分是什么]
首先回顾普通的差分。如果我们要对区间 $[l,r]$ 内的所有元素加上某个值，并不需要暴力修改，而是可以直接在差分数组 $diff$ 上进行操作，将 $diff_l$ 加上修改的值，$diff_{r+1}$减掉修改的值，最后对 $diff$ 做前缀和就可以得到完整的数组。这样将 $O(n)$ 的修改变为了 $O(1)$。

  但是普通的差分存在一个缺点，那就是每一次的查询都需要对 $diff$ 做一次前缀和，是 $O(n)$ 的。在这道题目当中，很明显我们需要反复查询，因此不能直接使用普通的差分。而分块差分就是在多次查询的情况下对普通差分的优化。

  我们对差分数组 $diff$ 进行分块，同时用另一个数组 $fsum$ 记录每一个块内 $diff$ 的总和。每次修改 $diff$ 的时候同步修改 $fsum$，这样每一次只需要对整块的 $fsum$ 和散块的 $diff$ 做前缀和即可。单词查询复杂度为 $O(\sqrt n)$。
::::

### 代码实现
::::success[code]
```cpp
#include<bits/stdc++.h>

using namespace std;
const int N=1e5+5;
const int BLOCK=320;
int n,Q;
int l[N],r[N];
int sz[N],base[N];
//base代表不随op变化而变化的贡献
int dfn[N],cnt;
int B;
int anc[BLOCK][N],rt[BLOCK][N];
//anc[i][j]记录块i内有多少j的祖先
//rt[i][j]记录j在块i内多少节点的右子树上
int diff[N];//先用于求anc与rt，后用来作f的差分数组
//其中f(x)代表所有散块对x的贡献
int fsum[BLOCK];//分块差分，记录diff每个块的和
int tag[BLOCK];
int op[N];
bool tp[BLOCK];//散块或整块

int id(int u) {
    return (u+B-1)/B;
}

int st(int u) {
    return (u-1)*B+1;
}

int ed(int u) {
    return min(u*B,n);
}

void dfs(int u,int cur) {
    sz[u]=1;
    dfn[u]=++cnt;
    base[u]=cur;
    if(l[u]!=0) {
        dfs(l[u],cur);
        sz[u]+=sz[l[u]];
        cur+=sz[l[u]];
    }
    if(r[u]!=0) {
        dfs(r[u],cur);
        sz[u]+=sz[r[u]];
    }
    return ;
}

void add(int L,int R,int x) {//分块差分
    diff[L]+=x;
    fsum[id(L)]+=x;
    diff[R+1]-=x;
    fsum[id(R+1)]-=x;
    return ;
}

void update(int u,int ope,int x) {
    if(ope==-1) {//先序遍历，影响左右子树
        int L=dfn[u]+1;
        int R=dfn[u]+sz[u]-1;
        if(L<=R) add(L,R,x); 
    }
    if(ope==0) {//中序遍历，只影响右子树
        if(r[u]==0) return ;
        int L=dfn[r[u]];
        int R=dfn[r[u]]+sz[r[u]]-1;
        add(L,R,x);
    }
    return ;
}

int query(int pos) {
    int res=0;
    int bp=id(pos);
    for(int i=1;i<bp;i++) {
        res+=fsum[i];
    }
    for(int i=st(bp);i<=pos;i++) {
        res+=diff[i];
    }
    return res;
}

void solve() {
    cin>>n>>Q;
    B=sqrt(n);//块长
    for(int i=1;i<=n;i++) {
        cin>>l[i]>>r[i];
    }
    dfs(1,0);
    for(int b=1;b<=id(n);b++) {//求anc
        for(int i=st(b);i<=ed(b);i++) {
            diff[dfn[i]]++;
            diff[dfn[i]+sz[i]]--;
        }
        for(int i=1;i<=n;i++) {
            diff[i]+=diff[i-1];
        }
        for(int i=1;i<=n;i++) {
            anc[b][i]=diff[dfn[i]];
            if(st(b)<=i&&i<=ed(b)) anc[b][i]--;
        }
        for(int i=1;i<=n+1;i++) {
            diff[i]=0;
        }
    }
    for(int b=1;b<=id(n);b++) {//求rt
        for(int i=st(b);i<=ed(b);i++) {
            if(r[i]==0) continue;
            diff[dfn[r[i]]]++;
            diff[dfn[r[i]]+sz[r[i]]]--;
        }
        for(int i=1;i<=n;i++) {
            diff[i]+=diff[i-1];
        }
        for(int i=1;i<=n;i++) {
            rt[b][i]=diff[dfn[i]];
        }
        for(int i=1;i<=n+1;i++) {
            diff[i]=0;
        }
    }
    memset(tag,-1,sizeof tag);
    memset(op,-1,sizeof op);
    memset(tp,true,sizeof tp);
    while(Q--) {
        int ope;
        cin>>ope;
        if(ope==1) {
            int l,r,x;
            cin>>l>>r>>x;
            if(id(l)==id(r)) {//非整块修改
                int idx=id(l);
                if(tp[idx]) {//本来是整块
                    for(int i=st(idx);i<=ed(idx);i++){
                        op[i]=tag[idx];
                        update(i,op[i],1);
                    }
                    tp[idx]=false;
                }
                for(int i=l;i<=r;i++) {
                    update(i,op[i],-1);
                    op[i]=x;
                    update(i,op[i],1);
                }
            }
            else {//整块
                int bl=id(l),br=id(r);
                if(tp[bl]) {
                    for(int i=st(bl);i<=ed(bl);i++) {
                        op[i]=tag[bl];
                        update(i,op[i],1);
                    }
                    tp[bl]=false;
                }
                for(int i=l;i<=ed((bl));i++) {
                    update(i,op[i],-1);
                    op[i]=x;
                    update(i,op[i],1);
                }
                if(tp[br]) {
                    for(int i=st(br);i<=ed(br);i++) {
                        op[i]=tag[br];
                        update(i,op[i],1);
                    }
                    tp[br]=false;
                }
                for(int i=st(br);i<=r;i++) {
                    update(i,op[i],-1);
                    op[i]=x;
                    update(i,op[i],1);
                }
                for(int i=bl+1;i<=br-1;i++) {
                    if(!tp[i]) {
                        for(int j=st(i);j<=ed(i);j++) {
                            update(j,op[j],-1);
                            op[j]=x;
                        }
                        tp[i]=true;
                    }
                    tag[i]=x;
                }
            }
        }
        else {
            int x;
            cin>>x;
            int ans=1+base[x];//基本的答案
            int operation;
            if(tp[id(x)]) operation=tag[id(x)];
            else operation=op[x];
            if(operation==0&&l[x]!=0) {
                ans+=sz[l[x]];
            }
            else if(operation==1) {
                ans+=sz[x]-1;
            }
            for(int i=1;i<=id(n);i++) {
                if(tp[i]) {
                    if(tag[i]==-1) ans+=anc[i][x];
                    if(tag[i]==0) ans+=rt[i][x];
                }
            }
            ans+=query(dfn[x]);
            cout<<ans<<'\n';
        }
    }
    return ;
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    solve();
    return 0;
}
```
::::
