挺秒的。

注意到树高 $h$ 很小。考虑套路地将每个点的贡献拆成祖先以及子孙对他的贡献，并将祖先的贡献在查询时现算，子孙的贡献在修改时做掉。

先考虑祖先的贡献。在子孙的基础上，祖先会将子树的一些位全部赋值为 $1$。若子树大小为偶数，则最终答案中这些位全为 $0$，否则全为 $1$。

接下来考虑子孙的贡献。注意到若一次对 $x$ 的修改对 $x$ 的子树造成了异或 $val$ 的影响，则对 $x$ 的祖先都会造成异或 $val$ 的影响。于是只需求出修改前后的子树异或和即可。

具体实现时，我们记 ${s_1}_x$ 表示对这个节点的修改操作的**或和**，${s_2}_x$ 表示子孙对这棵数的贡献。则查询时，先求出祖先的 $s_1$ 的或和，再叠加到 ${s_2}_x$ 上。修改时，先查询 $x$，再对 ${s_1}_x$ 打标记，再查询 $x$ 求出上文中那个 $val$，然后对祖先的 $s_2$ 全部异或上 $val$ 即可。

使用 `unordered_map` 维护。

复杂度 $O(qh)$，其中 $h=\log\log n$。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<long,long> pii;
#define inf 0x3f3f3f3f
#define Inf 0x3f3f3f3f3f3f3f3fll

ll n,m,Q;
unordered_map<ll,ll> s1,s2;

inline ll getls(ll t){return m&&t>m?-1:t*(t-1)/2+2;}
inline ll getrs(ll t){return m&&t>m?-1:min(t*(t+1)/2+1,n);}

inline ll getfa(ll x)
{
    if(x==1) return 0;
    ll t=sqrtl(x*2-2);
    while(getls(t)>x) t--;
    while(getrs(t)<x) t++;
    return t;
}

inline ll getsiz(ll x)
{
    ll sum=0,l=x,r=x;
    while(l!=-1)
    {
        sum+=r-l+1;
        l=getls(l);
        if(r>=m) r=n;
        else r=getrs(r);
    }
    return sum;
}

inline ll ask(ll x)
{
    ll sum=0,tmp=x;
    while(tmp)
    {
        sum|=s1[tmp];
        tmp=getfa(tmp);
    }
    if(getsiz(x)&1) return s2[x]|sum;
    else return (s2[x]|sum)^sum;
}

inline void change(ll x,ll val)
{
    while(x)
    {
        s2[x]^=val;
        x=getfa(x);
    }
}

inline void solve()
{
    cin >> n >> Q;
    m=getfa(n);
    while(Q--)
    {
        int opt;
        cin >> opt;
        if(opt==1)
        {
            ll x,y;
            cin >> x >> y;
            ll t=ask(x);
            s1[x]|=y;
            t^=ask(x);
            change(x,t);
        }
        else
        {
            ll x;
            cin >> x;
            cout << ask(x) << '\n';
        }
    }
}

int main()
{
    // int t=clock();
    // freopen("gdx.in","r",stdin);
    // freopen("gdx.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    // cin >> Type;
    // cin >> T;
    // while(T--)
    solve();
    // cout << clock()-t << '\n';
    return 0;
}
```
