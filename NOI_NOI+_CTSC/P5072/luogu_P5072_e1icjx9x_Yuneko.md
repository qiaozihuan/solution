# 题目链接

[P5072 [Ynoi Easy Round 2015] 盼君勿忘](https://www.luogu.com.cn/problem/P5072)

# 解题思路 & 参考代码

首先考虑这东西咋计数，显然可以拆贡献，若一个数 $x$ 在长度为 $len$ 的区间内出现了 $k$ 次，则带这个数带来的贡献为 $(2^{len} - 2^k) \times x$，所有数的贡献都算一遍就是原问题的答案。

这里有一个经典 trick，考虑把 $k$ 拿出来搞点事情，容易发现一个区间至多只有 $\sqrt{len}$ 种不同的 $k$，那么我们暴力做 $1 \sim \sqrt{n}$ 的 $k$，剩下的可能出现次数 $> \sqrt{n}$ 的数只有 $\sqrt{n}$ 种，也是可以暴力做的，那么此时是个根号老哥的复杂度，瓶颈在于快速幂，那么优化也是好优化的，由于只有 $O(q)$ 次询问，因此每次询问可以使用 $O(\sqrt{n})$ 预处理 $O(1)$ 查询的光速幂即可。

时间复杂度 $O(n (\sqrt{n} + \sqrt{q}))$。

:::info[参考代码]
```cpp
//xw
ll n,m;
ll B,sq;
ll a[100010],b[100010],c[100010];
ll l,r,x;
vector<ll>v;
ll S[100010];
ll pw1[100010],pw2[100010],ans[100010];
struct node{
    ll l,r,p,id;
    friend bool operator < (node x,node y)
    {
        if(b[x.l]!=b[y.l])
            return x.l<y.l;
        return b[x.l]&1?x.r<y.r:x.r>y.r;
    }
}q[100010];
ll L,R;
void _init(ll p)
{
    pw1[0]=1;
    forl(i,1,B)
        pw1[i]=pw1[i-1]*2%p;
    pw2[0]=1;
    forl(i,1,B)
        pw2[i]=pw2[i-1]*pw1[B]%p;
}
ll pw(ll x,ll mod){
    return pw2[x/B]*pw1[x%B]%mod;
}
void Add(ll x){
    S[c[x]]-=x,c[x]++,S[c[x]]+=x;
}
void Del(ll x){
    S[c[x]]-=x,c[x]--,S[c[x]]+=x;
}
//st
void _clear(){}
void solve()
{
    _clear();
	cin>>n>>m;
    sq=sqrt(n);
    B=sq+5;
    forl(i,1,n)
        b[i]=(i-1)/sq;
    forl(i,1,n)
    {
        cin>>a[i];
        if(++c[a[i]]==sq)
            v.pb(a[i]);
    }
    forl(i,1,n)
        c[a[i]]=0;
    forl(i,1,m)
        cin>>l>>r>>x,
        q[i]={l,r,x,i};
    sort(q+1,q+1+m);
    ll L=1,R=0;
    forl(i,1,m)
    {
        while(R<q[i].r)
            Add(a[++R]);
        while(R>q[i].r)
            Del(a[R--]);
        while(L>q[i].l)
            Add(a[--L]);
        while(L<q[i].l)
            Del(a[L++]);
        _init(q[i].p);
        ll len=q[i].r-q[i].l+1;
        forl(j,1,B-1)
            ans[q[i].id]=(ans[q[i].id]+(pw(len,q[i].p)-pw(len-j,q[i].p))*S[j])%q[i].p;
        for(auto j:v)
            if(c[j]>=B)
                ans[q[i].id]=(ans[q[i].id]+(pw(len,q[i].p)-pw(len-c[j],q[i].p))*j)%q[i].p;
        ans[q[i].id]=(ans[q[i].id]+q[i].p)%q[i].p;
    }
    forl(i,1,m)
        cout<<ans[i]<<endl;
}
```
:::
