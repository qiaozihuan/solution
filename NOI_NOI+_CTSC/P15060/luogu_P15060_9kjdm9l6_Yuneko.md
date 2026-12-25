手玩一下可以发现若一种方案是合法的当且仅当：

- 所有的车的位置单调不增或单调不减。
- 若相邻两行都有车，则这两个车一定在相邻两列。
- 若相邻两列都有车，则这两个车一定在相邻两行。

那么接下来是一个很经典的 dp，$f_{i,j,0/1}$ 表示目前考虑到第 $i$ 行，选/没选 $(i,j)$ 这颗棋子的方案数。

转移可以看代码。

```cpp
ll n,m;
string x;
bool a[3010][3010];
ll f[3010][3010][2];
ll g[3010];
void solve()
{
    cin>>n>>m;
    n+=2,m+=2;
    forl(i,0,n+1)
        forl(j,0,m+1)
            forl(k,0,1)
                f[i][j][k]=0;
    forl(i,0,m+1)
        g[i]=0;
    forl(i,0,n+1)
        forl(j,0,m+1)
            a[i][j]=0;
    forl(i,2,n-1)
    {
        cin>>x;
        forl(j,2,m-1)
            a[i][j]=x[j-2]-'0';
    }
    forl(i,1,n)
    {
        forl(j,1,m)
            f[i][j][1]=a[i][j];
        forl(j,1,m)
        {
            if(a[i][j])
                add(f[i][j][1],f[i-1][j-1][1]),
                add(f[i][j][1],g[j-2]);
            add(f[i][j][0],f[i-1][j][0]+f[i-1][j][1]);
        }
        forl(j,1,m)
            g[j]=(g[j-1]+f[i][j][0])%mod;
    }
    ll ans=0;
    forl(i,1,m)
        add(ans,f[n][i][0]+f[n][i][1]);
    
    forl(i,0,m+1)
        g[i]=0;
    forl(i,0,n+1)
        forl(j,0,m+1)
            forl(k,0,1)
                f[i][j][k]=0;
    forl(i,1,n)
    {
        forl(j,1,m)
            f[i][j][1]=a[i][j];
        forl(j,1,m)
        {
            if(a[i][j])
                add(f[i][j][1],f[i-1][j+1][1]),
                add(f[i][j][1],g[j+2]);
            add(f[i][j][0],f[i-1][j][0]+f[i-1][j][1]);
        }
        forr(j,m,1)
            g[j]=(g[j+1]+f[i][j][0])%mod;
    }
    
    forl(i,1,m)
        add(ans,f[n][i][0]+f[n][i][1]);

    ll S=0;
    forl(i,1,n)
        forl(j,1,m)
            S+=a[i][j];
    add(ans,-S+1);
    cout<<ans<<endl;
}
```
