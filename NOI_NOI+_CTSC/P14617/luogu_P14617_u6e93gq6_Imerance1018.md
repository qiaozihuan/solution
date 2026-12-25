感觉根本没有紫啊，为什么做不出来呢？

询问 $2$ 是简单的，考虑把每个类别都写成 $y=kx+b$ 的形式，每次相当于全局乘和全局加。由于操作一定可逆，考虑记录全局标记，然后新加一类 $i$ 时，更新 $k_i$ 和 $b_i$。

询问 $3$ 与询问 $2$ 分开做。不难注意到位置 $x$ 只会经历最多 $O(\log V)$ 次乘 $2$，考虑枚举所有乘 $2$ 的操作，假如相邻两个乘 $2$ 操作之间加操作的总量 $>x$，则答案就在它们之间，可以二分找到。注意当 $x=0$ 时会退化成暴力，直接全局二分即可。时间复杂度 $O(q(\log q + \log V))$。

::::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,a,b) for(int i=(a);i<=(int)(b);i++)
#define per(i,a,b) for(int i=(a);i>=(int)(b);i--)
using namespace std;
const int N=3e5+10,mod=1e9+7;
int qpow(int x,int y)
{
    int res=1;
    for(;y;y>>=1,x=x*x%mod)
        if(y&1) res=res*x%mod;
    return res;
}
int n,Q;
int pre[N],tt,pos[N];
int k[N],b[N],ck=1,cb;
int getval(int l,int r,int v)
{
    int L=l,R=r,res=0;
    while(L<=R)
    {
        int mid=(L+R)>>1;
        if(pre[r]-pre[mid-1]>v) res=mid,L=mid+1;
        else R=mid-1;
    }
    return res;
}
int get(int x)
{
    if(!n) return 0;
    if(pre[n]-pre[pos[tt]]>x) return getval(pos[tt]+1,n,x);
    else x-=(pre[n]-pre[pos[tt]]);
    per(i,tt,1)
    {
        if(x&1) return pos[i];
        if(!x) return getval(1,pos[i],x);
        x>>=1;
        if(pre[pos[i]]-pre[pos[i-1]]>x) return getval(pos[i-1]+1,pos[i]-1,x);
        x-=pre[pos[i]]-pre[pos[i-1]];
    }
    return 0;
}
signed main()
{
  //  freopen("hotel2.in","r",stdin);
 // freopen("hotel.out","w",stdout);
    cin>>Q;
    k[0]=1;
    while(Q--)
    {
        int opt;
        cin>>opt;
        if(opt==1)
        {
            n++;
            int x; cin>>x;
            if(x)
            {
                pre[n]=pre[n-1]+x,cb=(cb+x)%mod;
                k[n]=qpow(ck,mod-2),b[n]=(mod-1ll*k[n]*cb%mod)%mod;
            }
            else
            {
                pre[n]=pre[n-1],pos[++tt]=n,ck=2ll*ck%mod,cb=2ll*cb%mod;
                k[n]=2ll*qpow(ck,mod-2)%mod,b[n]=(mod-1ll*qpow(ck,mod-2)*(cb-1)%mod)%mod;
            }
        }
        else if(opt==2)
        {
            int x,v; cin>>x>>v; v--;
            int vl=(k[x]*v+b[x])%mod;
            cout<<(ck*vl+cb)%mod<<"\n";
        }
        else
        {
            int x; cin>>x;
            cout<<get(x)<<"\n";
        }
    }
    return 0;
}
``````
::::
