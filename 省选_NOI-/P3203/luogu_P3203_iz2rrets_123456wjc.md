### 题意简析

考虑将弹力装置的弹飞关系抽象为树。那么题意转化为：有一个森林，每次操作将一个子树的父亲整体更换，动态维护节点深度。

### 做法简析

介绍一种非同寻常的动态树：欧拉环游树。

前置知识：任意非旋平衡树 / $\text{Splay}$。

欧拉环游树的思想就是用搜索序表示一棵树，这样很多动态树问题都可以用各种序列数据结构维护。这个搜索序不是固定的，可以根据题目需要灵活选择。因此，欧拉环游树更像是一种思想。

一般来说，欧拉环游树有 $2$ 种常见的实现。如果使用括号序，那么可以简洁地通过前缀和维护可减性的树链 / 子树信息；如果使用欧拉序，则可以维护换根等复杂操作。本题解讲解第一种。

我们对于树上的每个节点 $i$，都对应 $2$ 个序列标记节点 $in_i,out_i$，分别表示搜索进入 $i$ 节点和搜索从 $i$ 回溯。将所有标记按树上欧拉序组织，就对应了一棵树。

容易发现，对于节点 $i$，取出序列中以 $in_i$ 结尾的前缀，去除所有相对应的 $in_k,out_k$ 括号对，剩下的 $in$ 标记刚好按顺序对应了从根到 $i$ 的树链。因为按顺序遍历搜索序列实际上对应了在树上搜索的过程。

令 $in$ 标记的权值为 $1$，$out$ 标记的权值为 $-1$，则序列的前缀和恰好是 $i$ 的深度。

然后考虑修改。将序列中 $[in_i,out_i]$ 下标区间取出，就对应了 $i$ 的一整颗子树，重新放到目标父亲的 $in$ 后面即可。

整体使用 $\text{Treap}$ 或 $\text{Splay}$ 实现区间操作。时间复杂度 $O((N+Q) \log N)$。

### code

```cpp
#include<bits/stdc++.h>
#define jmp(x,k) min(n+1,x+k)
#define pushup(p) (tr[p].sum=tr[p].val+tr[tr[p].l].sum+tr[tr[p].r].sum,tr[p].siz=1+tr[tr[p].l].siz+tr[tr[p].r].siz)
using namespace std;
const int N=2e5+10;
struct node{
    int l,r,fa,pr,val,sum,siz;
}tr[2*N];
int fa[N],r[N],n,k,rt,q,op,j,rk,r1,r2,r3,a,b,c,x,y;
int Rank(int p){
    int sum=tr[tr[p].l].siz,fa=p;
    while(p=fa) if((fa=tr[p].fa,1) && tr[fa].r==p) sum+=tr[tr[fa].l].siz+1;
    return sum;
}
void split(int p,int x,int &l,int &r){
    if(!p && (l=r=0,1)) return;
    if((tr[p].fa=0,1) && x>tr[tr[p].l].siz) (split(tr[p].r,x-tr[tr[p].l].siz-1,tr[p].r,r),l=p) && tr[p].r && (tr[tr[p].r].fa=p);
    else (split(tr[p].l,x,l,tr[p].l),r=p) && tr[p].l && (tr[tr[p].l].fa=p);
    pushup(p);
    return;
}
int merge(int p,int q){
    if(!p || !q) return p+q;
    if(tr[p].pr>tr[q].pr) tr[p].r=merge(tr[p].r,q),tr[tr[p].r].fa=p;
    else tr[q].l=merge(p,tr[q].l),tr[tr[q].l].fa=q,p=q;
    pushup(p);
    return p;
}
int main(){
    cin>>n;
    for(int i=1;i<=n && (cin>>k);i++) fa[i]=jmp(i,k);
    for(int i=1;i<=2*n+2;i++) tr[i].pr=rand(),tr[i].val=tr[i].sum=((i<=n+1)?1:-1),tr[i].siz=1;
    for(int i=1;i<=n+1;i++) r[i]=i;
    for(int i=1;i<=n+1;i++) if((r[i]=merge(r[i],i+n+1)) && i<=n) r[fa[i]]=merge(r[fa[i]],r[i]);
    rt=r[n+1];
    cin>>q;
    for(int i=1;i<=q && (cin>>op>>j,++j);i++){
        if(op==1) rk=Rank(j),split(rt,rk,x,y),cout<<tr[x].sum<<'\n',rt=merge(x,y);
        else cin>>k,r1=Rank(j),r2=Rank(j+n+1),split(rt,r2+1,b,c),split(b,r1,a,b),rt=merge(a,c),fa[j]=jmp(j,k),r3=Rank(fa[j]),split(rt,r3+1,a,c),rt=merge(merge(a,b),c);
        
    }
    return 0;
}
```
