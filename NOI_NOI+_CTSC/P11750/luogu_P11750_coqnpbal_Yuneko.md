# 题目链接

[P11750 「TPOI-1D」谢谢您。](https://www.luogu.com.cn/problem/P11750)

# 解题思路 & 参考代码

设 $n,m,q$ 同阶。

设 $c_i$ 为数字 $i$ 在 $a$ 序列中的出现次数，考虑对 $c_i$ 进行根号分治，设阈值 $B = \sqrt{n}$。

若 $c_i \ge B$，我们考虑另设一个 $d_j = [a_j = i]$，求出 $d$ 的前缀和数组 $pre$，可以暴力求出每一个区间的权值，查询的时候直接线段树区间查询最大值即可。

若 $c_i < B$，我们考虑从左到右遍历序列中每一个值的出现次数 $< B$ 的 $k$，然后进行扫描线，遍历到 $k$ 就将所有 $l_j = k$ 的区间加入，然后每次查询只需要查询 $R=\max_{l_j \le k} r_j$，那么我们查询区间 $[k,R]$ 的权值即可，那么我们需要 $O(n)$ 次单点赋值，$O(n \sqrt{n})$ 次区间查 max，可以直接使用 ST 表来解决。考虑这种类型的答案不超过 $\sqrt{n}$，于是可以双指针一下答案复杂度就对了。

时间复杂度 $O(n\sqrt{n})$，需要点卡常。

:::info[参考代码]
```cpp
ll n,m,Q;
ll a[200010],b[200010],c[200010],d[200010];
ll l[200010],r[200010];
ll L[200010],R[200010];
ll maxn[200010];
ll ans[200010];
ll rk[200010];
ll x,y,z;
struct node{
    ll l,r,id;
};
bool vis[200010];
vector<ll>vc[200010];
vector<node>q[200010];
vector<ll>big;
struct nide{
    ll l,r,id;
};
vector<nide>v[200010];
vector<pii>vl[200010];
ll E,sqn,sqm;
ll st1[10][200010],st2[10][200010];
ll pre[200010],suf[200010];
ll nR[200010];
void add(ll x,ll y)
{
    forl(i,x,R[b[x]])
        Max(pre[i],y);
        // cerr<<i<<' '<<y<<endl;
    forr(i,x,L[b[x]])
        Max(suf[i],y);
        // cerr<<"??"<<i<<' '<<y<<endl;
    st1[0][x]=max(st1[0][x],y);
    st2[0][b[x]]=max(st2[0][b[x]],y);
    forl(j,1,8)
    {
        forl(i,max(1,x-pw(j)+1),x)
            st1[j][i]=max(st1[j][i],y);
        forl(i,max(1,b[x]-pw(j)+1),b[x])
            st2[j][i]=max(st2[j][i],y);
    }
}
ll query(ll l,ll r)
{
    if(b[l]==b[r])
    {
        ll LG=lg[r-l+1];
        // cerr<<"<"<<st1[l][LG]<<','<<st1[r-pw(LG)+1][LG]<<endl;
        return max(st1[LG][l],st1[LG][r-pw(LG)+1]);
    }
    ll maxn=max(suf[l],pre[r]);
    // cerr<<"<;;;"<<l<<' '<<r<<' '<<suf[l]<<" "<<pre[r]<<endl;
    if(b[l]+1<=b[r]-1)
    {
        ll LG=lg[b[r]-b[l]-1];
        maxn=max(maxn,max(st2[LG][b[l]+1],st2[LG][b[r]-1-pw(LG)+1]));
    }
    return maxn;
}
ll sz[200010];
//tulpa
void _clear(){}
void solve()
{
    _clear();
    cin>>n>>m>>Q;
    sqn=400;
    sqm=500;
    forl(i,1,n)
        cin>>a[i],
        rk[i]=vc[a[i]].size(),
        vc[a[i]].pb(i),
        c[a[i]]++;
    forl(i,1,m)
        cin>>l[i]>>r[i],
        vl[l[i]].pb({r[i],i});
    forl(i,1,Q)
    {
        cin>>x>>y>>z,
        q[z].pb({x,y,i});
        // if(c[z]<sqn)
            // v[z].pb({x,y,i});
    }
    forl(i,1,n)
        if(c[i]>=sqn)
            big.pb(i);
    
    forl(i,1,m)
    {
        L[i]=R[i-1]+1,R[i]=min(sqm*i,m);
        forl(j,L[i],R[i])
            b[j]=i;
        E=i;
        if(R[i]==m)
            break;
    }
    for(auto i:big)
    {
        vis[i]=1;
        if(!q[i].size())
            continue;
        forl(j,1,n)
            pre[j]=pre[j-1]+(a[j]==i);
        forl(j,1,E)
            maxn[j]=0;
        forl(j,1,m)
            d[j]=pre[r[j]]-pre[l[j]-1];
        forl(j,1,E)
            forl(k,L[j],R[j])
                maxn[j]=max(maxn[j],d[k]);
        for(auto j:q[i])
        {
            ll A=0;
            if(b[j.l]==b[j.r])
            {
                forl(k,j.l,j.r)
                    A=max(A,d[k]);
                ans[j.id]=A;
                continue;
            }
            forl(k,j.l,R[b[j.l]])
                A=max(A,d[k]);
            forl(k,L[b[j.r]],j.r)
                A=max(A,d[k]);
            forl(k,b[j.l]+1,b[j.r]-1)
                A=max(A,maxn[k]);
            ans[j.id]=A;
        }
    }
    // return ;
    forl(i,1,n)
        pre[i]=0;
    forl(i,1,m)
    {
        L[i]=R[i-1]+1,R[i]=min(sqm*i,m);
        forl(j,L[i],R[i])
            b[j]=i;
        E=i;
        if(R[i]==m)
            break;
    }
    // forl(i,1,E)
    //     cerr<<L[i]<<' '<<R[i]<<endl;
    forl(i,1,Q)
        nR[i]=-1;
    forl(i,1,n)
        sz[i]=vc[a[i]].size();
    forl(i,1,n)
    {
        for(auto j:vl[i])
            // cerr<<j.x<<' '<<j.y<<endl,
            add(j.y,j.x);
        if(c[a[i]]>=sqn)
            continue;
        for(auto j:q[a[i]])
        {
            ll now=query(j.l,j.r);
            // cerr<<j.l<<' '<<j.r<<' '<<now<<endl;
            while(nR[j.id]+1<sz[i] && vc[a[i]][nR[j.id]+1]<=now)
                nR[j.id]++;
            ans[j.id]=max(ans[j.id],nR[j.id]-rk[i]+1);
            // cerr<<j.id<<' '<<rk[i]<<' '<<nR[j.id]<<endl;
        }
    }
    forl(i,1,Q)
        cout<<ans[i]<<endl;
}
```
:::
