首先题目给出了如下的染色方式：
![](https://cdn.luogu.com.cn/upload/image_hosting/5lz7r5rv.png)

接下来我们把周围四个点再染一遍色，能得到下图：
![](https://cdn.luogu.com.cn/upload/image_hosting/ehla9pk8.png)

其等价于给一个更大的十字上的五个点各染色一次，即：
![](https://cdn.luogu.com.cn/upload/image_hosting/v06eetqq.png)

接下来我们拿着这个更大的十字进行同样的操作，在边上的四个点也用大的十字染色一次，得到：
![](https://cdn.luogu.com.cn/upload/image_hosting/n6fozrpl.png)

此时会有两个点超出边界，与对应的点抵消。所以最后只相当于给最开始操作的中心点染色。注意到每个十字的大小为 $2^n$，又因为题目中给出的矩阵大小为 $2^n$，所以，我们可以通过扩展 $n-1$ 十字最后一定能做到与只对一个点染色的等价操作。

如果我们将上述过程用递归实现，时间复杂度为 $O(4^n5^{2^{n-1}})$，可以得到 $35$ 分的好成绩。

### Code
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e5+1e4,M=1e3+1e2;
ll k;
ll n;
ll a[M*4][M*4];
bool flag[M*4][M*4];
ll res;
void work(ll x,ll y,ll tim)
{
    if(tim==-1)
    {
        ll xx,yy;
        if(x<0)xx=n-((-x)%n);
        else xx=x%n;;
        if(xx==0)xx+=n;
        if(y<0)yy=n-((-y)%n);
        else yy=y%n;;
        if(yy==0)yy+=n;
        if(flag[xx][yy])flag[xx][yy]=false,res--;
        else flag[xx][yy]=true,res++;
        return ;
    }
    ll p=pow(2,tim);
    work(x,y,tim-1);
    work(x+p,y,tim-1);
    work(x-p,y,tim-1);
    work(x,y-p,tim-1);
    work(x,y+p,tim-1);
}
signed main()
{
    cin>>k;
    n=pow(2,k);
    for(ll i=1;i<=n;i++)
        for(ll j=1;j<=n;j++)
            cin>>a[i][j];
    for(ll i=1;i<=n;i++)
        for(ll j=1;j<=n;j++)
            if(a[i][j])
                work(i,j,k-2);
    cout<<res<<"\n";
    for(ll i=1;i<=n;i++)
        for(ll j=1;j<=n;j++)
            if(flag[i][j])cout<<i-1<<" "<<j-1<<"\n";
}
```

其 TLE 的原因在于递归太多次，染色的点指数性增长，但有很多的点又是染偶数次，即相当于没有染色。

如果我们在递归过程中及时把这些不需要染色的点删去，使其不再递归，这样可以大大减少时间复杂度，其时间复杂度可以化为 $O(n4^n)$，符合数据范围。

#### Code
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<ll,ll> PLL;
#define x first
#define y second
const ll N=1e5+1e4,M=1e3+1e2,K=16*M*M;
ll k;
ll n;
ll a[M*3][M*3];
bool flag[M*3][M*3];
ll res;
PLL q[K];//存储要递归的点
ll bigg;//记录递归的十字的半径长度
ll cnt;
ll vist[M*3][M*3];
//记录某个点是否需要递归染色
signed main()
{
    cin>>k;
    n=pow(2,k);
    for(ll i=1;i<=n;i++)
        for(ll j=1;j<=n;j++)
            cin>>a[i][j];
    bigg=k-1;
    for(ll i=1;i<=n;i++)
        for(ll j=1;j<=n;j++)
            if(a[i][j])
            {
                vist[i][j]=1;
                q[++cnt].x=i,q[cnt].y=j;
            }
    while(bigg)//当bigg=0时，半径长度为1，就是最开始的十字
    {
        bigg--;
        ll w=pow(2,bigg);
        for(ll i=1;i<=cnt;i++)
        {
            ll xx,yy;
            
            xx=(q[i].x+w)%n,yy=q[i].y;
            if(xx==0)xx=n;
            //保证1<=xx<=n，下面同理
            vist[xx][yy]=1-vist[xx][yy];
            //即染变不染，不染变染
            
            xx=(q[i].x-w+n)%n;
            if(xx==0)xx=n;
            vist[xx][yy]=1-vist[xx][yy];
            
            xx=q[i].x,yy=(q[i].y+w)%n;
            if(yy==0)yy=n;
            vist[xx][yy]=1-vist[xx][yy];
            
            yy=(q[i].y-w+n)%n;
            if(yy==0)yy=n;
            vist[xx][yy]=1-vist[xx][yy];
        }
        cnt=0;
        for(ll i=1;i<=n;i++)
            for(ll j=1;j<=n;j++)
                if(vist[i][j])q[++cnt].x=i,q[cnt].y=j;
    }
    cout<<cnt<<"\n";
    for(ll i=1;i<=cnt;i++)
        cout<<q[i].x-1<<" "<<q[i].y-1<<"\n";
}
```
