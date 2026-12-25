我们发现筐子里的情况总共五种，没有鱼、有一个阴或阳鱼、有两个阴或阳鱼，我们分别用一到五的数字表示他们的状态，那么定义经过点 $i$ 后的答案为 $num_i$，经过点 $i$ 后的状态为 $next_i$，那么如果合并 $u$ 和 $v$ 为 $ans$，就可以写出合并转移式。

那么已知上面的转移方程后，我们就可以预处理出阴或阳鱼对应的状态。注意合并不支持交换律，所以需要看好先后顺序。因为树剖是同时向上跳，但是答案要求顺序，所以左侧的需要翻转求解。可以单独写一个翻转查询的函数，显然函数内合并的时候也需要翻转。因为这里翻转了，所以在树链剖分查询操作的合并时，用到这个的也需要前后调换，相当于负负得正。

那么定义 $lval_i$ 和 $rval_i$ 分别为从 $i$ 状态开始走，从左向右走和从右向左走的答案。对于操作一暴力修改即可，对于操作二直接树剖即可。显然答案就是从当前节点出发，筐子里什么都没有的状态开始。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ls(x) (x << 1)
#define rs(x) ((x << 1) | 1)
int n,m;
struct node{
    int to;
    int next;
}e[200005];
int cnt;
int head[200005];
int dep[100005],top[100005];
int siz[100005],father[100005];
int son[100005];
int tot;
int dfn[100005],id[100005];
int val[100005];
struct data{
    int num[6];
    int next[6];
    data(){
        for(int i=1;i<=5;i++){
            num[i] = 0;
            next[i] = i;
        }
    }
    int empty(){
        int flag = 0;
        for(int i=1;i<=5;i++){
            flag |= num[i];
            flag |= next[i];
        }
        return !flag;
    }
    void init(int x){
        memset(num,0,sizeof(num));
        if(x){
            next[1] = 2;
			next[2] = 5;
			next[3] = 1;
            next[4] = 3;
			next[5] = 5;
            num[3] = 1;
			num[4] = 1;
        }else{
            next[1] = 3;
			next[2] = 1;
			next[3] = 4;
			next[4] = 4;
			next[5] = 2;
            num[2] = 1;
	        num[5] = 1;
        }
    }
};
struct segment{
    int l,r;
    data lval,rval;
}tree[800005];
data merge(data u,data v){
    if(u.empty()) return v;
    if(v.empty()) return u;
    data ans;
    for(int i=1;i<=5;i++){
        ans.num[i] = u.num[i] + v.num[u.next[i]];
        ans.next[i] = v.next[u.next[i]];
    }
    return ans;
}
void pushup(int x){
    tree[x].lval = merge(tree[ls(x)].lval,tree[rs(x)].lval);
    tree[x].rval = merge(tree[rs(x)].rval,tree[ls(x)].rval);
}
void build(int l,int r,int x){
    tree[x].l = l;
    tree[x].r = r;
    if(l == r){
        tree[x].lval.init(val[id[l]]);
        tree[x].rval.init(val[id[l]]);
        return ;
    }
    int mid = (l + r) / 2;
    build(l,mid,ls(x));
    build(mid+1,r,rs(x));
    pushup(x);
}
void update(int q,int l,int r,int x,int k){
    if(l == r){
        tree[x].lval.init(k);
        tree[x].rval.init(k);
        return ;
    }
    int mid = (l + r) / 2;
    if(q <= mid) update(q,l,mid,ls(x),k);
    else update(q,mid+1,r,rs(x),k);
    pushup(x);
}
data query_forward(int ql,int qr,int l,int r,int x){
    if(ql <= l && r <= qr) return tree[x].lval;
    int mid = (l + r) / 2;
    if(qr <= mid) return query_forward(ql,qr,l,mid,ls(x));
    else if(ql > mid) return query_forward(ql,qr,mid+1,r,rs(x));
    else return merge(query_forward(ql,qr,l,mid,ls(x)),query_forward(ql,qr,mid+1,r,rs(x)));
}
data query_backward(int ql,int qr,int l,int r,int x){
    if(ql <= l && r <= qr) return tree[x].rval;
    int mid = (l + r) / 2;
    if(qr <= mid) return query_backward(ql,qr,l,mid,ls(x));
    else if(ql > mid) return query_backward(ql,qr,mid+1,r,rs(x));
    else return merge(query_backward(ql,qr,mid+1,r,rs(x)),query_backward(ql,qr,l,mid,ls(x)));
}
int query_chain(int u,int v){
    data ans1,ans2;
    while(top[u] != top[v]){
        if(dep[top[u]] > dep[top[v]]) ans1 = merge(ans1,query_backward(dfn[top[u]],dfn[u],1,n,1));
        else ans2 = merge(query_forward(dfn[top[v]],dfn[v],1,n,1),ans2);
        if(dep[top[u]] > dep[top[v]]) u = father[top[u]];
        else v = father[top[v]];
    }
    if(dep[u] > dep[v]) ans1 = merge(ans1,query_backward(dfn[v],dfn[u],1,n,1));
    else ans2 = merge(query_forward(dfn[u],dfn[v],1,n,1),ans2);
    data ans = merge(ans1,ans2);
    return ans.num[1];
}
void add(int u,int v){
    e[++ cnt].to = v;
    e[cnt].next = head[u];
    head[u] = cnt;
}
void dfs1(int u,int fa){
    siz[u] = 1;
    dep[u] = dep[fa] + 1;
    father[u] = fa;
    for(int i=head[u];i;i=e[i].next){
        int v = e[i].to;
        if(v == fa) continue;
        dfs1(v,u);
        siz[u] += siz[v];
        if(siz[son[u]] < siz[v]) son[u] = v;
    }
}
void dfs2(int u,int ntop){
    top[u] = ntop;
    dfn[u] = ++ tot;
    id[tot] = u;
    if(son[u]) dfs2(son[u],ntop);
    for(int i=head[u];i;i=e[i].next){
        int v = e[i].to;
        if(v == son[u] || v == father[u]) continue;
        dfs2(v,v);
    }
}
signed main(){
    cin >> n >> m;
    for(int i=1;i<=n;i++){
        cin >> val[i];
    }
    for(int i=1;i<n;i++){
        int u,v;
        cin >> u >> v;
        add(u,v);
        add(v,u);
    }
    dfs1(1,0);
    dfs2(1,1);
    build(1,n,1);
    while(m --){
        int op;
        int u,v;
        cin >> op >> u;
        if(op == 1){
            val[u] ^= 1;
            update(dfn[u],1,n,1,val[u]);
        }else{
            cin >> v;
            cout << query_chain(u,v) << "\n";
        }
    }
    return 0;
}
```
