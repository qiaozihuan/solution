自认为自己的代码写的比较美丽，写一下题解。

首先容易观察到树高不高（实际不超过 10），于是我们可以有一个操作是给某个点打 tag 然后向上一直跳到根节点进行修改，查询的时候也是如此，这样可以找到每一个询问的贡献。

如果某个位祖先节点被覆盖过，答案只和这个节点 size 的奇偶性有关，否则只和儿子传上来的答案有关。

假如我们知道了修改某个位置前后的答案，那么这个这次修改对于祖先节点的贡献其实就是前后答案的异或，把这个传上去就行。

某个点的孩子父亲是谁什么的可以直接解方程，写起来还挺简单的，可以看代码。


```cpp
ll qfa(ll x){
    ll ans=(sqrtl(1+8*x-8))/2;
    while(ans*(ans+1)/2<x-1)++ans;
    while(ans*(ans-1)/2>=x-1)--ans;
    return ans;
}
ll L[60],R[60],mxdep;
unordered_map<ll,ll>f;
unordered_map<ll,ll>tg;
ll n, q;
ll limit = 1e18 + 1e9;
inline ll g(ll x){
    if(x==1)return f[x];
    else return f[x]|g(qfa(x));
}
inline ll qson(__int128 x){
    if(x*(x-1)/2>limit)return n+1e9;
    else return x*(x-1)/2+2;
}
inline ll qsiz(ll x){
    ll ans=0;
    ll l=x,r=x;
    while(l<=n){
        ans=ans+(r-l+1);
        l=qson(l),r=qson(r)+r-1;
        r=min(r,n);
    }
    return ans;
}
inline ll qry(ll x){
    ll v=g(x);
    ll siz=qsiz(x);
    ll ans=tg[x];
    ans|=v;
    if(siz%2==0)ans^=v;
    return ans;
}
inline void upd(ll x,ll v){
    while(x!=1){
        tg[x]^=v;
        x=qfa(x);
    }
    tg[x]^=v;
}
inline ll sum(int x){
    return (L[x]+R[x])*(R[x]-L[x]+1)/2;
}
inline void mian()
{
    cin>>n>>q;
    L[1]=R[1]=1;
    for(int i=2;i<=50;i++){
        L[i]=R[i-1]+1;
        R[i]=L[i]+sum(i-1)-1;
        R[i]=min(R[i],n);
        if(R[i]==n)break;
    }
    while(q--){
        int op;
        cin>>op;
        if(op==1){
            ll x,y;cin>>x>>y;
            ll cg=qry(x);f[x]|=y;
            cg^=qry(x);
            upd(x,cg);
        }
        else {
            ll x;
            cin>>x;
            cout<<qry(x)<<'\n';
        }
    }
}

```
