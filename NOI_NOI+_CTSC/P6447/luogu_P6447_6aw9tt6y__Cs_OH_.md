神秘模拟赛题目。虽然场切了但是因为某些原因代码交不了。

注意到 $100000$ 的上界看起来很宽松，先不管它。

首先注意到的事情是 $1$ 跳一次和 $n$ 跳一次完全一样，而 $n-1$ 跳不了，进而发现 $x$ 在位置 $pos$ 跳若干次可以遍历所有 $pos+k\gcd(x,n-1)$。

对于 $1$ 到 $n$ 按照 $\gcd$ 排序，大的优先插入。当插入一个数时，所有 $\gcd\ge$ 它的都已经固定好顺序了，跳不了。此时所有还没有放进去的人对应 $\gcd$ 都 $\le$ 它。记录最后的排列中它左边第一个 $\gcd$ 比它大的元素为 $lst$，目标就是把 $x$ 跳一次刚好跳到 $lst$ 后面。

由于没有任何一个 $n$ （至少 $100$ 以内没有）可以使得存在一个 $\gcd\le$ 它的在 $\gcd$ 更加小的已经被插进去的时候还是不能插到 $x$ 和 $lst$ 之间。因此直接一个一个暴力试，直到在 $x$ 和 $lst$ 之间为止。凑够 $x-1$ 个之后跳一下位置就对了。

细节比较多，注意判断。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll n,m,rem,a[105],b[105],g[105],p[105];
ll pos[105],c[105];
bool vis[105];
ll opt[100005],v;
void gunmu(){return;}
ll getpos(ll x)
{
    for(ll i=1;i<=n;i++)
        if(c[i]==x) return i;
    return 0;
}
void op(ll x)
{
    opt[++v]=x;
    ll tt=0;
    for(int i=1;i<=n;i++)
        if(c[i]==x) tt=i;
    for(int i=1;i<=x;i++)
    {
        swap(c[tt],c[tt%n+1]);
        tt=tt%n+1;
    }
}
ll getlst(ll x)
{
    ll tt=0;
    for(int i=1;i<=n;i++)
        if(b[i]==x) tt=i;
    while(true)
    {
        if(vis[b[tt]]) return b[tt];
        tt--;
        if(tt==0) tt=n;
    }
}
bool cmp(ll x,ll y)
{
    if(g[x]!=g[y]) return g[x]>g[y];
    return x>y;
}
ll gcdd(ll x,ll y)
{
    if(y==0) return x;
    return gcdd(y,x%y);
}
bool chk(ll x,ll l,ll r)
{
    ll tt=getpos(x);
    while(true)
    {
        if(c[tt]==l) return false;
        if(c[tt]==r) return true;
        tt=tt%n+1;
    }
    return false;
}
void moveto(ll x,ll l,ll r)
{
    while(!chk(x,l,r)) op(x);
}
void opout(ll x,ll l,ll r)
{
    while(chk(x,l,r)) op(x);
}
void movee(ll x)
{
    rem--;
    ll lstt=getlst(x);
    ll tt=getpos(x),cnt=0;
    while(true)
    {   
        tt=getpos(x),cnt=0;
        while(true)
        {
            if(vis[c[tt]]) cnt++;
            if(c[tt]==lstt) break;
            tt=tt%n+1;
        }
        if(cnt>x%m||cnt<x%m-rem) op(x);
        else break;
    }
    tt=getpos(x)%n+1;
    for(int i=1;i<=n;i++)
        if(i!=x&&!vis[i]) opout(i,x,lstt);
    tt=getpos(x)%n+1;
    cnt=0;
    while(true)
    {
        cnt++;
        if(c[tt]==lstt) break;
        tt=tt%n+1;
    }
    for(int i=1;i<=n;i++)
    {
        if(cnt>=x%m) break;
        if(vis[i]) continue;
        if(i==lstt||i==x) continue;
        moveto(i,x,lstt);
        cnt++;
    }
    op(x);
    vis[x]=true;
}
int main()
{
    scanf("%lld",&n);
    for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
    for(int i=1;i<=n;i++) scanf("%lld",&b[i]);
    m=n-1;
	for(int i=1;i<=n;i++) pos[a[i]]=i;
    for(int i=1;i<=n;i++) g[i]=gcdd(i,m);
    for(int i=1;i<=n;i++) p[i]=i;
    sort(p+1,p+n+1,cmp);
    for(int i=1;i<=n;i++) c[i]=a[i];
    vis[p[1]]=true;
    rem=n-1;
    for(int i=2;i<=n;i++) movee(p[i]);
    for(int i=1;i<=v;i++) printf("%lld\n",opt[i]);
    return 0;
}
```
