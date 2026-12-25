初看这道题，不知道怎么在有重复的情况下合法。
思考了一会儿，发现只需要选完公共部分选不公共部分时，还没选完，就一定有一种已经选完。

自然的想到一个 $13$ 个人，用 $13$ 个位置的做法。
就是分别是 $0 \sim 12$，每种缺一个。

我们将两个一组，三个一组，六个一组，十二个一组同样的做，就可以得出好多种方法。
|  人数 |位置数  |
|:-:|:-:|
|  13 |  13 |
|  14 | 7  |
|  15 | 5  |
|  16 | 4  |
| 18  |  3 |
|  12 | 1  |

先讲拼起来的方法：就是一个完全背包DP。

交上去应该是 $60$ 分出头。

我们注意到这是空一个，那么可以空多个吗？

当然可以。

注意一下空多个的时候分组数要选对，不然没有什么用。

可以就是加一个就看一下能不能将所有情况跑完。

这里提供一组可以的。

|  人数  |  位置数  |
|:-:|:-:|
|  28 |  16 |
|  15 | 18 |
|  35 | 21  |

分别是空两个并且两个一组、空两个三个一组和空三个三个一组。

然后就过了。

##### Code:
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=55;
const int inf=1e9;
int ct,now=-1,f[N],w[N],v[N],from[N];
vector <int> ans[N];
void calc(int x)
{
    if(x==1)
    {
        for(int i=1;i<=12;i++) ans[ct+1].push_back(now+i);
        ct++;now+=12;
    }
    else if(x==28)
    {
        for(int i=1;i<=2;i++)
        {
            int cnt=ct;
            for(int j=1;j<=8;j++)
                for(int k=j+1;k<=8;k++)
                {
                    cnt++;
                    for(int t=1;t<=8;t++)
                        if(t!=j&&t!=k) ans[cnt].push_back(now+t);
                }
            now+=8;
        }
        ct+=x;
    }
    else if(x==15)
    {
        for(int i=1;i<=3;i++)
        {
            int cnt=ct;
            for(int j=1;j<=6;j++)
                for(int k=j+1;k<=6;k++)
                {
                    cnt++;
                    for(int t=1;t<=6;t++)
                        if(t!=j&&t!=k) ans[cnt].push_back(now+t);
                }
            now+=6;
        }
        ct+=x;        
    }
    else if(x==35)
    {
        for(int i=1;i<=3;i++)
        {
            int cnt=ct;
            for(int j=1;j<=7;j++)
                for(int k=j+1;k<=7;k++)
                    for(int l=k+1;l<=7;l++)
                    {
                        cnt++;
                        for(int t=1;t<=7;t++)
                            if(t!=j&&t!=k&&t!=l) ans[cnt].push_back(now+t);
                    }
            now+=7;
        }
        ct+=x;
    }
    else if(12%(x-1)==0)
    {
        for(int i=1;i<=12/(x-1);i++)
        {
            for(int j=1;j<=x;j++)
            {
                for(int k=1;k<=x;k++)
                    if(j!=k) ans[ct+j].push_back(now+k);
            }
            now+=x;
        }
        ct+=x;
    }
}
int main()
{
    int n,m;cin>>n;m=n;
    w[1]=13,v[1]=13;
    w[2]=7,v[2]=14;
    w[3]=5,v[3]=15;
    w[4]=4,v[4]=16;
    w[5]=3,v[5]=18;
    w[6]=1,v[6]=12;
    w[7]=28,v[7]=16;
    w[8]=15,v[8]=18;
    w[9]=35,v[9]=21;
    for(int i=1;i<=m;i++) f[i]=inf;
    for(int i=1;i<=9;i++)
        for(int j=0;j<=n;j++)
            if(f[j+w[i]]>f[j]+v[i]) f[j+w[i]]=f[j]+v[i],from[j+w[i]]=w[i];
    while(m) {calc(from[m]);m-=from[m];}
    for(int i=1;i<=n;i++)
    {
        for(int j=0;j<12;j++)
            cout<<ans[i][j]<<" ";
        cout<<'\n';
    }
}
```
[AC记录](https://www.luogu.com.cn/record/300210185)
