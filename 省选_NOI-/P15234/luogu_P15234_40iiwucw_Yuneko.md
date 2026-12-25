考虑没障碍咋做，容易 dp：$f_{i,0/1/2/3}$ 表示考虑到第 $i$ 列，只放 L 使得结尾状态为 $00/01/10/11$ 的方案数（钦定空的都填 $1 \times 1$ 的块）。

容易 dp，有障碍物把对应部分扣掉就好了，然后矩阵快速幂优化一下 dp 就做完了。

:::info[参考代码]
```cpp
//xw
ll n,m;
pii a[100010];
struct node{
    ll n,m;
    ll a[30][30];
    node(ll x,ll y)
    {
        n=x,m=y;
        forl(i,0,n)
            forl(j,0,m)
                a[i][j]=0;
    }
    node friend operator * (node x,node y)
    {
        node z(x.n,y.m);
        forl(i,1,x.n)
            forl(j,1,x.m)
                if(x.a[i][j])
                    forl(k,1,y.m)
                        z.a[i][k]=(z.a[i][k]+x.a[i][j]*y.a[j][k])%mod;
        return z;
    }
};
//st
/*
0
0

0
1

1
0

1
1
*/
node Pw(4,4);
void _init()
{
    Pw.a[1][1]=1;
    Pw.a[1][2]=1;
    Pw.a[1][3]=1;
    Pw.a[1][4]=2;
    Pw.a[2][1]=1;
    Pw.a[2][2]=0;
    Pw.a[2][3]=0;
    Pw.a[2][4]=1;
    Pw.a[3][1]=1;
    Pw.a[3][2]=0;
    Pw.a[3][3]=0;
    Pw.a[3][4]=1;
    Pw.a[4][1]=1;
    Pw.a[4][2]=0;
    Pw.a[4][3]=0;
    Pw.a[4][4]=0;
}
ll x,y;
ll g[5];
map<ll,ll>mp;
void _clear(){}
void solve()
{
    _clear();
    cin>>n>>m;
    forl(i,1,m)
        cin>>x>>y,
        mp[y]|=pw(2-x);
    node f(1,4);
    f.a[1][1]=1;
    // f.a[1][2]=1;
    // f.a[1][3]=1;
    // f.a[1][4]=2;
    // if(n==1)
    // {
    //     cout<<1<<endl;
    //     return ;
    // }
    // n--;
    // while(n)
    // {
    //     if(n&1)
    //         f=f*Pw;
    //     Pw=Pw*Pw;
    //     n>>=1;
    // }
    ll L=1;
    if(!mp[n])
        mp[n]=0;
    for(auto i:mp)
    {
        // if(i.x==1)
        //     continue;
        ll len=i.x-L;
        _init();
        while(len)
        {
            if(len&1)
                f=f*Pw;
            Pw=Pw*Pw;
            len>>=1;
        }
        if(1)
        {
            forl(j,1,4)
                g[j]=0;
            forl(j,1,4)
            {
                if((j-1)&i.y)
                    f.a[1][j]=0;
                else
                    add(g[((j-1)|i.y)+1],f.a[1][j]);
            }
            forl(j,1,4)
                f.a[1][j]=g[j];
        }
        // forl(j,1,4)
        //     cout<<f.a[1][j]<<' ';
        // cout<<endl;
        L=i.x;
    }
    ll ans=0;
    forl(i,1,4)
        add(ans,f.a[1][i]);
    cout<<ans%mod<<endl;
}
```
:::
