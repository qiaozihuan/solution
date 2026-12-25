没挂分的话就场切了。

考虑每个点最左边能到的 $l_i$，最右边的 $r_i$。考虑每次选 $r$ 快步向后跳，称跳到的点为跳点。对于非起点和终点的跳点，显然有 $i-r_{l_i}\le1$，要不然会有多个选择。显然必须要有恰好一个跳点 $i-r_{l_i}=1$。写了写，发现这并不是充分的。对于等于一的跳点的上一个位置，再钦定这个位置不能囊括到上一跳点的上一个位置即可。手玩一下发现是充要的。考虑简单递推求出每个点之前出现过等于一，和没出现过或者他是起点这三种情况的方案数，然后将它作为终点的上一个跳点求答案即可。可以做到 $O(n)$。

放一个赛后自己实现的代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
int C,T,n,lr[2000010][2],mp[2000010],f[2000010][2],g[2000010];
ll d,a[2000010],ans=0;
int main()
{
    cin>>C>>T;
    while(T--)
    {
        cin>>n>>d;
        ans=0;
        for(int i=1;i<=n;i++)
        cin>>a[i],mp[i]=f[i][0]=f[i][1]=g[i]=0;
        for(int i=1;i<=n;i++)
        {
            int l=1,r=i;
            while(l<r)
            {
                int mid=l+r>>1;
                if(a[i]-a[mid]<=d)
                r=mid;
                else
                l=mid+1;
            }
            lr[i][0]=l;
            mp[lr[i][0]]++;
            l=i,r=n;
            while(l<r)
            {
                int mid=l+r+1>>1;
                if(a[mid]-a[i]<=d)
                l=mid;
                else
                r=mid-1;
            }
            lr[i][1]=l;
        }
        for(int i=1;i<=n;i++)
        {
            if(lr[i][1]!=i)
            g[lr[i][1]]++;
            for(int op=0;op<=1;op++)
            {
                int cnt=i-lr[lr[i][1]][0],chk=lr[i][0]==lr[i-1][0];
                if(i==lr[i][1])
                break;
                if(cnt>=2)
                break;
                if(cnt==0)
                f[lr[i][1]][op]+=f[i][op]+g[i]*(op==0);
                else if(op==0)
                {
                    if(chk)
                    f[lr[i][1]][1]+=f[i][0];
                    f[lr[i][1]][1]+=g[i];
                }
            }
        }
        for(int i=1;i<=n;i++)
        {
            for(int op=0;op<=1;op++)
            {
                if(op==0)
                {
                    if(lr[i][0]==lr[i-1][0])
                    ans+=1ll*f[i][op]*(mp[i-1]-(lr[i-1][0]==i-1)-(lr[i][0]==i-1));
                    ans+=1ll*g[i]*(mp[i-1]-(lr[i-1][0]==i-1)-(lr[i][0]==i-1));
                }
                else
                ans+=1ll*f[i][op]*(mp[i]-(lr[i][0]==i));
            }
        }
        cout<<ans<<'\n';
    }
    return 0;
}
```
