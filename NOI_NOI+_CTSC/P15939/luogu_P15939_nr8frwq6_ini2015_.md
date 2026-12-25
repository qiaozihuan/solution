分享一个奶龙做法，不需要倍增。

我们称甜团子减咸团子的数量为当前的分数。

首先有一个 $O(nq)$ 的做法就是，每次吃一个团子，假如说当前的分数 $\le 0$，那么立刻丢掉这个连续段，分数 $\ge k$ 就得到一个合法连续段，然后立马丢掉这个段，开下一个段，从左往右扫一遍就是答案。

然后你考虑快速维护这个东西，对于一个长度为 $x$ 的咸团子段，相当于把当前分数为 $s\in [x,\inf)$ 的分数减掉 $x$，分数为 $s\in [0,x)$ 的分数置为 $0$。

对于一个甜团子段，相当于让当前分数加 $x$，然后会得到 $\frac{s}{k}$ 个合法连续段，然后分数变成 $s\bmod k$。

一个很简单的想法是，用一个数据结构同时维护当前所有询问的分数以及合法连续段数。

那么一个咸团子段的操作就是区间加，区间清空。一个甜团子段的操作，你发现 $s\bmod k$是一个分段的函数，但是实际上只有两段，直接分讨一下即可，由于我们需要保持分数有序，我们需要把前面的段放到后面，这个只能用平衡树维护了。

直接模拟就做完了，时间复杂度 $O(n\log n)$。
::::info[code]
```
const int N=5e5+5,inf=1e9+7;
int n,q; ll k;
int a[N];
ll ans[N];
vector<int> st[N],ed[N];
struct FHQ_Treap{
    struct Node{
        int l,r,fa;
        bool cl;
        ll lz1,lz2,v,key,w;
    }tr[N];
    int root,idx;
    void pushup(int u){
        if(tr[u].l)tr[tr[u].l].fa=u;
        if(tr[u].r)tr[tr[u].r].fa=u;
    }
    void cover1(int u,ll v){
        if(!u)return ;
        tr[u].v+=v,tr[u].lz1+=v;
    }
    void cover2(int u,ll v){
        if(!u)return ;
        tr[u].key+=v,tr[u].lz2+=v;
    }
    void cover3(int u){
        if(!u)return ;
        tr[u].key=0,tr[u].cl=1;
        tr[u].lz2=0;
    }
    void pushdown(int u){
        if(tr[u].cl)cover3(tr[u].l),cover3(tr[u].r),tr[u].cl=0;
        cover2(tr[u].l,tr[u].lz2),cover2(tr[u].r,tr[u].lz2); tr[u].lz2=0;
        cover1(tr[u].l,tr[u].lz1),cover1(tr[u].r,tr[u].lz1); tr[u].lz1=0;
    }
    pii split(int u,ll k){
        if(!u)return mkp(0,0);
        pushdown(u);
        if(tr[u].key<=k){
            pii t=split(tr[u].r,k);
            tr[u].r=t.fi; pushup(u);
            return mkp(u,t.se);
        }
        else{
            pii t=split(tr[u].l,k);
            tr[u].l=t.se; pushup(u);
            return mkp(t.fi,u);
        }
    }
    int merge(int u,int v){
        if(!u||!v)return u+v;
        pushdown(u),pushdown(v);
        if(tr[u].w>tr[v].w){
            tr[u].r=merge(tr[u].r,v);
            pushup(u); return u;
        }
        else{
            tr[v].l=merge(u,tr[v].l);
            pushup(v); return v;
        }
    }
    int push(){
        int u=++idx;
        tr[u].key=0,tr[u].v=0,tr[u].w=rnd();
        root=merge(u,root);
        return u;
    }
    void eat(ll len,int o){
        if(o==0){
            pii x=split(root,len);
            cover3(x.fi);
            cover2(x.se,-len);
            root=merge(x.fi,x.se);
        }
        else{
            pii x=split(root,k-(len%k)-1);
            cover1(x.fi,(len/k)),cover2(x.fi,(len%k));
            cover1(x.se,(len/k)+1),cover2(x.se,(len%k)-k);
            root=merge(x.se,x.fi);
        }
    }
    int stk[N],top;
    bool del[N];
    ll pop(int u){
        while(1){
            stk[++top]=u;
            if(u==root)break;
            else u=tr[u].fa;
        }
        while(top)pushdown(stk[top]),top--;
        u=stk[1]; ll res=tr[u].v;
        int t=merge(tr[u].l,tr[u].r);
        tr[t].fa=tr[u].fa; 
        if(u==root)root=t;
        else if(tr[tr[u].fa].l==u)tr[tr[u].fa].l=t;
        else tr[tr[u].fa].r=t;
        return res;
    }
}F;
int id[N];
int main(){
    //freopen("gourmet.in","r",stdin);
    //freopen("gourmet.out","w",stdout);
    n=read(),q=read(),k=read();
    for(int i=1;i<=n;i++)a[i]=read();
    for(int i=1;i<=q;i++){
        int l=read(),r=read();
        st[l].pb(i),ed[r].pb(i);
    }
    for(int i=1;i<=n;i++){
        for(int v:st[i])id[v]=F.push();
        F.eat(a[i],i&1);
        for(int v:ed[i])ans[v]=F.pop(id[v]);
    }
    for(int i=1;i<=q;i++){
        printf("%lld\n",ans[i]);
    }
    return 0;
}
//  Think twice,code once
```
::::
