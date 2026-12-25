# 题目链接

[P7446 [Ynoi2007] rfplca](https://www.luogu.com.cn/problem/P7446)

# 解题思路 & 参考代码

由于有 $fa_i < i$，考虑分块。

对于每个点 $i$ 我们记 $top_i$ 表示一直跳 $fa$ 跳到的第一个不同块的节点，那么查询的时候直接按照重剖状物跳一下复杂度就对了，单次 $O(\sqrt{n})$。

注意到一个块修改 $\sqrt{n}$ 次后 $fa_i$ 一定与 $i$ 不在一个块上，因此我们可以对于每个整块操作的前 $\sqrt{n}$ 次暴力重构，所有块时间复杂度共 $O(n\sqrt{n})$，$\sqrt{n}$ 次后的修改直接打个 $tag$ 即可实现，这里需要注意打了 $tag$ 后重剖的时候不跳 $top$ 而是跳 $fa$，因为此时我们不能直接维护 $top$，$tag$ 仅对 $fa$ 是有效的，时间复杂度 $O((n+q) \sqrt{n})$。

:::info[参考代码]
```cpp
ll n,m;
ll fa[400010];
ll top[400010];
ll tag[400010],add[400010];
ll sq,L[400010],R[400010],b[400010],lst;
inline void get_top(ll x)
{
    if(add[b[x]]<=sq)
    {
        if(b[x]!=b[fa[x]])
            top[x]=fa[x];
        else
            top[x]=top[fa[x]];
    }
}
inline void _init(ll x){
    forl(i,L[x],R[x])
        get_top(i);
}
inline void upd(ll x,ll y)
{
    if(add[x]>sq)
    {
        tag[x]+=y,
        Min(tag[x],n);
        return ;
    }
    forl(i,L[x],R[x])
        fa[i]=max(fa[i]-y,1),
        get_top(i);
}
inline void upd_brute(ll l,ll r,ll x)
{
    forl(i,l,r)
        fa[i]=max(fa[i]-x,1);
    forl(i,l,R[b[l]])
        get_top(i);
}
inline void upd(ll l,ll r,ll x)
{
    if(b[l]==b[r])
    {
        upd_brute(l,r,x);
        return ;
    }
    upd_brute(l,R[b[l]],x);
    forl(i,b[l]+1,b[r]-1)
        upd(i,x),
        add[i]++;
    upd_brute(L[b[r]],r,x);
}
inline ll Fa(ll x){
    return max(1,fa[x]-tag[b[x]]);
}
inline ll Top(ll x)
{
    if(add[b[x]]>sq)
        return max(1,fa[x]-tag[b[x]]);
    else
        return top[x];
}
inline ll query(ll x,ll y)
{
    while(x!=y && x!=1 && y!=1)
    {
        ll px=Top(x),py=Top(y);
        if(b[x]!=b[y])
        {
            if(b[x]<b[y])
                y=py;
            else
                x=px;
        }
        else if(px!=py)
        {
            if(px>py)
                x=px;
            else
                y=py;
        }
        else
        {
            if(x<y)
                y=Fa(y);
            else
                x=Fa(x);
        }
    }
    return min(x,y);
}
ll opt,l,r,x,y;
void _clear(){}
void solve()
{
    _clear();
    cin>>n>>m;
    fa[1]=top[1]=1;
    forl(i,2,n)
        cin>>fa[i];
    sq=635;
    forl(i,1,n)
    {
        L[i]=R[i-1]+1;
        R[i]=min(n,sq*i);
        forl(j,L[i],R[i])
            b[j]=i;
        _init(i);
        if(R[i]==n)
            break;
    }
    forl(_,1,m)
    {
        cin>>opt;
        if(opt==1)
            cin>>l>>r>>x,
            l^=lst,r^=lst,x^=lst,
            upd(l,r,x);
        else
            cin>>x>>y,
            x^=lst,y^=lst,
            lst=query(x,y),
            cout<<lst<<endl;
    }
}
```
:::
