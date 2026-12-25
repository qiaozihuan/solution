### 前言

这个做法很牛，是**在线**的 $O(n\log n)$ 的做法。

### 解法

假如我们把区间覆盖改成区间加，你会发现这是很好做的，只需要前缀和就行了。然后你就只需要把它先当成区间加，最后把该减掉的减掉就好了。

你对于每一次操作考虑，它事实上是能将某些之前的操作所覆盖的东西再重新覆盖一次的，这个时候我们就说，之前那个操作被重新覆盖的部分是该减掉的，然后称本次覆盖为一个事件。

考虑如何求出所有覆盖事件。事实上，势能分析线段树是可以做这个的，但是分出的事件个数较多，不利于我们之后的做法。但是既然遇到区间推平，我们可以考虑珂朵莉树。更通俗的说，就是用 set 维护若干个不交且并集为全集的区间，然后在我们考虑当前操作的时候，将它的操作的左右端点所在的区间裂开，于是目前就只有被当前操作包含的区间和与当前操作完全无交的区间了。我们枚举前者，你会发现前者的颜色就一定会被当前的操作所覆盖，于是这就是一次事件，并考虑记这次事件为 $(x,y,z)$，就是操作 $x$ 在进行操作 $y$ 时被减掉了 $z$。最后我们把这些区间都在 set 中删掉，再将当前操作区间加进来。

由于加入的区间数量是 $O(n)$ 级别的，因此总共可供我们删除的区间数量也是 $O(n)$ 级别的，所以总事件数量也是 $O(n)$ 级别的。

再来看看当前询问区间 $[l,r]$，我们思考哪些事件 $(x,y,z)$ 是真正需要被减掉的，发现只要满足 $l\le x< y\le r$ 就需要，因为 $x<y$，因此这就等价于 $l\le x\le r$ 且 $y\le r$。

现在慢慢就有点那味了，把每个事件 $(x,y,z)$ 看成一个二维平面上的点，为了方便，我们把 $y$ 看成第一个维度，把 $x$ 看成第二个维度，于是 $z$ 就是这个点的点权，你会发现每次询问要减去的就是一个矩阵的和。

这是一个很经典的问题，我们把第一维度当成下标，第二维度当成一个属性，点权当成一个权值，把它插入到主席树里面，查询的时候查一下一段前缀中属性小于等于某个值的权值的和就行了。

时空复杂度均为 $O(n\log n)$。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct node{
    int l,r,v;
}A[500010];
struct Nd{
    int l,r,id;   //在这里记录区间、它代表的操作编号
    bool friend operator<(Nd a,Nd b){
        return a.l<b.l;
    }
};
set<Nd>s;
int n,m,q;
auto spt(int pos){   //这是裂开
    if(pos>n)return s.end();
    auto pp=s.lower_bound({pos,0,0});
    if(pp!=s.end()&&(*pp).l==pos)return pp;
    pp--;
    int L=(*pp).l,R=(*pp).r,id=(*pp).id;
    s.erase(pp);
    s.insert({L,pos-1,id});
    return s.insert({pos,R,id}).first;
}
unsigned int sum[500010];
signed rt[500010],tot;
struct nnd{
    signed ls,rs;
    unsigned int sum;
}tree[30000010];
void ins(signed &p,int b,int l,int r,int x,int y){
    p=++tot;
    tree[p]=tree[b];
    tree[p].sum+=y;
    if(l==r)return;
    int mid=(l+r)>>1;
    if(x<=mid)ins(tree[p].ls,tree[b].ls,l,mid,x,y);
    else ins(tree[p].rs,tree[b].rs,mid+1,r,x,y);
}
int ask(signed p,int l,int r,int x){
    if(!p)return 0;
    if(r<=x)return tree[p].sum;
    if(l>x)return 0;
    int mid=(l+r)>>1;
    return ask(tree[p].ls,l,mid,x)+ask(tree[p].rs,mid+1,r,x);
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>m>>n>>q;
    s.insert({1,n,0});
    for(int i=1;i<=m;i++){
        cin>>A[i].l>>A[i].r>>A[i].v;
    }
    for(int i=1;i<=m;i++){
        auto pp1=spt(A[i].r+1);
        auto pp2=spt(A[i].l);
        rt[i]=rt[i-1];
        for(auto pp=pp2;pp!=pp1;pp++){
            int Id=(*pp).id;
            if(Id){
                signed Rt=0;
                ins(Rt,rt[i],1,m,Id,A[Id].v*((*pp).r-(*pp).l+1));    //由于这里的第二维度一定是 i，因此我们就可以不用额外使用空间记录事件了，直接在这里插入主席树就行了
                rt[i]=Rt;
            }
        }
        s.erase(pp2,pp1);
        s.insert({A[i].l,A[i].r,i});
    }
    for(int i=1;i<=m;i++){
        sum[i]=sum[i-1]+(A[i].r-A[i].l+1)*A[i].v;
    }
    while(q--){
        int l,r;
        cin>>l>>r;
        cout<<sum[r]-sum[l-1]-(ask(rt[r],1,m,r)-ask(rt[r],1,m,l-1))<<"\n";
    }
    return 0;
}
```
