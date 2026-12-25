## 思路

下文中，$\sigma(x)$ 表示 $x$ 的因子和。

题目写的极为抽象。发现我们需要回答的是这个玩意：

$$
\max_{r=l}^{n}\sum_{i=1}^{10^6}\sum_{j=l}^{r}f(i,a_j)=\max_{r=l}^{n}\sum_{i=l}^{r}\sum_{j=1}^{10^6} f(j,a_i)
$$

$f$ 的定义十分麻烦，我们一步一步看：

- $1\lt j\leq a_i,\gcd(a_i,j)=1,f(j,a_i)=u$，看起来很像 $u\varphi(a_i)$，但实际上是 $u\varphi(a_i)-u$。
- $j\neq 1,\gcd(a_i,j)=j,f(j,a_i)=-a_ij$，看起来很像 $-a_i\sigma(a_i)$，但实际上是 $-a_i\sigma(a_i)+a_i$。

所以：

$$
\begin{aligned}
&\sum_{j=1}^{10^6}f(a_i,j)\\
&=u-a_i+u\varphi(a_i)-u-a_i\sigma(a_i)+a_i\\
&=u\varphi(a_i)-a_i\sigma(a_i)
\end{aligned}
$$

然后带入原式：

$$
\begin{aligned}
&\max_{r=l}^{n}\sum_{i=l}^{r}\sum_{j=1}^{10^6} f(j,a_i)\\
&=\max_{r=l}^{n}\sum_{i=l}^{r}u\varphi(a_i)-a_i\sigma(a_i)\\
&=\max_{r=l}^{n}\left(\sum_{i=1}^{r}u\varphi(a_i)-a_i\sigma(a_i)-\sum_{i=1}^{l-1}u\varphi(a_i)-a_i\sigma(a_i)\right)\\
&=-\left(\sum_{i=1}^{l-1}u\varphi(a_i)-a_i\sigma(a_i)\right)+\max_{r=l}^{n}\left(\sum_{i=1}^{r}u\varphi(a_i)-a_i\sigma(a_i)\right)\\
&=-\left(\sum_{i=1}^{l-1}u\varphi(a_i)-a_i\sigma(a_i)\right)+\max_{r=l}^{n}\left((-a_i\sigma(a_i))+u\sum_{i=1}^{r}\varphi(a_i)\right)
\end{aligned}
$$

前半段是一个与最大值无关的式子，后半段是 $r-l+1$ 条一次函数位于 $x=u$ 的极大值。

我们离线，然后倒着扫一遍，维护一个李超线段树，在每个询问的 $l-1$ 处统计答案。

时间复杂度 $O((n+q)\log u)$。可以通过本题。注意李超线段树可能需要动态开点。

如果你 WA 在了第 $26$ 个点，LiWenX 指出，可能是没有处理同样大时要取 $r$ 最小的，这一部分需要讨论一下。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l + r) >> 1)
using namespace std;

const int V = 1e6 + 5, N = 5e5 + 5, M = 2e7 + 5;
bitset<V> vis;
int pri[N], tot, phi[V], d[V];
int n, q, a[N];
struct option {int u, id; };
vector<option> opt[N];

inline void sieve(int n){
    phi[1] = 1;
    for(int i=2;i<=n;i++){
        if(!vis[i]) pri[++tot]=i, phi[i]=i - 1;
        for(int j=1;j<=tot&&i*pri[j]<=n;j++){
            vis[i*pri[j]] = 1;
            if(!(i%pri[j])){
                phi[i*pri[j]] = phi[i] * pri[j];
                break;
            }
            phi[i*pri[j]] = phi[i] * phi[pri[j]];
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=i;j<=n;j+=i) d[j] += i;
    }
}

namespace Chao {
    int ls[N << 6], rs[N << 6];
    struct line{
        int k, b, id;
        line(){b = -1e18; }
        line(int k,int b,int id) : k(k), b(b), id(id) {}
        int operator()(int x){return k*x + b;}
    } t[N << 6];int tt;
    void update(line x,int &i,int l,int r){
        if(!i) i = ++tt;
        if(l == r){
            if(t[i](l) <= x(l)) t[i] = x;
            return;
        }
        if(t[i](mid) < x(mid)) swap(t[i], x);
        if(t[i](l) < x(l)) update(x, ls[i], l, mid);
        if(t[i](r) < x(r)) update(x, rs[i], mid + 1, r);
    }

    int lastans;
int ans;
    void query(int p,int &i,int l,int r){
        if(!i) return ;
        if(t[i](p)>t[ans](p)||(t[i](p)==t[ans](p)&&t[i].id<t[ans].id)) ans=i;
        if(l == r){
            return ;
        }
        int now = t[i](p);
        if(p<=mid) query(p,ls[i],l,mid);
        else query(p,rs[i],mid+1,r);
    }
}
pair<int,int> ans[N];
Chao::line lines[N];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> q;
    for(int i=1;i<=n;i++) cin >> a[i];
    sieve(1e6); int mxu = 0;
    for(int i=1;i<=q;i++){
        int u, l; cin >> u >> l;
        opt[l - 1].push_back({u, i});
        mxu = max(mxu, u);
    }
    int k = 0, b = 0, rt = 0;
    lines[0] = {0, 0, 0};
    for(int i=1;i<=n;i++){
        k += (phi[a[i]]);
        b += (- a[i] * d[a[i]]);
        lines[i] = {k, b, i};
        // cout << k << ' ' << b << '\n';
    }
    for(int i=n;~i;i--){
        for(option opt : opt[i]){
            Chao::ans=0;
            Chao::query(opt.u,rt,1,mxu);
            ans[opt.id].first = Chao::t[Chao::ans](opt.u) - lines[i](opt.u);
            ans[opt.id].second = Chao::t[Chao::ans].id;
            // Chao::lastans = 0;
            // ans[opt.id].first = Chao::query(opt.u, rt, 1, mxu) - lines[i](opt.u);
            // ans[opt.id].second = Chao::lastans;
        }
        if(i){
            // cout << lines[i].k << ' ' << lines[i].b << '\n';
            Chao::update(lines[i], rt, 1, mxu);
        }
    }
    for(int i=1;i<=q;i++) cout << ans[i].first << ' ' << ans[i].second << '\n';
    return 0;
}

// Written by xiezheyuan
```
