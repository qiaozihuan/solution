### 思路

注意到这个人一定向右打死一些怪物，随后掉头打死左边一些怪物，再循环。因此设 $l,r$ 表示左、右第一个未被打死怪物编号，没有则为 $0,n+1$。初始时二分找到。我们在这里开始一个循环，记录当前行走方向。如果两侧目前都打不死直接退出或者当前方向没有怪物直接退出。考虑当前行走方向，为左就先走到 $x_l$，为右就先走到 $x_r$。如果用完时间直接退出。随后考虑第一个未被打死的怪物（不考虑时间限制），以右侧为例，需要 $b+s_{i-1}-s_{r-1}\lt a_i\iff a_i-s_{i-1}\gt b-s_{r-1}$，其中 $s_i=\sum_{j=1}^i a_j$，使用 ST 表 + 二分找到即可。如果不存在，这个人一定会一直向右走，二分找到最后可以打死的怪物输出答案即可；反之一定是遇到了这个怪物或者用完时间，分类讨论并更新即可。左边是类似的。随后置方向为相反并回到循环开始。

上述过程的复杂度是 $O(\log n+C\log n)$，其中 $C$ 是循环次数，和左右转向次数同阶（相差常数）。考虑分析 $C$ 的量级。$C$ 一定和两侧打死一段怪物的次数同阶，因为每两轮一定至少打死一段怪物，否则一定已经退出。考虑右侧贡献，左侧同理。我们可以假设上一次已经在右侧打死过最大攻击力为 $k$ 的怪物。那么这个人打死怪物前攻击力一定不低于 $k$，打死后攻击力不低于 $2k$。考虑这次第一个打不死的怪物，其攻击力一定大于这个人的攻击力，也就大于 $2k$。这个怪物要么是这一侧打死的最后一只怪物，要么在其后某一次被打死。忽略第一种情况（只会少常数贡献），因此每次这个人在右侧打死一段怪物后，这一侧 $k$ 至少翻倍。因此在右侧打死一段怪物的次数一定是 $O(\log V)$（可以低于）。因此这样是 $O(n\log n+q\log n\log V)$ 的。

考场上止步于此，本地测样例最慢约 $0.83s\sim0.86s$。

但是这样不一定可以通过，因此考虑优化。我们设 $f_i$ 表示这个人攻击力为 $a_i$ 且从怪物 $i$ 开始向右打时第一个打不死的怪物位置（打不死同样记作 $n+1$）。处理 $f$ 的过程可以使用上述 ST 表 + 二分或者直接暴力跳，复杂度同下是正确的。左侧同理设 $g_i$。这样我们向右打一段怪物时不断跳 $f$。由于 $f_i$ 考虑的是攻击力正好 $a_i$ 的情况，所以可能会比实际情况少一些，因此需要多次跳。这样我们每次跳 $f$ 的复杂度是 $O(1)$，同上分析可知总共至多跳 $O(\log n)$ 次 $f$，左侧同理。因此总复杂度为 $O(n\log V+q\log V)$。

### 代码

:::warning[真的要查看代码吗？]
```cpp
#include <bits/stdc++.h>
using namespace std;
int C,t,n,q,a[500005],x[500005];
long long s[500005];
int f[500005],f2[500005];
signed main()
{
    ios::sync_with_stdio(0),cin.tie(0);
    cin>>C>>t;
    while(t--)
    {
        cin>>n>>q;
        for(int i=1;i<=n;i++)
            cin>>a[i],s[i]=s[i-1]+a[i];
        for(int i=1;i<=n;i++)
            cin>>x[i];
        f[n]=n+1;
        for(int i=n-1;i>=1;i--)
        {
            long long cur=2*a[i];
            f[i]=i+1;
            while(f[i]<=n&&cur>=a[f[i]])
                cur+=s[f[f[i]]-1]-s[f[i]-1],f[i]=f[f[i]];
        }
        f2[1]=0;
        for(int i=2;i<=n;i++)
        {
            long long cur=2*a[i];
            f2[i]=i-1;
            while(f2[i]>=1&&cur>=a[f2[i]])
                cur+=s[f2[i]]-s[f2[f2[i]]],f2[i]=f2[f2[i]];
        }
        // cout<<"section1"<<endl;
        while(q--)
        {
            long long b;
            int y;
            long long t;
            cin>>b>>y>>t;
            int l=upper_bound(x+1,x+n+1,y)-x-1;
            int r=l+1;
            for(int dir=1;t>0;dir=-dir)
            {
                // cout<<"now "<<y<<", time "<<t<<", strength "<<b<<", dir="<<dir<<", l="<<l<<", r="<<r<<endl;
                if((l==0||b<a[l])&&(r==n+1||b<a[r]))
                    break;
                if((dir==1&&r==n+1)||(dir==-1&&l==0))
                    break;
                t-=(dir==1?x[r]-y:y-x[l]);
                y=x[dir==1?r:l];
                if(t<0)
                    break;
                if(dir==1)
                {
                    if(b<a[r])
                        continue;
                    int ret=r+1;
                    b+=a[r];
                    if(r<n)
                    {
                        t-=x[r+1]-x[r];
                        y=x[r+1];
                    }
                    if(t<0)
                        break;
                    // cout<<"def "<<r<<endl;
                    while(ret<=n&&f[ret]<=n&&b>=a[ret]&&t>=x[f[ret]]-x[ret])
                        //cout<<"def["<<ret<<","<<f[ret]-1<<"], jmp"<<x[f[ret]]<<endl,
                        b+=s[f[ret]-1]-s[ret-1],t-=x[f[ret]]-x[ret],y=x[f[ret]],ret=f[ret];
                    r=ret;
                    // cout<<"timlst"<<t<<endl;
                    if(ret==n+1)
                    {
                        t=0;
                        break;
                    }
                    if(b>=a[ret])
                    {
                        // max go y+t
                        int ri=(f[ret]<=n||x[n]>y+t?upper_bound(x+ret,x+(f[ret]<=n?f[ret]+1:f[ret]),y+t)-x-1:n);
                        b+=s[ri]-s[ret-1];
                        t=0;
                        break;
                    }
                }
                else
                {
                    if(b<a[l])
                        continue;
                    int ret=l-1;
                    b+=a[l];
                    if(l>1)
                    {
                        t-=x[l]-x[l-1];
                        y=x[l-1];
                    }
                    if(t<0)
                        break;
                    while(ret>=1&&f2[ret]>=1&&b>=a[ret]&&t>=x[ret]-x[f2[ret]])
                        b+=s[ret]-s[f2[ret]],t-=x[ret]-x[f2[ret]],y=x[f2[ret]],ret=f2[ret];
                    l=ret;
                    if(ret==0)
                    {
                        t=0;
                        break;
                    }
                    if(b>=a[ret])
                    {
                        // min go y-t
                        int le=(f2[ret]>=1||x[1]<y-t?lower_bound(x+(f2[ret]>=1?f2[ret]:f2[ret]+1),x+ret+1,y-t)-x:1);
                        b+=s[ret]-s[le-1];
                        t=0;
                        break;
                    }
                }
            }
            cout<<b<<" ";
        }
        cout<<"\n";
    }
}
```
:::
