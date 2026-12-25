# 可持久化 FHQ Treap

话说为什么没有数组的 FHQ Treap？

那我就来写一篇吧~

~~都来学可持久化平衡树了应该都会普通平衡树了吧。~~

## 前置知识 FHQ Treap 

这里推荐一篇博客园的文章[点这里](https://www.cnblogs.com/PinkRabbit/p/8681951.html)。

**FHQ Treap**（又称**无旋 Treap** 或**范浩强 Treap**）是一种基于 **Treap 思想**但**无需旋转操作**即可实现自平衡的二叉搜索树（BST）。它通过两个核心操作 **Split**（分裂）和 **Merge**（合并）完成所有功能（增删改查），代码简洁且易于理解。

---

**分离**（Split）：指将一颗 Treap 按照中序遍历的顺序，分割成左右两半，满足左右两半的 Treap 的所有值不变。

Split 操作实现：Split 之前要先指定一个值 $k$，表示 Split 出这个 Treap 的中序遍历中的前 $k$ 个数作为第一棵 Split 出的 Treap。

从这个 Treap 的根开始，看它的左子树的大小是否大于等于 $k$，如果是，那么说明右子树和根都在第二棵中，继续递归到左子树中。

如果不是，那么说明左子树和根都在第一棵 Treap 中，继续递归到右子树中，而且 $k$ 要减去左子树的大小加一。

```cpp
void Split(int rt,int k,int&rt1,int&rt2){
    if(!rt) {rt1=rt2=0; return;}
    if(k<=siz[ls[rt]]){
        Split(ls[rt],k,rt1,rt2);
        ls[rt]=rt2;
        up(rt);
        rt2=rt;
    }
    else{
        Split(rs[rt],k-siz[ls[rt]]-1,rt1,rt2);
        rs[rt]=rt1;
        up(rt);
        rt1=rt;
    }
}
```

其中 $rt$ 是根节点，$k$ 是第一颗子树的大小，$rt1$ 和 $rt2$ 是用来返回的值，$up$ 是更新大小的。

`siz[x]=siz[ls[x]]+siz[rs[x]]+1`

让我们画个图来理解一下分裂操作（以下图片均由 Deepseek 生成）。

![](https://cdn.luogu.com.cn/upload/image_hosting/sc519blr.png)

这是原树，左边数字代表 $val$，右边数字代表 $pri$。

让我们从 $val=5$ 分裂。

![](https://cdn.luogu.com.cn/upload/image_hosting/5as11z7v.png)

那如果是 $val=3$ 呢？

![](https://cdn.luogu.com.cn/upload/image_hosting/x59izq08.png)



---

**合并**（Merge）：指将两颗 Treap 合并在一起，按照中序遍历中前 k 个数作为第一颗 Split 出的 Treap。

有两棵 Treap，假设要把第二棵接到第一棵后面，那么应该怎么合并呢？

考虑两个根节点的 $pri$ 值，因为第一棵在第二棵前面，所以要不然 $rt1$（第一棵的根）在 $rt2$（第二棵的根）的左子树，要不然 $rt2$ 在 $rt1$ 的右子树。

但是因为有了 $pri$ 的影响，所以只能 $rt1$ 和 $rt2$ 中 $pri$ 较大的那个作为根。

如果 $rt1$ 为根，那么有 $rt1$ 的右子树和 $rt2$ 合并作为 $rt1$ 的现在的右子树。

如果 $rt2$ 为根，那么有 $rt2$ 的左子树和 $rt1$ 合并作为 $rt2$ 的现在的左子树。

两种情况都递归进子树中即可。

```cpp
int Merge(int rt1,int rt2){
    if(!rt1 || !rt2) return rt1|rt2;
    if(pri[rt1]<pri[rt2]){
        rs[rt1]=Merge(rs[rt1],rt2);
        up(rt1);
        return rt1;
    }
    else{
        ls[rt2]=Merge(rt1,ls[rt2]);
        up(rt2);
        return rt2;
    }
}
```

什么？你说代码没看懂？那还是看图吧！

这是 $rt1$。

![](https://cdn.luogu.com.cn/upload/image_hosting/0stvd32s.png)

这是 $rt2$。

![](https://cdn.luogu.com.cn/upload/image_hosting/py320tjz.png)

合并。

![](https://cdn.luogu.com.cn/upload/image_hosting/qrgeyuk7.png)

是不是一下子豁然开朗了。

---

**查排名**：可以直接判断根节点的值和 $val$。

如果 $val$ 小于根节点，递归进左子树，否则递归进右子树。


```cpp
int Rank(int rt,int v){
    if(!rt) return 0;
    if(v<val[rt]) return Rank(ls[rt],v);
    else return siz[ls[rt]]+Rank(rs[rt],v)+1;
}
```

**注意，这里 Rank 并不能小写**。

---

**插入**：先查询 Rank(val)，然后按照 $rank$ 把整个 Treap Split 成两个，把 $val$ 做成一个新节点， Merge 到里面即可。


```cpp
void insert(int v){
    val[++cnt]=v;
    pri[cnt]=rand();
    siz[cnt]=1;
    int rank=Rank(Root,v);
    int rt1,rt2;
    Split(Root,rank,rt1,rt2);
    Root=Merge(Merge(rt1,cnt),rt2);
}
```

---

**删除**：先查询 Rank(val) ，然后按照 $rank$ 把整个 Treap Split 成三个，删除点，最后 Merge 剩下两个。


```cpp
void erase(int v){
    int rank=Rank(Root,v);
    int rt1,rt2,rt3,tmp;
    Split(Root,rank,rt1,rt2);
    Split(rt1,rank-1,rt3,tmp);
    Root=Merge(rt3,rt2);
}
```

---

**查询第K个值**：把整个TreapSplit成三个，输出需要的值，最后合并起来。


```cpp
int Kth(int k){
    int rt1,rt2,rt3,c;
    Split(Root,k,rt1,rt2);
    Split(rt1,k-1,rt3,c);
    Root=Merge(rt3,Merge(c,rt2));
    return val[c];
}
```

---

**前驱**：$\texttt {Kth(Rank(val-1))}$。

---

**后继**：$\texttt {Kth(Rank(val)+1)}$。

---

## 可持久化

~~讲了这么久的 FHQ Treap，终于开始可持久化了。~~

---

**Q1：为什么要用 FHQ Treap，它有什么优势？**

问题：传统旋转平衡树（AVL/红黑树）在修改时会破坏历史版本。

关键难点：旋转操作会同时修改多个节点的父子关系。

FHQ 的**天然优势**：

**无旋转**：仅通过 Split/Merge 修改局部路径。

**路径隔离**：每次操作只影响从根到目标节点的路径。

**函数式风格**：操作返回新树而不修改原树。

**代码量少**：并没有什么复杂的操作，只需要在 FHQ Treap 的板子上稍作修改即可。

---

**Q2： FHQ Treap 如何实现路径复制？**

核心原则：在 Split/Merge 递归过程中，遇到需要修改的节点就创建副本。


```cpp
void Split(int rt,int k,int &rt1,int &rt2){
    if(!rt){
        rt1=rt2=0;
        return;
    }
    int new_rt=++cnt;
    updata(new_rt,rt);
    if(k<val[rt]){
        rt2=new_rt;
        Split(ls[rt],k,rt1,ls[rt2]);
        up(rt2);
    }
    else{
        rt1=new_rt;
        Split(rs[rt],k,rs[rt1],rt2);
        up(rt1);
    }
}
int Merge(int rt1,int rt2){
    if(!rt1 || !rt2) return rt1|rt2;
    int new_rt=++cnt;
    if(pri[rt1]<pri[rt2]){
        updata(new_rt,rt1);
        rs[new_rt]=Merge(rs[new_rt],rt2);
        up(new_rt);
        return new_rt;
    }
    else{
        updata(new_rt,rt2);
        ls[new_rt]=Merge(rt1,ls[new_rt]);
        up(new_rt);
        return new_rt;
    }
}
```

**注意：分裂有两种操作，分别为大小分裂和按值分裂。我的代码在非可持久化部分是大小分裂，但是在可持久化部分为按值分裂。**

其中 $updata$ 是用来复制节点的。


```cpp
void updata(int a,int b){
    siz[a]=siz[b];
    val[a]=val[b];
    pri[a]=pri[b];
    ls[a]=ls[b];
    rs[a]=rs[b];
}
```


不难发现，它在板子的基础上只是增加了一个新节点，在此之上修改。

---

同理其他操作也略微修改。


```cpp
void insert(int &root,int v){
    int new_rt=++cnt;
    val[cnt]=v;
    pri[cnt]=rand();
    siz[cnt]=1;
    ls[cnt]=rs[cnt]=0;
    if(!root){
        root=cnt;
        return;
    }
    int rt1,rt2;
    Split(root,v,rt1,rt2);
    root=Merge(Merge(rt1,new_rt),rt2);
}
```
插入一个节点我们就新建一个节点插入。

```cpp
void erase(int &root,int v){
    int rt1,rt2,rt3;
    Split(root,v,rt1,rt3);
    Split(rt1,v-1,rt1,rt2);
    if(rt2){
        int new_rt=Merge(ls[rt2],rs[rt2]);
        root=Merge(rt1,Merge(new_rt,rt3));
    }
    else root=Merge(rt1,rt3);
    
}
```

节点删除改动有点大。

```cpp
int pre(int rt,int x){
    if(!rt) return -INF;
    if(val[rt]<x) return max(val[rt],pre(rs[rt],x));
    else return pre(ls[rt],x);
}
```

前驱非常好理解。

```cpp
int nex(int rt,int x){
    if(!rt) return INF;
    if(val[rt]>x) return min(val[rt],nex(ls[rt],x));
    else return nex(rs[rt],x);
}
```

后继同理。

---

# 代码


```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
inline void read(int& a){
    int s=0, w=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if (ch=='-')
            w=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
    {
    s=s*10+ch-'0';
        ch=getchar();
    }
    a=s*w;
}
void write(int x){
    if(x<0)
        putchar('-'),x=-x;
    if(x>9)
        write(x/10);
    putchar(x%10+'0');
    return;
}
const int N=3e7+5;
const int INF=2147483647;
int siz[N],ls[N],rs[N],val[N],pri[N],root[N];
int cnt,n;
void updata(int a,int b){
    siz[a]=siz[b];
    val[a]=val[b];
    pri[a]=pri[b];
    ls[a]=ls[b];
    rs[a]=rs[b];
}
void up(int x){
    if(x){
        siz[x]=siz[ls[x]]+siz[rs[x]]+1;
    }
}
void Split(int rt,int k,int &rt1,int &rt2){
    if(!rt){
        rt1=rt2=0;
        return;
    }
    int new_rt=++cnt;
    updata(new_rt,rt);
    if(k<val[rt]){
        rt2=new_rt;
        Split(ls[rt],k,rt1,ls[rt2]);
        up(rt2);
    }
    else{
        rt1=new_rt;
        Split(rs[rt],k,rs[rt1],rt2);
        up(rt1);
    }
}
int Merge(int rt1,int rt2){
    if(!rt1 || !rt2) return rt1|rt2;
    int new_rt=++cnt;
    if(pri[rt1]<pri[rt2]){
        updata(new_rt,rt1);
        rs[new_rt]=Merge(rs[new_rt],rt2);
        up(new_rt);
        return new_rt;
    }
    else{
        updata(new_rt,rt2);
        ls[new_rt]=Merge(rt1,ls[new_rt]);
        up(new_rt);
        return new_rt;
    }
}
int Rank(int rt,int v){
    if(!rt) return 0;
    if(v<val[rt]) return Rank(ls[rt],v);
    else return siz[ls[rt]]+Rank(rs[rt],v)+1;
}
void insert(int &root,int v){
    int new_rt=++cnt;
    val[cnt]=v;
    pri[cnt]=rand();
    siz[cnt]=1;
    ls[cnt]=rs[cnt]=0;
    if(!root){
        root=cnt;
        return;
    }
    int rt1,rt2;
    Split(root,v,rt1,rt2);
    root=Merge(Merge(rt1,new_rt),rt2);
}
void erase(int &root,int v){
    int rt1,rt2,rt3;
    Split(root,v,rt1,rt3);
    Split(rt1,v-1,rt1,rt2);
    if(rt2){
        int new_rt=Merge(ls[rt2],rs[rt2]);
        root=Merge(rt1,Merge(new_rt,rt3));
    }
    else root=Merge(rt1,rt3);
    
}
int Kth(int rt, int k) {
    if(k<=siz[ls[rt]]) return Kth(ls[rt],k);
    else if(k==siz[ls[rt]]+1) return val[rt];
    else return Kth(rs[rt],k-siz[ls[rt]]-1);
}
int pre(int rt,int x){
    if(!rt) return -INF;
    if(val[rt]<x) return max(val[rt],pre(rs[rt],x));
    else return pre(ls[rt],x);
}
int nex(int rt,int x){
    if(!rt) return INF;
    if(val[rt]>x) return min(val[rt],nex(ls[rt],x));
    else return nex(rs[rt],x);
}
signed main(){
    read(n);
    root[0]=0;
    for(int i=1;i<=n;i++){
        int v,opt,x;
        read(v),read(opt),read(x);
        root[i]=root[v];
        if(opt==1) insert(root[i],x);
        if(opt==2) erase(root[i],x);
        if(opt==3) write(Rank(root[i],x-1)+1),printf("\n");
        if(opt==4) write(Kth(root[i],x)),printf("\n");
        if(opt==5) write(pre(root[i],x)),printf("\n");
        if(opt==6) write(nex(root[i],x)),printf("\n");
    }
    return 0;
}
```

这个代码是真的短。甚至不到 150 行。

---

# 复杂度

## 时间复杂度

**1. 树高期望证明**

核心定理：含 $n$ 个节点的 FHQ Treap 期望高度 $H  \leq 3\log_2 n$，且常数较小。

证明要点：

节点进入树的位置由 key（BST）决定。

在路径上的概率 = $1/(depth+1)$ (由 priority 堆性质）。

应用 Janson 不等式得期望高度上界。

2. 可持久化空间证明
单次操作空间：$E[\text {新节点数}] = E[\text {路径长度}] = E[H] = O(\log n)$。

m 次操作空间：$O(n + m \log n)$。

3. 实践中的常数因子。


|操作|平均复制节点数|实际常数因子|
|:-:|:-:|:-:|
|插入|1.5 $\log n$|2-3|
|删除|2.0 $\log n$|3-4|
|查询|0|0|



|操作|FHQ Treap|红黑树|	AVL|	Splay|
|:-:|:-:|:-:|:-:|:-:|
|插入|$O(\log n)$|$O(\log n)$|$O(log n)$|$O(\log n)$|
|删除|$O(\log n)$|$O(\log n)$|$O(log n)$|$O(\log n)$|
|查询|$O(\log n)$|$O(\log n)$|$O(log n)$|$O(\log n)$|
|分裂|$O(\log n)$|不支持|不支持|不支持|
|合并|$O(\log n)$|$O(n)$|$O(n)$|$O(n)$|

## 空间复杂度

可持久化 FHQ：$O(n + m \log n)$。

n：初始节点数。

m：操作次数。

$\log n$：每次操作创建的新节点数（路径复制）。

> **内存警告**：可持久化 FHQ Treap 每次操作创建$O(\log n)$新节点。
> 
> **建议数组大小**：$N = 3 \times 10^7$，如果是 $2 \times 10^7$ 则会 WA 一个点。
