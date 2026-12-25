# 题目链接

[P8231 [AGM 2022 资格赛] 农场](https://www.luogu.com.cn/problem/P8231)

# 解题思路 & 参考代码

整体二分模板题。

考虑二分答案并同时处理询问，那么这是一个矩阵单点加矩阵求和，直接写个二维树状数组即可。

稍微分析一下复杂度，由于这是一个分治的过程，因此分治总复杂度为 $O(q \log q)$ 的，由于每个询问都要被遍历到 $\log T$ 次，这里时间复杂度是 $O(q \log T)$ 的。

因此总时间复杂度为 $O(q (\log q + \log T) \log n \log m)$，可以通过此题。

:::info[参考代码]
```cpp
//sunny
ll n,m,Q,t,a[510][510];
struct BIT{
    ll tree[510][510];
    void add(ll x,ll y,ll z)
    {
        for(ll i=x;i<=n;i+=lowbit(i))
            for(ll j=y;j<=m;j+=lowbit(j))
                tree[i][j]+=z;
    }
    ll query(ll x,ll y)
    {
        ll S=0;
        for(ll i=x;i;i-=lowbit(i))
            for(ll j=y;j;j-=lowbit(j))
                S+=tree[i][j];
        return S;
    }
    ll query(ll x,ll y,ll xx,ll yy){
        return query(xx,yy)-query(x-1,yy)-query(xx,y-1)+query(x-1,y-1);
    }
}T;
struct Query{
    ll x,y,xx,yy,k,id;
}q1[50010],q2[50010],q[50010];
struct Modify{
    ll x,y,z;
}b[100010];
ll p[50010],K;
ll ans[50010];
ll l[50010];
void Solve(ll l,ll r,ll L,ll R)
{
    // cout<<l<<' '<<r<<' '<<L<<' '<<R<<endl;
    if(l>r || L>R)
        return ;
    if(L==R)
    {
        forl(i,l,r)
            ans[q[i].id]=L;
        return ;
    }
    ll mid=(L+R)/2,k1=0,k2=0;
    forl(i,::l[L+1],::l[mid+1]+p[mid+1]-1)
        T.add(b[i].x,b[i].y,-b[i].z);
    forl(i,l,r)
    {
        ll now=T.query(q[i].x,q[i].y,q[i].xx,q[i].yy);
        if(now>=q[i].k)
            q2[++k2]=q[i];
        else
            q1[++k1]=q[i];
    }
    forl(i,1,k1)
        q[l+i-1]=q1[i];
    forl(i,1,k2)
        q[l+k1+i-1]=q2[i];
    Solve(l+k1,r,mid+1,R);
    forl(i,::l[L+1],::l[mid+1]+p[mid+1]-1)
        T.add(b[i].x,b[i].y,b[i].z);
    Solve(l,l+k1-1,L,mid);
}
//tulpa
void _clear(){}
void solve()
{
    _clear();
    cin>>n>>m;
    forl(i,1,n)
        forl(j,1,m)
            cin>>a[i][j],
            T.add(i,j,a[i][j]);
    cin>>Q;
    forl(i,1,Q)
        cin>>q[i].x>>q[i].y>>q[i].xx>>q[i].yy>>q[i].k,
        q[i].id=i;
    cin>>t;
    forl(i,1,t)
    {
        cin>>p[i];
        l[i]=K+1;
        forl(j,1,p[i])
            K++,
            cin>>b[K].x>>b[K].y>>b[K].z;
    }
    Solve(1,Q,0,t);
    forl(i,1,Q)
    {
        if(ans[i]==t)
            ans[i]=-1;
        cout<<ans[i]<<' ';
    }
}
```
:::
