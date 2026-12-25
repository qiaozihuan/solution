码风清晰的 splay！

~~在写这道题的时候遇到了极其神秘的玄学 bug，调了几个小时才过。~~

看到题目里有翻转区间，是典型的 splay 操作，所以本题解使用 splay 进行维护。


---

### Part 1：节点信息以及 pushup 和 pushdown
splay 的每个节点除维护儿子、父亲、子树大小外，还要维护当前点所代表的元素的值 $val$，当前点所代表区间的最小值 $minval$，区间加标记 $add$ 和区间翻转标记 $rev$。

下传翻转标记时要注意，如果一个节点有翻转标记，那这个节点的左右儿子一定得是已经交换过的，否则在进行 revolve 操作的时候可能来不及下传，造成错误。所以 pushdown 时给两个儿子附上标记的同时，要把儿子的儿子进行交换。
```
struct Splay{
    int s[2],p,size;
    LL val,min_val,add;
    bool rev;
    void init(int _v,int _p){
        val=min_val=_v;
        p=_p,size=1;
    }
}tr[N];
int root,idx;

void pushup(int u){
    auto &lson=tr[tr[u].s[0]],&rson=tr[tr[u].s[1]];
    tr[u].size=lson.size+1+rson.size;
    tr[u].min_val=tr[u].val;
    if(tr[u].s[0]) tr[u].min_val=min(tr[u].min_val,lson.min_val);
    if(tr[u].s[1]) tr[u].min_val=min(tr[u].min_val,rson.min_val);
}

void pushdown(int u){
    auto &lson=tr[tr[u].s[0]],&rson=tr[tr[u].s[1]];
    if(tr[u].rev){
        if(tr[u].s[0]) swap(lson.s[0],lson.s[1]),lson.rev^=1;
        if(tr[u].s[1]) swap(rson.s[0],rson.s[1]),rson.rev^=1;
        tr[u].rev=0;
    }
    if(tr[u].add){
        LL &v=tr[u].add;
        if(tr[u].s[0]) lson.val+=v,lson.min_val+=v,lson.add+=v;
        if(tr[u].s[1]) rson.val+=v,rson.min_val+=v,rson.add+=v;
        v=0;
    }
}
```

---

### Part 2：建树
在数组的开头和结尾分别加上一个值为无穷大的元素，作为哨兵。建树的时候每次取当前区间的中间元素作为父节点，再把左半边作为左儿子，右半边作为右儿子，分别递归。

这样可以把一一插入元素的 $O(n \log n)$ 的时间复杂度缩减到 $O(n)$。
```
void build(int &u,int p,int l,int r){
    if(l>r) return;
    u=++idx;
    int mid=l+r>>1;
    tr[u].init(a[mid],p);
    build(tr[u].s[0],u,l,mid-1);
    build(tr[u].s[1],u,mid+1,r);
    pushup(u);
}
```
```
scanf("%d",&n);
for(int i=1; i<=n; i++) scanf("%lld",&a[i]);
a[0]=a[n+1]=1e18; //两侧加哨兵
build(root,0,0,n+1);
```

---
### Part 3：rotate 和 splay 操作
splay 的模板操作。这里的 rotate 使用的是简化版，不需要分情况讨论左旋还是右旋。
```
void rotate(int x){
    int y=tr[x].p,z=tr[y].p;
    int k=(tr[y].s[1]==x);
    tr[z].s[tr[z].s[1]==y]=x,tr[x].p=z;
    tr[y].s[k]=tr[x].s[k^1],tr[tr[x].s[k^1]].p=y;
    tr[x].s[k^1]=y,tr[y].p=x;
    pushup(y),pushup(x);
}

void splay(int x,int k){ //把x转到k下面
    while(tr[x].p!=k){
        int y=tr[x].p,z=tr[y].p;
        if(z!=k)
            if((tr[y].s[1]==x)^(tr[z].s[1]==y)) rotate(x);
            else rotate(y);
        rotate(x);
    }
    if(!k) root=x;
}
```

---

