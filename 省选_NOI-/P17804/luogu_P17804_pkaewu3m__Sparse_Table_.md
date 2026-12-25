## 思路

因为每个操作都有一个历史版本参数 $k$，将所有操作按照 $k$ 作为父节点连边，可以建出一棵以 $0$ 为根的操作树。对这棵树进行 DFS，进入一个节点时执行该节点对应的操作，遍历完子树后撤销所有操作。这样每个操作只对其子树内的操作产生影响，等价于在历史版本上的回溯。

为什么进入节点等于执行操作？因为 DFS 是沿着树边进行的，走到节点 $i$ 时，一定是从其父节点 $k$ 走过来的。此时并查集的状态恰好是“$k$ 刚执行完”的状态。而节点 $i$ 的定义就是“在 $k$ 之后执行”，因此直接执行 $i$ 的操作恰好符合时间线逻辑。退出节点 $i$ 时，撤销自执行 $i$ 以来的所有修改，状态便回到了父节点 $k$。

由于需要回溯，并查集不能使用路径压缩，否则回溯时路径上的修改极难还原。因此只能使用按秩合并。使用栈记录所有修改过的变量，在撤销时按逆序还原。

操作 2 和操作 3 要求将某个家族从部落中摘除，常规并查集不支持这一操作。这里我们可以认为一个家族的代表节点就是 $cur[i]$，用它来维护家族 $i$ 的当前代表节点：


- 灭绝时，将 $cur[a]$ 置为 $0$（表示已灭绝），并将原部落根节点的 $size$ 减 $1$。
- 迁移时，为家族 $a$ 新建一个节点 $w$，将其挂到家族 $b$ 所在部落的根节点下，令 $cur[a] = w$，并将原部落的 $size$ 减 $1$，新部落的 $size$ 加 $1$。

这样，家族 $i$ 的“真身”始终通过 $cur[i]$ 访问，原始节点不直接参与后续操作，避免了摘除节点时误伤其他家族。


由于 $m \le 10^6$，递归会导致栈溢出，因此必须使用显式栈进行 DFS。进入节点时，**先压入退出标记，再压入所有子节点**，保证所有子节点处理完毕后才会退出。

## 复杂度

操作树共有 $m$ 个节点，每个节点执行一次操作、撤销一次操作，并查集单次操作时间复杂度为 $O(\log n)$，故总时间复杂度为 $O(m \log n)$，空间复杂度为 $O(n + m)$，可以通过本题。

:::success[AC代码]
```cpp
#include<bits/stdc++.h>
const int maxn=1000005,maxs=2000005,maxe=4000005;
int n,m,us,sp;
int fa[maxs],sz[maxs],cur[maxn],op[maxn],qa[maxn],qb[maxn],ans[maxn],mark[maxn],head[maxn],nxt[maxn],stk[2100005];
int *uloc[maxe],uval[maxe];

// 把变量 u 改为 v，并把状态压入可撤销栈
void setv(int &u,int v){
    uloc[us]=&u,uval[us++]=u;
    u=v;
}

// 把栈回退到 t 操作时的状态 
void undo(int t){
    while(us>t)--us,*uloc[us]=uval[us];
}

// 这里不能路径压缩，不然撤销会炸 
int find(int x){
    while(fa[x]!=x)x=fa[x];
    return x;
}

// 按秩合并 
void merge(int x,int y){
    x=find(x),y=find(y);
    if(x==y)return;
    if(sz[x]>sz[y])std::swap(x,y);
    setv(fa[x],y);
    setv(sz[y],sz[x]+sz[y]);
}

bool chk(int x,int y){
    return find(x)==find(y);
}

// 执行操作 
void apply(int i){
    mark[i]=us;// 记录栈顶 
    int a=qa[i],b=qb[i];
    if(op[i]==1){
        // 操作1：合并家族a，b的部落 
        if(cur[a]&&cur[b])merge(cur[a],cur[b]);
    }else if(op[i]==2){
        // 操作2：家族a灭绝 
        if(cur[a]){// 判断是否已经灭绝，防止重复灭绝 
            int r=find(cur[a]);
            setv(sz[r],sz[r]-1);// 部落人数-1 
            setv(cur[a],0);// 标记灭绝 
        }
    }else if(op[i]==3){
        // 操作3：迁移家族a到家族b所在部落 
        if(cur[a]&&cur[b]&&!chk(cur[a],cur[b])){// 家族a,b均没灭绝且不在同一个部落 
            int ra=find(cur[a]),rb=find(cur[b]),w=n+i;// 新建一个节点给a 
            setv(sz[ra],sz[ra]-1);// 原来的部落人数-1 
            setv(fa[w],rb);// w进入b的部落 
            setv(sz[rb],sz[rb]+1);// b的部落人数+1 
            setv(cur[a],w);// a 的新代表节点为 w
        }
    }else if(op[i]==4){
        // 操作4：询问a,b是否在同一部落
        ans[i]=(cur[a]&&cur[b]&&chk(cur[a],cur[b]))?1:0;
    }else{
        // 操作5：询问a所在部落的家族数量
        ans[i]=cur[a]?sz[find(cur[a])]:0;
    }
}

// 操作树 DFS
void dfs(){
    stk[sp++]=0;// 根节点0 
    while(sp){// 防止RE 
        int u=stk[--sp];
        if(u<=m){
            if(u)apply(u);// 执行操作 
            stk[sp++]=u+m+1;
            for(int c=head[u];c;c=nxt[c])stk[sp++]=c;
        }else if(u-m-1)undo(mark[u-m-1]);// 撤销所有更改 
    }
}

int main(){
    scanf("%d%d",&n,&m);
    // 并查集初始化 
    for(int i=1;i<=n;i++)fa[i]=i,sz[i]=1,cur[i]=i;
    for(int i=1;i<=m;i++){
        int k;
        scanf("%d%d%d",&op[i],&k,&qa[i]);
        if(op[i]<=4&&op[i]!=2)scanf("%d",&qb[i]);
        nxt[i]=head[k],head[k]=i;// 建操作树 
    }
    dfs();
    // 按时间顺序输出所有查询操作的答案
    for(int i=1;i<=m;i++){
        if(op[i]==4)printf("%s\n",ans[i]?"Yes":"No");
        else if(op[i]==5)printf("%d\n",ans[i]);
    }
    return 0;
}
```
:::
