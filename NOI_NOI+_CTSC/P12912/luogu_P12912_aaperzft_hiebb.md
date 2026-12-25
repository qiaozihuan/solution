从后往前 dp。设 $dp_{i,j}$ 表示从物品 $i$ 往后选出 $j$ 个的最小代价。不难发现当 $i$ 固定时 $dp_{i,j}$ 递增。找出最大的 $k$ 使得 $dp_{i,k}<w_i$，则有两种情况：

- $j\le k$，此时 $dp_{i,j}<w_i$，即 $w_i$ 可以不选，并且选了一定更劣，因此值不变。
- $j>k$，此时 $dp_{i,j}\ge w_i$，即 $w_i$ 不能不选。选完 $i$ 后剩下的数随便选，因此有 $dp_{i,j}=dp_{i,j-1}+w_i$。

考虑怎么快速维护。第一种情况很简单。第二种情况我们可以把它看成先把以 $k+1$ 开始的后缀全部加上 $w_i$，再在 $k$ 后面插入 $dp_{i,k}+w$。用平衡树维护。

时间复杂度 $O(n\log n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
mt19937 rd(7891);
const int N=5e5+5;
int n,a[N];
struct Node{
    int pri,val,tag;
    Node *ls,*rs;
    void maketag(int x){tag+=x,val+=x;}
    void pushdown(){
        if(ls) ls->maketag(tag);
        if(rs) rs->maketag(tag);
        tag=0;
    }
}*rt;
#define null nullptr
Node *newNode(int x){return new Node{(int)rd(),x,0,null,null};}
int last(Node *x){
    x->pushdown();
    return x->rs?last(x->rs):x->val;
}
Node *merge(Node *x,Node *y){
    if(!x) return y;
    if(!y) return x;
    x->pushdown(),y->pushdown();
    if(x->pri<y->pri){
        x->rs=merge(x->rs,y);
        return x;
    }
    else {
        y->ls=merge(x,y->ls);
        return y;
    }
}
pair<Node*,Node*>split(Node *x,int key){
    if(!x) return make_pair(null,null);
    x->pushdown();
    if(x->val<=key){
        auto tmp=split(x->rs,key);
        x->rs=tmp.first;
        return make_pair(x,tmp.second);
    }
    else {
        auto tmp=split(x->ls,key);
        x->ls=tmp.second;
        return make_pair(tmp.first,x);
    }
}
void add(int w){
    auto x=split(rt,w-1);
    if(x.second) x.second->maketag(w);
    if(x.first) w+=last(x.first);
    rt=merge(merge(x.first,newNode(w)),x.second);
}
void output(Node *x){
    if(!x) return ;
    x->pushdown();
    output(x->ls),cout<<x->val<<' ',output(x->rs);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=n;i>=1;i--) add(a[i]);
    output(rt);
    cout<<'\n';
    return 0;
}/*
*/
```
:::