### Part 4：区间加与区间翻转操作
注意提取 $[x,y]$ 区间时，应该把 $x-1$ 转到根，再把 $y+1$ 转到根下面，但由于一开始加入了哨兵，实际要找的是第 $x$ 个点和第 $y+2$ 个点。
```
int get_k(int k){ //找到编号为k的数在树中的下标
    int u=root;
    while(u){
        pushdown(u);
        int lsize=tr[tr[u].s[0]].size;
        if(lsize>=k) u=tr[u].s[0];
        else if(lsize==k-1) return u;
        else k-=lsize+1,u=tr[u].s[1];
    }
    return -1;
}

void modify_add(int x,int y,int d){
    int l=get_k(x),r=get_k(y+2);
    splay(l,0),splay(r,l);
    auto &T=tr[tr[r].s[0]];
    T.val+=d,T.min_val+=d,T.add+=d;
}

void modify_reverse(int x,int y){
    int l=get_k(x),r=get_k(y+2);
    splay(l,0),splay(r,l);
    tr[tr[r].s[0]].rev^=1;
    swap(tr[tr[r].s[0]].s[0],tr[tr[r].s[0]].s[1]);
}
```

---
### Part 5：区间旋转操作
这是本题最难也最核心的操作。注意到，将 $[x,y]$ 旋转 $y-x+1$ 的倍数次是无意义的，所以先让 $T$ 对 $y-x+1$ 取模。接下来，我们相当于让 $[x,y-T]$ 和 $[y-T+1,y]$ 交换。找到前一个区间把他删除，再加到后一个区间的后面即可。具体看代码。
```
void modify_revolve(int x,int y,int d){
    d%=y-x+1;
    if(!d) return;
    int l=get_k(x),r=get_k(y-d+2); //对应区间[x,y-d]
    splay(l,0),splay(r,l);
    pushdown(root),pushdown(r);
    int tmp=tr[r].s[0];
    tr[r].s[0]=0; //删除这个区间
    pushup(r),pushup(root);
    
    l=get_k(x+d),r=get_k(x+d+1); //找到删除后当前数列的第x+d个位置，对应删前的y位置
    splay(l,0),splay(r,l);
    pushdown(root),pushdown(r);
    tr[r].s[0]=tmp,tr[tmp].p=r; //把删掉的区间接在后面
    pushup(r),pushup(root);
}
```

---
### Part 6：插入和删除操作
splay 的基本操作。
```
void ins(int x,int d){
    int l=get_k(x+1),r=get_k(x+2);
    splay(l,0),splay(r,l);
    tr[r].s[0]=++idx;
    tr[tr[r].s[0]].init(d,r);
    pushup(r),pushup(root);
}

void del(int x){
    int l=get_k(x),r=get_k(x+2);
    splay(l,0),splay(r,l);
    tr[r].s[0]=0;
    pushup(r),pushup(root);
}
```

---
### Part 7：查询区间最值
只需把这个区间提取出来，其 $minval$ 就是答案。
```
LL query(int x,int y){
    int l=get_k(x),r=get_k(y+2);
    splay(l,0),splay(r,l);
    pushdown(root),pushdown(r);
    return tr[tr[r].s[0]].min_val;
}
```

---

### Part 8：完整代码
这样整道题就结束啦！总时间复杂度 $O(n \log n)$。最后附上完整代码~


