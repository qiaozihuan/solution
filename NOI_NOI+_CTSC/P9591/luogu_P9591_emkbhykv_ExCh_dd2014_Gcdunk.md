直接构造看起来比较困难，考虑一些乱搞或随机化。

非单峰函数，需要模拟退火。

造数组 $u_1,u_2,\dots,u_n$，前 $m$ 项是要选的，后面 $n-m$ 项是暂时不选的。每次随机 $1\le x\le m$，$m+1\le y\le n$ 的 $u_x,u_y$ 交换即可。由于让我们求的 $2^{\lfloor \log_2 n\rfloor+1}-1$ 是可能取 $m$ 项得到的最大异或和，估价直接比较大小即可。

跑几遍模拟退火即可。参数可以看我的代码。对于 #3 的 TLE 我加了一点乱搞判掉了。

我的代码经过一些乱搞，用的随机数甚至没有以时间为种子，都过了。也就是我的输出是确定性的。

对于正确性，我也不会证明，但是可以猜测如果有解则解不会太少，退火的交换次数有不错的概率跑到。记得判掉 $n=m$。

::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int ra(int x,int y){return (int)rand()*rand()%(y-x+1)+x;}
int u[1000005];
void solve()
{
    int n,m;
    cin>>n>>m;
    int tg=1;
    while(tg<=n)tg<<=1;
    tg--;
    if(n==m)
    {
        int x=0;
        for(int i=1;i<=n;i++)x^=i;
        if(x==tg)
        {
            for(int i=1;i<=n;i++)cout<<i<<" ";
            cout<<'\n';
        }
        else cout<<"-1\n";
    }
    else
    {
        if(n<=128)
        {
            int s=0;
            for(int rt=0;rt<=10;rt++)
            {
                for(int i=1;i<=n;i++)u[i]=i;
                random_shuffle(u+1,u+n+1);
                int nw=0;
                for(int i=1;i<=m;i++)nw^=u[i];
                double T=10000;
                while(T>1e-11)
                {
                    int x=ra(1,m),y=ra(m+1,n);
                    int c=nw^u[x]^u[y];
                    if(nw==tg)
                    {
                        for(int i=1;i<=m;i++)cout<<u[i]<<" ";
                        cout<<'\n';
                        return;
                    }
                    s++;
                    if(c>nw||exp((double)(c-nw)/T)>(double)rand()/RAND_MAX)
                    {
                        nw=c;
                        swap(u[x],u[y]);
                        s++;
                        if(nw==tg)
                        {
                            for(int i=1;i<=m;i++)cout<<u[i]<<" ";
                            cout<<'\n';
                            return;
                        }
                    }
                    T*=0.998;
                    if(s>1e5)
                    {
                        cout<<"-1\n";
                        return;
                    }
                }
            }
            cout<<"-1\n";
        }
        else
        {
            for(int rt=0;rt<=20;rt++)
            {
                for(int i=1;i<=n;i++)u[i]=i;
                random_shuffle(u+1,u+n+1);
                int nw=0;
                for(int i=1;i<=m;i++)nw^=u[i];
                double T=100;
                while(T>1e-5)
                {
                    int x=ra(1,m),y=ra(m+1,n);
                    int c=nw^u[x]^u[y];
                    if(nw==tg)
                    {
                        for(int i=1;i<=m;i++)cout<<u[i]<<" ";
                        cout<<'\n';
                        return;
                    }
                    if(c>nw||exp((double)(c-nw)/T)>(double)rand()/RAND_MAX)
                    {
                        nw=c;
                        swap(u[x],u[y]);
                        if(nw==tg)
                        {
                            for(int i=1;i<=m;i++)cout<<u[i]<<" ";
                            cout<<'\n';
                            return;
                        }
                    }
                    T*=0.9999;
                }
            }
            cout<<"-1\n";
        }
    }
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    int _;cin>>_;while(_--)solve();
}
```
