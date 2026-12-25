注意加减乘操作都可以使用莫队和 bitset 来维护，这里不多赘述。

讲讲除咋做，考虑根号分治：

- 若 $x \ge \sqrt{n}$，此时仍然可以莫队，枚举一下除数即可。
- 若 $x < \sqrt{n}$，发现此时把操作离线下来，对于每一个 $x$ 单独 $O(n)$ 尺取法扫一遍即可。

时间复杂度 $O(n \sqrt{q} + \displaystyle\frac{V^2}{w})$。

:::info[参考代码]
```cpp
//xw
ll n,m,k;
ll a[100010],b[100010];
ll sq,B=330;
ll opt,l,r,x;
struct node{
    ll l,r,id;
};
vector<node>v[100010];
struct qry{
    ll opt,l,r,x,id;
    friend bool operator < (qry x,qry y){
        if(b[x.l]!=b[y.l])
            return x.l<y.l;
        return (b[x.l]&1)?x.r<y.r:x.r>y.r;
    }
}q[100010];
ll S[100010];
bitset<100010>bit1,bit2;
ll ans[100010];
//st
void Add(ll x){
    if(!S[x]++)
        bit1[x]=bit2[100000-x]=1;
}
void Del(ll x){
    if(!--S[x])
        bit1[x]=bit2[100000-x]=0;
}
ll querymul(ll x)
{
    forl(i,1,sqrt(x))
        if(x%i==0 && bit1[i] && bit1[x/i])
            return 1;
    return 0;
}
ll querydiv(ll x)
{
    forl(i,1,100000/x)
        if(bit1[i] && bit1[i*x])
            return 1;
    return 0;
}
void Solve1()
{
    sort(q+1,q+1+k);
    ll L=1,R=0;
    forl(i,1,k)
    {
        while(R<q[i].r)
            Add(a[++R]);
        while(R>q[i].r)
            Del(a[R--]);
        while(L>q[i].l)
            Add(a[--L]);
        while(L<q[i].l)
            Del(a[L++]);
        if(q[i].opt==1)//-
            ans[q[i].id]=((bit1<<q[i].x)&bit1).any();
        else if(q[i].opt==2)//+
            ans[q[i].id]=((bit1<<(100000-q[i].x))&bit2).any();
        else if(q[i].opt==3)//*
            ans[q[i].id]=querymul(q[i].x);
        else
            ans[q[i].id]=querydiv(q[i].x);
    }
}
ll lst[100010],maxl[100010];
void Solve2()
{
    forl(j,1,B)
        if(v[j].size())
        {
            ll L=0;
            forl(i,1,1e5)
                lst[i]=maxl[i]=0;
            forl(i,1,n)
            {
                lst[a[i]]=i;
                if(j*a[i]<=100000)
                    Max(L,lst[j*a[i]]);
                if(a[i]%j==0)
                    Max(L,lst[a[i]/j]);
                maxl[i]=L;
            }
            for(auto i:v[j])
                ans[i.id]=i.l<=maxl[i.r];
        }
}
void _clear(){}
void solve()
{
    _clear();
    cin>>n>>m;
    sq=sqrt(n);
    forl(i,1,n)
        b[i]=(i-1)/sq+1;
    forl(i,1,n)
        cin>>a[i];
    forl(i,1,m)
    {
        cin>>opt>>l>>r>>x;
        if(opt==4 && x<=B)
            v[x].pb({l,r,i});
        else
            q[++k]={opt,l,r,x,i};
    }
    Solve1();
    Solve2();
    forl(i,1,m)
    {
        if(ans[i])
            cout<<"yuno\n";
        else
            cout<<"yumi\n";
    }
}
```
:::