```
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N=2e5+5;

int n,m;
LL a[N];
struct Splay{
    int s[2],p,size;
    LL val,min_val,add;
    bool rev;
    void init(int _v,int _p){
        val=min_val=_v;
        p=_p,size=1;
    }
}tr[N];
int root,idx;

void pushup(int u){
    auto &lson=tr[tr[u].s[0]],&rson=tr[tr[u].s[1]];
    tr[u].size=lson.size+1+rson.size;
    tr[u].min_val=tr[u].val;
    if(tr[u].s[0]) tr[u].min_val=min(tr[u].min_val,lson.min_val);
    if(tr[u].s[1]) tr[u].min_val=min(tr[u].min_val,rson.min_val);
}

void pushdown(int u){
    auto &lson=tr[tr[u].s[0]],&rson=tr[tr[u].s[1]];
    if(tr[u].rev){
        if(tr[u].s[0]) swap(lson.s[0],lson.s[1]),lson.rev^=1;
        if(tr[u].s[1]) swap(rson.s[0],rson.s[1]),rson.rev^=1;
        tr[u].rev=0;
    }
    if(tr[u].add){
        LL &v=tr[u].add;
        if(tr[u].s[0]) lson.val+=v,lson.min_val+=v,lson.add+=v;
        if(tr[u].s[1]) rson.val+=v,rson.min_val+=v,rson.add+=v;
        v=0;
    }
}

void rotate(int x){
    int y=tr[x].p,z=tr[y].p;
    int k=(tr[y].s[1]==x);
    tr[z].s[tr[z].s[1]==y]=x,tr[x].p=z;
    tr[y].s[k]=tr[x].s[k^1],tr[tr[x].s[k^1]].p=y;
    tr[x].s[k^1]=y,tr[y].p=x;
    pushup(y),pushup(x);
}

void splay(int x,int k){
    while(tr[x].p!=k){
        int y=tr[x].p,z=tr[y].p;
        if(z!=k)
            if((tr[y].s[1]==x)^(tr[z].s[1]==y)) rotate(x);
            else rotate(y);
        rotate(x);
    }
    if(!k) root=x;
}

void build(int &u,int p,int l,int r){
    if(l>r) return;
    u=++idx;
    int mid=l+r>>1;
    tr[u].init(a[mid],p);
    build(tr[u].s[0],u,l,mid-1);
    build(tr[u].s[1],u,mid+1,r);
    pushup(u);
}

int get_k(int k){ //找到编号为k的数在树中的下标
    int u=root;
    while(u){
        pushdown(u);
        int lsize=tr[tr[u].s[0]].size;
        if(lsize>=k) u=tr[u].s[0];
        else if(lsize==k-1) return u;
        else k-=lsize+1,u=tr[u].s[1];
    }
    return -1;
}

void modify_add(int x,int y,int d){
    int l=get_k(x),r=get_k(y+2);
    splay(l,0),splay(r,l);
    auto &T=tr[tr[r].s[0]];
    T.val+=d,T.min_val+=d,T.add+=d;
}

void modify_reverse(int x,int y){
    int l=get_k(x),r=get_k(y+2);
    splay(l,0),splay(r,l);
    tr[tr[r].s[0]].rev^=1;
    swap(tr[tr[r].s[0]].s[0],tr[tr[r].s[0]].s[1]);
}

void modify_revolve(int x,int y,int d){
    d%=y-x+1;
    if(!d) return;
    int l=get_k(x),r=get_k(y-d+2); //对应区间[x,y-d]
    splay(l,0),splay(r,l);
    pushdown(root),pushdown(r);
    int tmp=tr[r].s[0];
    tr[r].s[0]=0; //删除这个区间
    pushup(r),pushup(root);
    
    l=get_k(x+d),r=get_k(x+d+1); //找到删除后当前数列的第x+d个位置，对应删前的y位置
    splay(l,0),splay(r,l);
    pushdown(root),pushdown(r);
    tr[r].s[0]=tmp,tr[tmp].p=r; //把删掉的区间接在后面
    pushup(r),pushup(root);
}

void ins(int x,int d){
    int l=get_k(x+1),r=get_k(x+2);
    splay(l,0),splay(r,l);
    tr[r].s[0]=++idx;
    tr[tr[r].s[0]].init(d,r);
    pushup(r),pushup(root);
}

void del(int x){
    int l=get_k(x),r=get_k(x+2);
    splay(l,0),splay(r,l);
    tr[r].s[0]=0;
    pushup(r),pushup(root);
}

LL query(int x,int y){
    int l=get_k(x),r=get_k(y+2);
    splay(l,0),splay(r,l);
    pushdown(root),pushdown(r);
    return tr[tr[r].s[0]].min_val;
}

int main(){
    scanf("%d",&n);
    for(int i=1; i<=n; i++) scanf("%lld",&a[i]);
    a[0]=a[n+1]=1e18; //两侧加哨兵
    build(root,0,0,n+1);
    
    scanf("%d",&m);
    while(m--){
        string op;
        int x,y,z;
        cin>>op;
        if(op=="ADD"){
            scanf("%d%d%d",&x,&y,&z);
            modify_add(x,y,z);
        }
        else if(op=="REVERSE"){
            scanf("%d%d",&x,&y);
            modify_reverse(x,y);
        }
        else if(op=="REVOLVE"){
            scanf("%d%d%d",&x,&y,&z);
            modify_revolve(x,y,z);
        }
        else if(op=="INSERT"){
            scanf("%d%d",&x,&y);
            ins(x,y);
        }
        else if(op=="DELETE"){
            scanf("%d",&x);
            del(x);
        }
        else{
            scanf("%d%d",&x,&y);
            printf("%lld\n",query(x,y));
        }
    }
    return 0;
}
```
