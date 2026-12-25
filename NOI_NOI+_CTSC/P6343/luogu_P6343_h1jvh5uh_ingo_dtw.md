模拟赛被这题给创飞了。

我们先考虑不带任何优化的搜索且 $n\le m$：

- 对于 $2n=m$ 我们直接全删掉。
- 对于 $n$ 是偶数，我们显而易见可以删掉 $n\times \frac{n}{2}$ 的一个矩形。
- 对于 $2n<m$ 可以删掉一个 $n\times 2n$ 的一个矩形。
- 对于 $2n>m$ 可以删掉一个 $\frac{m}{2}\times m$ 的一个矩形。

然后我们一交，wow！0 分，所以我们考虑记忆化搜索，加了个记忆化，还是只有 20 分所以我们再考虑优化：

- 我们发现对于 $4n<m$ 时，我们设 $t=\left\lfloor \frac{m-1}{2n} \right\rfloor$ 可以一次性删除 $t$ 个 $n\times 2n$ 的矩形，将 $m$ 减小到 $m-2nt$，加了这个优化之后恭喜你 AC 了。

### Ac Code：

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
#define R register
#define rint register int
#define _ read<int>()
inline bool blank(const char x)
{
    return !(x^9)||!(x^13)||!(x^10)||!(x^32);
}
template<class T>inline T read()
{
    T r=0,f=1;R char c=gc();
    while(!isdigit(c))
    {
        if(c=='-') f=-1;
        c=gc();
    }
    while(isdigit(c)) r=(r<<1)+(r<<3)+(c^48),c=gc();
    return f*r;
}
inline void out(int x)
{
    if(x<0) pc('-'),x=-x;
    if(x<10) pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
map<pair<int,int>,pair<int,int>>mp;
inline pair<int,int> dfsa(rint n,rint m)
{
    if(n>m) swap(n,m);
    if(n==1&&m==2) return {1,1};
    if(mp.count({n,m})) return mp[{n,m}];
    pair<int,int> ans;
    
    if((n<<2)<m)
    {
        rint t=(m-1)/(n<<1);
        if(m-(n<<1)*t<=(n<<1)) --t;
        auto ret=dfsa(n,m-(n<<1)*t);
        if(n&1) ans={ret.first+t,ret.second+t};
        else ans={ret.first+(t<<2),ret.second+t};
    }
    else if((n<<1)<m)
    {
        ans=dfsa(n,m-(n<<1));
        ans.first++,ans.second++;
        if(!(n&1))
        {
            auto ret2=dfsa(n,m-(n>>1));
            ret2.first++,ret2.second++;
            ans.first=max(ans.first,ret2.first);
            ans.second=min(ans.second,ret2.second);
        }
    }
    else if((n<<1)==m)
    {
        if(n&1) ans={1,1};
        else
        {
            auto ret=dfsa(n,m-(n>>1));
            ans={ret.first+1,1};
        }
    }
    else
    {
        if(!(n&1)&&!(m&1))
        {
            auto ret1=dfsa(n,m-(n>>1));
            auto ret2=dfsa(n-(m>>1),m);
            ret1.first++,ret1.second++;
            ret2.first++,ret2.second++;
            ans={max(ret1.first,ret2.first),min(ret1.second,ret2.second)};
        }
        else if(!(n&1))
        {
            ans=dfsa(n,m-(n>>1));
            ans.first++,ans.second++;
        }
        else if(!(m&1))
        {
            ans=dfsa(n-(m>>1),m);
            ans.first++,ans.second++;
        }
        else ans={0,0};
    }
    return mp[{n,m}]=ans;
}
signed main()
{
    rint n=_,m=_;
    auto ans=dfsa(n,m);
    out(ans.second);
    pc(' ');
    out(ans.first);
    return 0;
}
```
