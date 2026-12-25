### 题意
这题应该不是很难懂 -> [题目传送门](https://www.luogu.com.cn/problem/P10350)
___
### 思路
#### 如果此次为 + 操作：  
在 $a_i$ 和 $b_i$ 之间连边。这时候我们可以发现，如果一个连通块（下文称块）中形成了一个环，说明块内的所有点都可以确定拥有一台电脑。

这是为什么呢？众所周知，由于有环的连通块内点数和边数相等，所以可以假设一个环上有 $n$ 个点（也就是 $n$ 个人）和 $n$ 条边（也就是发了 $n$ 台电脑），可以肯定，块内的每个人都有电脑，好耶~

#### 如果此次为 - 操作：  
按照上面说的，那现在是不是得把 $c_i$ 的所有边断开？其实不用。看下面这张图。
![](https://cdn.luogu.com.cn/upload/image_hosting/fzo9mpys.png)

这里有一个环，因为在环上，所以 1 号、2 号、3 号和4 号都有电脑。
但是现在，4 号的电脑坏了。那么按照上面所说，我们应该断开和 4 号相关的边。

![](https://cdn.luogu.com.cn/upload/image_hosting/md9ovjst.png)

可是，这样环就被破坏了，我们无法判断 1 号，2 号和 3 号有电脑。我们需要修复这个环。如图，连上一条边。

![](https://cdn.luogu.com.cn/upload/image_hosting/obkn2656.png)

发现这样做是极其麻烦的，怎么办呢？其实我们可以不用删除这条边，而是将原来的 4 号节点作废，用一个新的节点来表示 4 号。

![](https://cdn.luogu.com.cn/upload/image_hosting/x316lcgi.png)

现在，不仅原来的环结构被保留，而且也将 4 号独立开了。这样 - 操作就处理完了。

#### 如果此次为 ? 操作：  
见代码处理
___
### 代码
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=1e6+3e5+10;
ll n,q,x,y,fa[N],sz[N],f[N],id[N],p;
char opt;
ll fd(ll x)
{
    if (fa[x] == x) return x;
    return fa[x]=fd(fa[x]);
}
void merge(ll x,ll y)
{
    ll fx=fd(x),fy=fd(y);
    if (fx == fy) f[fx]=1;
    else fa[fx]=fy,sz[fy]+=sz[fx],f[fy]=f[fy]|f[fx];
}
int main()
{
    cin >> n >> q;
    for (ll i = 1; i <= n; i++) id[i]=i,sz[i]=1,fa[i]=i;
    p=n+1;
    for (ll i = 1; i <= q; i++)
    {
        cin >> opt;
        if (opt == '+')
        {
            cin >> x >> y;
            x=id[x],y=id[y];
            merge(x,y);
        }
        if (opt == '-')
        {
            cin >> x;
            x=id[x];
            sz[fd(x)]--;
            id[x]=p++;
            sz[id[x]]=1;
            fa[id[x]]=id[x];
        }
        if (opt == '?')
        {
            cin >> x;
            x=id[x];
            ll fx=fd(x);
            if (sz[fx] == 1) cout << f[fx];
            else if (f[fx] == 1) cout << 1;
            else cout << '?';
        }
    }
}
```
___
### 后记
思维量很大的一道题。
