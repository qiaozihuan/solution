依旧推柿子题，首先把方案数转期望。

考虑到连通块这个信息完全没法维护，改为维护点对间的连通关系。

具体地，假设当前要操作点 $u$，其贡献为“与 $u$ 连通的点 $v$ 的个数（包括 $u$ 自己）”。

考虑两个点 $u,v$ 此时连通的概率。若这两个点连通，则 $u\to v$ 路径上的点权均为一个值 $w$。令 $p(u,v,w)$ 表示“当前操作点 $u$，且操作前 $u\to v$ 上的节点权值均为 $w$ 的概率”。

设路径上共有 $d$ 个点。第 $w+1$ 次操作节点 $u$ 之前，路径上的每个点必须恰好被操作过 $w$ 次，共 $dw$ 次。

设这条路径上的节点总共被操作了 $i$ 次（包括第 $w+1$ 次操作节点 $u$ 之后的操作），则合法的操作序列个数为：

$${m\choose i}\cdot(n-d)^{m-i}\cdot\frac{(dw)!}{(w!)^d}d^{i-dw-1}$$

其中 $\frac{(dw)!}{(w!)^d}$ 是将前 $dw$ 路径节点操作排序的方案数，$d^{i-dw-1}$ 是将第 $dw+1$ 次操作后的操作排序的方案数。注意第 $dw+1$ 次操作是固定的，即必然选择点 $u$。外部乘上 ${m\choose i}\cdot(n-d)^{m-i}$ 是将路径外部操作插入到操作序列的步骤。

总操作序列个数为 $n^m$，故可以得到

$$\begin{align*}
p(x,y,w)&=\left(\sum_{i=dw+1}^m{m\choose i}\cdot(n-d)^{m-i}\cdot\frac{(dw)!}{(w!)^d}d^{i-dw-1}\right)\cdot\frac{1}{n^m}\\
&=\left(\sum_{i=dw+1}^m{m\choose i}\cdot(n-d)^{m-i}\cdot d^i\right)\cdot\frac{(dw)!}{(w!)^dd^{dw+1}n^m}
\end{align*}$$

所以，可以求得答案

$$Ans=\sum_{x=1}^n\sum_{y=1}^n\sum_{w=1}^mp(x,y,w)$$

注意到内部的求和只与 $x,y$ 的距离，也就是 $d$ 有关系，所以改为枚举 $d$，同时统计距离为 $d$ 的点对个数 $c_d$。可以得到

$$\begin{align*}
Ans&=\sum_{x=1}^n\sum_{y=1}^n\sum_{w=1}^mp(x,y,w)\\
&=\sum_{d=1}^nc_d\sum_{w=1}^{\lfloor\frac{m-1}{d}\rfloor}\left(\sum_{i=dw+1}^m{m\choose i}\cdot(n-d)^{m-i}\cdot d^i\right)\cdot\frac{(dw)!}{(w!)^dd^{dw+1}n^m}
\end{align*}$$

这里的 $w$ 枚举范围被缩小到 $\lfloor\frac{m-1}{d}\rfloor$，再往上枚举是无效的。

注意到 $\sum\limits_{i=dw+1}^m{m\choose i}\cdot(n-d)^{m-i}\cdot d^i$ 是可以做后缀和优化的，故枚举的层数可以优化为两层。里面的 $(n-d)^{m-i},d^i$ 应使用递推，优化掉快速幂的 $\log$。

预处理 $c_d$ 的复杂度为 $\Theta(n^2)$，求答案的复杂度为 $\Theta(nm+n\log m\log M)$，其中 $M$ 为模数。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=1005,K=1e5+5,M=1e9+7;
int n,k,c[N];
vector<int>e[N];
void dfs(int u,int fa,int dep){
    c[dep]++;
    for (auto v:e[u]){
        if (v==fa)
            continue;
        dfs(v,u,dep+1);
    }
}
namespace math{
    int fac[K],ifac[K],inv[K];
    int qpow(int a,int b){
        int x=a,rs=1;
        while (b){
            if (b&1) rs=rs*x%M;
            b>>=1,x=x*x%M;
        }
        return rs;
    }
    int C(int _,int __){
        if (_<0||__<0||_<__) return 0;
        return fac[_]*ifac[__]%M*ifac[_-__]%M;
    }
    void init(){
        fac[0]=ifac[0]=fac[1]=ifac[1]=1;
        inv[1]=1;
        fo(i,2,K-1){
            inv[i]=((-(M/i)*inv[M%i])%M+M)%M;
            fac[i]=fac[i-1]*i%M;
            ifac[i]=ifac[i-1]*inv[i]%M;
        }
    }
}
using namespace math;
int f[K];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>k;
    fo(i,1,n-1){
        int u,v;
        cin>>u>>v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    fo(i,1,n)
        dfs(i,0,1);
    init();
    int rs=0;
    fo(d,1,n){
        int p1=qpow(d,k),p2=1,invd=qpow(d,M-2);
        ro(i,k,1){
            f[i]=C(k,i)*p1%M*p2%M;
            p1=p1*invd%M,p2=p2*(n-d)%M;
        }
        ro(i,k-1,1)
            (f[i]+=f[i+1])%=M;
        fo(w,0,(k-1)/d)
            (rs+=c[d]*fac[d*w]%M*qpow(ifac[w],d)%M
                *qpow(qpow(d,d*w+1),M-2)%M*f[d*w+1]%M)%=M;
    }
    cout<<rs<<'\n';
    return 0;
}
```
