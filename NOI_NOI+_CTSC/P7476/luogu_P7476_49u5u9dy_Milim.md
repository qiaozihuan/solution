联考 T4，淦，考场没 A。
## 思路
我们发现，如果只维护一、三操作是非常简单的，只需要建棵线段树，然后每个节点存一个优先队列（大根堆）记录标记，并把标记类似永久化的操作，不下传，就可以维护答案。

但是偏偏这个二操作不太好搞，于是我们分情况讨论（下文中的删除区间指的是操作二中的区间 $[L,R]$，且设节点的区间为 $[l,r]$）：

1. 该节点的堆顶大于删除区间的最大值：继续往左右儿子递归；
2. 该节点的堆顶小于删除区间的最大值：直接返回；
3. 该节点的堆顶等于删除区间的最大值，且该区间被删除区间包含：直接从弹掉堆顶删并更新区间最大值；
4. 该节点的堆顶等于删除区间的最大值，但该区间只有一部分被删除区间包含：依然弹掉堆顶，但是将堆顶的值下传到该节点的区间内非删除区间的部分，即 $[L,R]$ 的补集与 $[l,r]$ 的交集部分，具体见代码；
5.  该节点的堆顶等于删除区间的最大值，但该区间只完全不被删除区间包含：不可能，除非你线段树写错了。

于是我们就做完这题了，分析复杂度发现时间 $O(m\log^2n)$，空间 $O(n\log n)$，可过。

## 代码
```cpp
//by _maple_leaf_ uid:964876
#include<bits/stdc++.h>
using namespace std;
#define ls id<<1
#define rs id<<1|1
#define mid (l+r>>1)
/*
快读快写不给
*/
const int N=2e5+10;
int n,m;
struct tree{
    int mx;
    priority_queue<int>q;
}tr[N<<3];
inline void push_up(int id){tr[id].mx=max(max(tr[ls].mx,tr[rs].mx),tr[id].q.top());}
void build(int id,int l,int r){
    tr[id].q.push((tr[id].mx=-1));
    if(l==r)return tr[ls].mx=tr[rs].mx=-1,void();
    build(ls,l,mid),build(rs,mid+1,r);
}
inline void add(int id,int l,int r,int s,int t,int k){
    if(s<=l&&r<=t){
        tr[id].q.push(k);
        tr[id].mx=max(tr[id].mx,k);
        return ;
    }if(s<=mid)add(ls,l,mid,s,t,k);
    if(mid<t)add(rs,mid+1,r,s,t,k);
    push_up(id);
}
void del(int id,int l,int r,int s,int t,int k){
    if(tr[id].mx<k)return ;
    if(tr[id].q.top()==k){
        tr[id].q.pop();
        //这里就是
        if(l<=s-1)add(1,1,n,l,s-1,k);
        if(t+1<=r)add(1,1,n,t+1,r,k);
        //第四种情况
        push_up(id);
        return ;
    }if(s<=mid)del(ls,l,mid,s,t,k);
    if(mid<t)del(rs,mid+1,r,s,t,k);
    push_up(id);
}
int find(int id,int l,int r,int s,int t){
    if(s<=l&&r<=t)return tr[id].mx;
    int ret=tr[id].q.top();
    if(s<=mid)ret=max(find(ls,l,mid,s,t),ret);
    if(mid<t)ret=max(find(rs,mid+1,r,s,t),ret);
    return ret;
}
main(){
    n=read(),m=read();
    build(1,1,n);
    while(m--){
        int op=read(),l=read(),r=read();
        if(op==1)add(1,1,n,l,r,read());
        else if(op==2){
            int k=find(1,1,n,l,r);
            if(k>=0)del(1,1,n,l,r,k);
        }else write(find(1,1,n,l,r),1);
    }
    return 0;
}
```
