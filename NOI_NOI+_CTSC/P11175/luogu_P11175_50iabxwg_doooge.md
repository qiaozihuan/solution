# 介绍
在一般情况下，单次求解离散对数使用 BSGS 算法可以做到 $O(\sqrt{P})$ 的时间复杂度。但是当 $P$ 和底数均固定时，我们可以在 $O(\dfrac{P^{0.75}}{\sqrt{\log P}})$ 的时间内预处理，在 $O(\log P)$ 的时间复杂度内查询。

# 算法流程

我们设 $a$ 在底数为原根 $g$ 模数为 $P$ 的情况下的原根为 $\log a$。

我们有性质 $\log ab\equiv\log a+\log b\pmod {P-1}$，简单证明一下就是因为 $ab\equiv g^{\log ab}\equiv a\times b\equiv g^{\log_a+\log b}\pmod P$，而由于 $g$ 是原根，所以 $\log ab\equiv \log a+\log b\pmod {P-1}$。

那么，我们可以先预处理出所有的 $\log 1,\cdots ,\log \sqrt{P}$。由于上面的性质，我们只要求解 $\dfrac{\sqrt{P}}{\log P}$ 个质数即可。

这一部分每个数使用 BSGS 求解，假设块长为 $B$，那么预处理 $g^1,\cdots g^{B}$ 是 $O(B)$ 的，查询一次是 $O(\dfrac{P}{B})$ 的，最终复杂度 $O(B+\dfrac{P\sqrt{P}}{B\log P})$。取 $B=\sqrt{\dfrac{P\sqrt{P}}{\log P}}$，即可做到 $O(\dfrac{P^{0.75}}{\sqrt{\log P}})$。

那么处理完之后，如何查询呢？

我们假设查询的是 $x$。我们设 $q=\lfloor\dfrac{P}{x}\rfloor,r=P\bmod x$。

如果 $x\le \sqrt{P}$ 直接返回预处理的值。

否则 $q\le \sqrt{P}$，我们有关系 $P=xq+r$，移项再去对数可以得到 $\log x\equiv\log (P-r)-\log q\equiv \log(P-1)+\log r-\log q\pmod {P-1}$。$\log (P-r)$ 可以递归处理，$\log q$ 可以直接查表。$\log(P-1)$ 可以预处理。

第二个关系是 $P=x(q+1)-x+r$，再次移项可以得到 $\log x+\log (q+1)\equiv\log (P+x-r)\pmod {P-1}$，得到 $\log x\equiv\log (x-r)-\log (q+1)\pmod {P-1}$。

由于 $\min(r,x-r)\le \dfrac{x}{2}$，所以每次这两个计算方法必有一个可以减半 $x$。

最后就是 $O(\log P)$ 的。

# 代码

:::success[AC 代码]
```cpp
 #include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5;
int len,p,g,now,lg[N],tjx,G[N],glen,siz,prime[N],cnt;
bool flag[N];
unordered_map<int,int>mp;
int fpow(int a,int b)
{
    int mul=1;
    while(b)
    {
        if(b&1)mul=mul*a%p;
        a=a*a%p;
        b>>=1;
    }
    return mul;
}
int find(int b)
{
    if(b==1)return 0;
    int inv=fpow(b,p-2);
    for(int i=1;i<=glen;i++)if(mp.count(G[i]*inv%p))return i*len-mp[G[i]*inv%p];
    return -1;
}
void init()
{
    memset(flag,true,sizeof(flag));
    lg[1]=0;
    for(int i=2;i<=siz;i++)
    {
        if(flag[i])
        {
            prime[++cnt]=i;
            lg[i]=find(i);
        }
        for(int j=1;j<=cnt&&prime[j]*i<=siz;j++)
        {
            flag[i*prime[j]]=false;
            lg[i*prime[j]]=(lg[i]+lg[prime[j]])%(p-1);
            if(i%prime[j]==0)break;
        }
    }
}
int log(int x)
{
    if(x<=siz)return lg[x];
    int q=p/x,r=p%x;
    if(r<=x-r)return (tjx+log(r)-lg[q]+p-1)%(p-1);
    else return (log(x-r)-lg[q+1]+p-1)%(p-1);
}
signed main()
{
    cin>>p>>g;
    len=sqrt(sqrt(p)*p/log2(p))+5;
    siz=sqrt(p)+5;
    now=1;
    mp[1]=0;
    for(int i=1;i<=len;i++)
    {
        now=now*g%p;
        mp[now]=i;
    }
    glen=(p+len-1)/len;
    G[0]=1;
    for(int i=1;i<=glen;i++)G[i]=G[i-1]*now%p;
    init();
    tjx=find(p-1);
    int t,x;
    cin>>t;
    while(t--)
    {
        cin>>x;
        cout<<log(x)<<'\n';
    }
    return 0;   
}
```
:::
