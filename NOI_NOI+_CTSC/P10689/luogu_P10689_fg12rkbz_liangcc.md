一篇适合 splay 初学者的题解。
## 题意：
维护一个数据结构，要求其支持以下操作：

`ADD x y D` 对区间 $[x,y]$ 的每个元素加上 $D$；  

`REVERSE x y` 对区间 $[x,y]$ 反转；  

`REVOLVE x y T` 把 $[x,y]$ 视为一个环形区间，每个元素向右移动 $T$ 位；  

`INSERT x P` 在第 $x$ 个元素后插入一个值为 $P$ 的元素；  

`DELETE x` 删除第 $x$ 个元素；  

`MIN x y` 查询区间 $[x,y]$ 中的最小值;

## 前置芝士：splay 树
>Splay 树，或 伸展树，是一种平衡二叉查找树，它通过伸展（splay）操作不断将某个节点旋转到根节点，使得整棵树仍然满足二叉查找树的性质，能够在均摊 $O(\log n)$ 时间内完成插入、查找和删除操作，并且保持平衡而不至于退化为链。——OI Wiki

只不过 splay 在维护区间时是以下标为关键字的，也就是说**每一颗子树内的下标是连续的，且中序遍历维护的就是这个区间。**

举个例子：
![](https://cdn.luogu.com.cn/upload/image_hosting/vodpg6cw.png)

### $Section\ 1$ 建树
有 $2$ 种建树方法，一种是遍历插入元素，复杂度 $O(n\log n)$，另一种是递归建树，复杂度 $O(n)$，且可以构造出较为平衡的结构，在这里介绍后者。  

```
struct node{
    int s[2], p, v; //s[]数组储存2个儿子，p存父节点，v存权值
    int size; //子树大小
    void init(int _v, int _p){ //初始化
        s[0] = s[1] = 0;
        v = _v, p = _p;
        size = 1;
    }
}
int root, idx; //root存储根节点，idx为内存分配指针
int build(int l, int r, int p){
    int mid = l + r >> 1;
    int u = ++ idx;
    tr[u].init(w[mid], p);
    if (l < mid) tr[u].s[0] = build(l, mid - 1, u);
    if (r > mid) tr[u].s[1] = build(mid + 1, r, u);
    pushup(u); //上传信息，先可以不管
    return u;
}
//主函数中
w[0] = w[n + 1] = INF;
for (int i = 1; i <= n; i ++ ) scanf("%d", &w[i]);
root = build(0, n + 1, 0);
``` 

![](https://cdn.luogu.com.cn/upload/image_hosting/nrrqe0qa.png)
注意在建树时需要多插入 $2$ 个哨兵 $0$ 号点与 $n+1$ 号点以防越界。

### $Section 2$ 旋转与伸展

旋转操作和 treap 的旋转类似，分为左旋（zag）和右旋（zig），经过多年的沉淀，已经有了一种不需要判断的旋转写法。
```
int get(int x){ //获取x是它父亲的哪个儿子
    return tr[tr[x].p].s[1] == x;
}
void rotate(int x){
    int y = tr[x].p, z = tr[y].p;
    int k = get(x);
    tr[z].s[get(y)] = x, tr[x].p = z;
    tr[y].s[k] = tr[x].s[k ^ 1], tr[tr[x].s[k ^ 1]].p = y;
    tr[x].s[k ^ 1] = y, tr[y].p = x;
    pushup(y), pushup(x);
}
```
伸展操作就是不断旋转把一个节点 $x$ 转到节点 $k$ 的下面，设点 $y$ 为点 $x$ 的父节点，有3种旋转步骤，分别是单旋 x（用于还剩一次旋转就到达位置），双旋 x-x，双旋 y-x，具体如下图：
![](https://cdn.luogu.com.cn/upload/image_hosting/8rp4y9j0.png)
这样只要每次判断  是否在一条链上，如果是就先转 $y$ 再转 $x$，否则转两次 $x$。
```
void splay(int x, int k){
    while (tr[x].p != k){
        int y = tr[x].p, z = tr[y].p;
        if (z != k)
            if (get(x) ^ get(y)) rotate(x);
            else rotate(y);
        rotate(x);
    }
    if (!k) root = x;
}
```
### $Section 3$ 查找操作
查找第 $k$ 个元素在 splay 中的节点编号，类似 treap 中的第 $k$ 小数（不过下标是关键字），根据子树大小递归查找。
```
int get_k(int k){
    int u = root;
    while (u){
        pushdown(u); //注意下传懒标记
        if (tr[tr[u].s[0]].size >= k) u = tr[u].s[0];
        else if (tr[tr[u].s[0]].size + 1 == k) return u;
        else k -= tr[tr[u].s[0]].size + 1, u = tr[u].s[1];
    }
}
```

splay 的基本操作就这些，回到题目。
## 分析
### 1. INSERT，DELETE 操作
转换一下，可以把这这两个操作视为长度为一的区间的插入和删除操作，由于 splay 的区间是由子树维护的，考虑如何提取区间 $(l,r)$ 对应的子树。

由于 splay 子树中下标是连续的，所以当 $r+1$ 为 $l-1$ 的儿子时（必定为右儿子），中序遍历就是：$l-1$ 的左子树，$l-1$，$r+1$ 的左子树，$r+1$，$r+1$的右子树。可以发现 $r+1$ 的左子树即为我们所求的区间。

注意我们加入了两个哨兵，在使用`get_k()`记得把参数加一。
```
if (!strcmp(op, "INSERT")){
    scanf("%d%d", &x, &y);
    int l = get_k(x + 1), r = get_k(x + 2);
    splay(l, 0), splay(r, l);
    int son = ++ idx; //新建节点
    tr[r].s[0] = son; // 指针更新
    tr[son].init(y, r); //初始化
    pushup(r), pushup(l);
}
else if (!strcmp(op, "DELETE")){
    scanf("%d", &x);
    int l = get_k(x), r = get_k(x + 2);
    splay(l, 0), splay(r, l);
    tr[r].s[0] = 0; //左儿子的指针置为空
    pushup(r), pushup(l);
}
```
### 2. ADD 和 REVERSE 操作
我们可以利用线段树的思想，对与每一个节点维护一个 add 和 rev 懒标记，每次在 pushdown 操作中下传，处理区间反转只需要不断交换左右儿子就可以啦。 

修改时先提取区间，再把子树的根修改并打上对应的懒标记即可。

由于先加再反转与先反转再加是等效的，所以不用考虑下传顺序。
```cpp
struct node{
    //基本信息
    int add, rev; 
    void init(int _v, int _p){
        //其他初始化
        add = rev = 0;
    }
} tr[N];
void pushdown(int u){
    auto &t = tr[u], &l = tr[t.s[0]], &r = tr[t.s[1]];
    if (t.add){
        l.v += t.add, r.v += t.add;
        l.minv += t.add, r.minv += t.add;
        l.add += t.add, r.add += t.add, t.add = 0;
    }
    if (t.rev){
        t.rev = 0, l.rev ^= 1, r.rev ^= 1;
        swap(l.s[0], l.s[1]), swap(r.s[0], r.s[1]);
    }
}
//主函数中
if (!strcmp(op, "ADD")){
    scanf("%d%d%d", &x, &y, &z);
    int l = get_k(x), r = get_k(y + 2);
    splay(l, 0), splay(r, l);
    auto &son = tr[tr[r].s[0]];
    son.add += z, son.v += z, son.minv += z;
    pushup(r), pushup(l);
}
else if (!strcmp(op, "REVERSE")){
    scanf("%d%d", &x, &y);
    int l = get_k(x), r = get_k(y + 2);
    splay(l, 0), splay(r, l);
    auto &son = tr[tr[r].s[0]];
    son.rev ^= 1;
    swap(son.s[0], son.s[1]);
    pushup(r), pushup(l);
}
```
### 3. REVOLVE 操作
由于向右移动 $y-x+1$ 次和不移动是一样的，所以可以将移动次数 $z$ 对区间长度取模，操作时，把需要移动到前面去的区间取出并删除，再把它插入到前面去即可，能避免下标问题。
```
if (!strcmp(op, "REVOLVE")){
      scanf("%d%d%d", &x, &y, &z);
      z %= y - x + 1; //去除无效操作
      int l = get_k(y - z + 1), r = get_k(y + 2);
      splay(l, 0), splay(r, l);
      int son = tr[r].s[0];
      tr[r].s[0] = 0; //先删除
      l = get_k(x), r = get_k(x + 1);
      splay(l, 0), splay(r, l);
      tr[r].s[0] = son; //后插入
      tr[tr[r].s[0]].p = r;
      pushup(r), pushup(l);
}
```
### 4. MIN 操作
在每一个节点维护一个值 minv，用于储存以该节点为根的子树的所有节点的最小值。值得注意的是，和线段树左右最小值取 $\min$ 不同，由于 splay 树的形态会发生改变，每个节点维护的子树也会改变，要写成`tr[u].minv = min({tr[u].v, tr[tr[u].s[0]].minv, tr[tr[u].s[1]].minv});`;
  
提取区间并输出其根节点的最小值即可。
```
struct node{
    //基本信息
    int minv; 
    void init(int _v, int _p){
        //其他初始化
        minv = _v;
    }
} tr[N];
if (!strcmp(op, "MIN")){
    scanf("%d%d", &x, &y);
    int l = get_k(x), r = get_k(y + 2);
    splay(l, 0), splay(r, l);
    printf("%d\n", tr[tr[r].s[0]].minv);
}
```
## 代码：
最终代码如下，注意代码的细节处理。 
```
//无压行，宏定义，可放心食用
#include <iostream>
#include <algorithm>
#include <cstring>
using namespace std;
const int N = 200010, INF = 1e9; //注意要开到2e5，1e5个初始元素和1e5个插入元素
int n, m;
int w[N];
struct node{
    int s[2], p, v; //基本信息
    int add, rev;   //pushdown中需要的标记
    int minv, size; //pushup中维护的信息
    void init(int _v, int _p){
        s[0] = s[1] = 0;
        v = minv = _v, p = _p;
        add = rev = 0;
        size = 1;
    }
} tr[N];
int root, idx;
void pushup(int u){
    auto &t = tr[u], l = tr[t.s[0]], r = tr[t.s[1]];
    t.size = (t.s[0] ? l.size : 0) + (t.s[1] ? r.size : 0) + 1;
    t.minv = min({t.v, t.s[0] ? l.minv : INF, t.s[1] ? r.minv : INF});
}
void pushdown(int u){
    auto &t = tr[u], &l = tr[t.s[0]], &r = tr[t.s[1]];
    if (t.add){
        l.v += t.add, r.v += t.add;
        l.minv += t.add, r.minv += t.add;
        l.add += t.add, r.add += t.add, t.add = 0;
    }
    if (t.rev){
        t.rev = 0, l.rev ^= 1, r.rev ^= 1;
        swap(l.s[0], l.s[1]), swap(r.s[0], r.s[1]);
    }
}
int get(int x){
    return tr[tr[x].p].s[1] == x;
}
void rotate(int x){
    int y = tr[x].p, z = tr[y].p;
    int k = get(x);
    tr[z].s[get(y)] = x, tr[x].p = z;
    tr[y].s[k] = tr[x].s[k ^ 1], tr[tr[x].s[k ^ 1]].p = y;
    tr[x].s[k ^ 1] = y, tr[y].p = x;
    pushup(y), pushup(x);
}
void splay(int x, int k){
    while (tr[x].p != k){
        int y = tr[x].p, z = tr[y].p;
        if (z != k)
            if (get(x) ^ get(y)) rotate(x);
            else rotate(y);
        rotate(x);
    }
    if (!k) root = x;
}
int get_k(int k){
    int u = root;
    while (u){
        pushdown(u);
        if (tr[tr[u].s[0]].size >= k) u = tr[u].s[0];
        else if (tr[tr[u].s[0]].size + 1 == k) return u;
        else k -= tr[tr[u].s[0]].size + 1, u = tr[u].s[1];
    }
}
int build(int l, int r, int p){
    int mid = l + r >> 1;
    int u = ++ idx;
    tr[u].init(w[mid], p);
    if (l < mid) tr[u].s[0] = build(l, mid - 1, u);
    if (r > mid) tr[u].s[1] = build(mid + 1, r, u);
    pushup(u);
    return u;
}
int main(){
    scanf("%d", &n);
    w[0] = w[n + 1] = INF; //求min，注意要把哨兵置为无穷大
    for (int i = 1; i <= n; i ++ ) scanf("%d", &w[i]);
    root = build(0, n + 1, 0);
    char op[10];
    scanf("%d", &m);
    while (m -- ){
        int x, y, z;
        scanf("%s", op);
        if (!strcmp(op, "ADD")){
            scanf("%d%d%d", &x, &y, &z);
            int l = get_k(x), r = get_k(y + 2);
            splay(l, 0), splay(r, l);
            auto &son = tr[tr[r].s[0]];
            son.add += z, son.v += z, son.minv += z;
            pushup(r), pushup(l);
        }
        else if (!strcmp(op, "REVERSE")){
            scanf("%d%d", &x, &y);
            int l = get_k(x), r = get_k(y + 2);
            splay(l, 0), splay(r, l);
            auto &son = tr[tr[r].s[0]];
            son.rev ^= 1;
            swap(son.s[0], son.s[1]);
            pushup(r), pushup(l);
        }
        else if (!strcmp(op, "REVOLVE")){
            scanf("%d%d%d", &x, &y, &z);
            z %= y - x + 1;
            int l = get_k(y - z + 1), r = get_k(y + 2); 
            splay(l, 0), splay(r, l);
            int son = tr[r].s[0];
            tr[r].s[0] = 0;
            l = get_k(x), r = get_k(x + 1);
            splay(l, 0), splay(r, l);
            tr[r].s[0] = son;
            tr[tr[r].s[0]].p = r;
            pushup(r), pushup(l);
        }
        else if (!strcmp(op, "INSERT")){
            scanf("%d%d", &x, &y);
            int l = get_k(x + 1), r = get_k(x + 2);
            splay(l, 0), splay(r, l);
            int son = ++ idx;
            tr[r].s[0] = son;
            tr[son].init(y, r);
            pushup(r), pushup(l);
        }
        else if (!strcmp(op, "DELETE")){
            scanf("%d", &x);
            int l = get_k(x), r = get_k(x + 2);
            splay(l, 0), splay(r, l);
            tr[r].s[0] = 0;
            pushup(r), pushup(l);
        }
        else {
            scanf("%d%d", &x, &y);
            int l = get_k(x), r = get_k(y + 2);
            splay(l, 0), splay(r, l);
            printf("%d\n", tr[tr[r].s[0]].minv);
        }
    }
    return 0;
}
```
望审核大大通过$Q\omega Q$
