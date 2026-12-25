容易发现题目中的修改查询都仅与集合中的最大值有关，容易联想到你可以在线段树的每个节点上维护一个大根堆。

此时你发现如果暴力维护每次可能最多对 $4n$ 个节点造成影响，显然时间与空间上是不支持的。此时想到 **标记永久化** 的处理方式，对于一次修改而言只会有 $\log$ 个节点受到影响。

具体地，如果这个区间包含了需要删除的最大值 $d$，则将 $d$ 删除，如果查询区间并不完全包含于当前区间，我们会删多，所以我们需要把这些误删的值加回去。另外如果当前区间的最大值小于了 $d$ 就不需要继续往下递归了。

时间复杂度 $O(n \log ^2 n)$，具体细节可以查看代码。

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000005
using namespace std;
int n,m;
struct node{
    int l,r,maxi;
    priority_queue<int> q;
}tr[N<<2];
void pushup(int u){
    tr[u].maxi=max({tr[u<<1].maxi,tr[u<<1|1].maxi,tr[u].q.top()});
}
void build(int u,int l,int r){
    tr[u]={l,r,-1}; tr[u].q.push(-1);
    if(l==r) return ;
    int mid=l+r>>1;
    build(u<<1,l,mid),build(u<<1|1,mid+1,r);
}
void pushdown(int u,int l,int r,int d){
    if(l<=tr[u].l&&tr[u].r<=r) return ;
    int mid=tr[u].l+tr[u].r>>1;
    if(l>mid){
        tr[u<<1].maxi=max(tr[u<<1].maxi,d);
        tr[u<<1].q.push(d);
        pushdown(u<<1|1,l,r,d);
    }
    else if(r<=mid){
        tr[u<<1|1].maxi=max(tr[u<<1|1].maxi,d);
        tr[u<<1|1].q.push(d);
        pushdown(u<<1,l,r,d);
    }
    else pushdown(u<<1,l,r,d),pushdown(u<<1|1,l,r,d);
    pushup(u);
}
void join(int u,int l,int r,int d){
    if(tr[u].l>=l&&tr[u].r<=r){
        tr[u].maxi=max(tr[u].maxi,d);
        tr[u].q.push(d);
        return ;
    }
    int mid=tr[u].l+tr[u].r>>1;
    if(l<=mid) join(u<<1,l,r,d);
    if(r>mid) join(u<<1|1,l,r,d);
    pushup(u);
}
void del(int u,int l,int r,int d){
    if(tr[u].maxi<d) return ;
    if(tr[u].q.top()==d){
        tr[u].q.pop();
        pushdown(u,l,r,d);
        pushup(u);
        return ;
    }
    int mid=tr[u].l+tr[u].r>>1;
    if(l<=mid) del(u<<1,l,r,d);
    if(r>mid) del(u<<1|1,l,r,d);
    pushup(u);
}
int query(int u,int l,int r){
    if(r<tr[u].l||tr[u].r<l) return -1;
    if(tr[u].l>=l&&tr[u].r<=r) return tr[u].maxi;
    int mid=tr[u].l+tr[u].r>>1,res=0;
    if(l<=mid) res=query(u<<1,l,r);
    if(r>mid) res=max(res,query(u<<1|1,l,r));
    return max(res,tr[u].q.top());
}
signed main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>m;
    build(1,1,n);
    for(int i=1;i<=m;i++){
        int op,l,r,k;
        cin>>op>>l>>r;
        if(op==1){
            cin>>k;
            join(1,l,r,k);
        }
        else if(op==2){
            int d=query(1,l,r);
            if(d>0) del(1,l,r,d);
        }
        else{
            int res=query(1,l,r);
            if(res>0) cout<<res<<"\n";
            else cout<<-1<<"\n";
        }
    }
}
```
