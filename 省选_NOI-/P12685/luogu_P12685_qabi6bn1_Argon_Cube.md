考虑交换两个数 $a_l,a_r$ 对逆序对个数的影响。不失一般性的，我们令 $l<r$ 且 $a_l<a_r$。$a_l>a_r$ 是同理的（基本上只是把加改成减），$a_l=a_r$ 是显然的。

首先交换后会增加一对逆序对 $(l,r)$。接下来，显然能对答案改变产生贡献的 $i$ 必定满足 $a_l\leq a_i\leq a_r,l\leq i\leq r$。进一步的，通过简单讨论可以发现此时对于每个 $a_i$，它会让交换后的答案增加 $[a_l<a_i<a_r]+[a_l=a_i]+[a_r=a_i]$。

现在我们只需要做到：单点修改，查询一个区间内值在某个区间的数的个数。直接分块加树状数组维护即可，时间复杂度 $\Omicron(n\sqrt{n\log n})$。事实上它在本题最大点用时不超过两秒。

---

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <bitset>
#include <string>
#include <array>

#define rgall(arr)          (arr).begin(),(arr).end()
#define rgo1(arr,cnt)       (arr).begin()+1,(arr).begin()+1+(cnt)
#define rgcnt(arr,cnt)      (arr).begin(),(arr).begin()+(cnt)
#define rgany(arr,rgl,rgr)  (arr).begin()+(rgl),(arr).begin()+(rgr)
#define fori(i,a,b)         for(int i=(a);i<=(b);i++)
#define ford(i,a,b)         for(int i=(a);i>=(b);i--)
#define fori0(i,a,b)        for(int i=(a);i<(b);i++)
#define ford0(i,a,b)        for(int i=(a);i>(b);i--)
#define fr first
#define sc second

using namespace std;

constexpr int                       maxn=2e5+1,maxb=2000;
array<array<int,maxn>,maxn/maxb+5>  bidts,vc;
array<int,maxn>                     va,vb;
int                                 cntv;

void update(int i,int a,int j)
{
    vc[j][i]+=a;
    while(i<=cntv)
        bidts[j][i]+=a,i+=i&-i;
}
int query(int i,int j)
{
    int res=0;
    while(i)
        res+=bidts[j][i],i-=i&-i;
    return res;
}

int main(int argc,char* argv[],char* envp[])
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int cnt,cntq,cntb;
    cin>>cnt,cntb=maxb;
    fori(i,1,cnt)
        cin>>va[i];
    vb=va,sort(rgo1(vb,cnt)),cntv=unique(rgo1(vb,cnt))-vb.begin()-1;
    long long ans=0;
    fori(i,1,cnt)
        va[i]=lower_bound(rgo1(vb,cntv),va[i])-vb.begin(),update(va[i],1,0),ans+=i-query(va[i],0);
    bidts[0].fill(0),cout<<ans<<'\n',cin>>cntq;
    fori(i,1,cnt)
        update(va[i],1,i/cntb);
    while(cntq--)
    {
        int a,b,a0,b0;
        cin>>a>>b;
        if(a>b)
            swap(a,b);
        a0=a/cntb,b0=b/cntb;
        int l=va[a],r=va[b];
        if(l==r)
        {
            cout<<ans<<'\n';
            continue;
        }
        if(l>r)
            swap(l,r);
        int ans0=1;
        auto f=[l,r](int i){return (va[i]>l&&va[i]<r)+(va[i]>=l&&va[i]<=r);};
        if(a0==b0)
            fori(i,a+1,b-1)
                ans0+=f(i);
        else
        {
            fori(i,a+1,(a0+1)*cntb-1)
                ans0+=f(i);
            fori(i,a0+1,b0-1)
                ans0+=2*(query(r-1,i)-query(l,i))+vc[i][r]+vc[i][l];
            fori(i,b0*cntb,b-1)
                ans0+=f(i);
        }
        cout<<(ans+=(va[a]<va[b]?1:-1)*ans0)<<'\n';
        update(va[a],-1,a0),update(va[b],-1,b0),update(va[a],1,b0),update(va[b],1,a0),swap(va[a],va[b]);
    }
    return 0;
}
```
