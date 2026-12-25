好题。考考你的注意力。

::::info[Key observation]

所有 $a_i$ 可写为 $b_{i\bmod m}-b_{(i+1)\bmod m}+c_i$ 的形式，此处 $c_i$ 为常数。

::::

::::info[Solution]

考虑如下**表示式**：

$$
a_i=b_{i\bmod m}-b_{(i+1)\bmod m}+c_i
$$

其中 $b_i$ 为变量，$c_i$ 为常数。

容易验证所有满足题意的 $a$ 序列皆可如此写出。

- 由 $a$ 序列的平行和限制，可以发现 $c$ 序列就是任意一组满足要求的 $a$ 序列。若钦定 $c_{1\dots m-1}$，则容易用前缀和优化求出所有 $c_i$。
- 对于一组满足要求的 $a$，考虑钦定 $b$ 序列对 $i=1,2,\dots,m-1$ 满足**表示式**。为了确定 $b$，相当于解一个 $m$ 元一次方程组，方程数量为 $m-1$。显然有解，只需钦定 $b_1$ 即可通过**表示式**依次确定其它所有 $b$ 的值。
- 接下来，连续将 $a_{i+1,i+2,\dots,i+m-1}$ 的**表示式**代入 $s_{i+1}$ 的定义（$i=0,1,\dots,n-m$），即得 $a_{i+m}$ 的**表示式**。归纳容易证明，对所有 $i$，$a_i$ 的**表示式**成立。

至此问题变为，确定序列 $b_{0\dots m-1}$，使

$$
M=\max_{i=l}^r(b_{i\bmod m}-b_{(i+1)\bmod m}+c_i)
$$

最小。令 $d_i=b_i-b_{(i+1)\bmod m}$，则只需确定 $d_{0\dots m-1}$ 满足 $\sum d_i=0$。

若 $r-l+1<m$，那么 $M$ 的表达式中就有某项 $d_i$ 未出现。这时可以让这个 $d_i$ 非常大，其它 $d_i$ 非常小，因此 $M$ 没有下界，就输出 `unbounded`。

若 $r-l+1\ge m$，由 $M$ 的定义，可以对每一项写出一个 $M\ge d_{i\bmod m}+c_i$ 的式子，从而 

$$
d_i\le\min_{j\in[l,r],j\bmod m = i}\{M-c_j\}=M-\max_{j}\{c_j\}
$$

令后面这个最大值为 $f_i$，则 $d_i\le M-f_i$，对 $i=0,1,\dots,m-1$ 求和得 $0=\sum d_i\le mM-\sum f_i$，即可求出 $M$ 的最小值。

于是问题化为，$q$ 次询问区间

$$
\sum_{i=0}^{m-1}\max_{j\in[l,r],j\bmod m = i}\{c_j\}
$$

考虑离线，扫描线，遍历 $r=1,2,\dots,n$，维护 $1\le l\le r$ 的答案。对每个 $j\bmod m=i$ 的同余类维护一个 $c_j$ 的单调栈。设栈内元素位置为 $p_1<p_2<\dots<p_k$，$c$ 值为 $y_1>y_2>\dots>y_k$。则对于每一个 $t\in [1,k]$，该同余类对答案中 $p_{t-1}<l\le p_t$ 的区间造成 $y_t$ 的贡献。

所有单调栈一共只会发生 $O(n)$ 次元素修改，因此扫描 $r$ 时，关于 $l$ 的答案变化是 $O(n)$ 次区间加的形式，可以用 BIT 或线段树维护。时间复杂度 $O(n\log n)$。

::::

::::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200004
#define ll long long
#define INF 0xee0000ee0000ll
int n,m,q;ll s[N],c[N],pre[N];
struct query{int l,r,id;};
vector<query> qq[N];
bool b[N];ll ans[N];
struct BIT{
    ll x[N];
    void upd(int p,ll d){for(;p<=n;p+=p&-p)x[p]+=d;}
    ll qr(int p){ll r=0;for(;p;p-=p&-p)r+=x[p];return r;}
};
struct dst{
    BIT bit;
    inline void upd(int l,int r,ll d){bit.upd(l,d),bit.upd(r+1,-d);}
    inline ll qr(int p){return bit.qr(p);}
}sg;
stack<pair<ll,int> > stk[N];
int main(){
    scanf("%d%d",&n,&m);
    for(int i=m;i<=n;++i){
        scanf("%lld",&s[i]);
        c[i]=s[i]-(pre[i-1]-pre[i-m]);
        pre[i]=pre[i-1]+c[i];
    }
    scanf("%d",&q);
    for(int i=1,l,r;i<=q;++i)scanf("%d%d",&l,&r),qq[r].push_back({l,r,i});
    for(int i=0;i<m;++i)stk[i].push({INF,0});
    for(int r=1;r<=n;++r){
        static pair<ll,int> r1,r2;
        while(c[r]>(r2=stk[r%m].top()).first){
            stk[r%m].pop();
            r1=stk[r%m].top();
            sg.upd(r1.second+1,r2.second,-r2.first);
        }
        sg.upd(stk[r%m].top().second+1,r,c[r]);
        stk[r%m].push({c[r],r});
        for(query qr:qq[r]){
            if(qr.r-qr.l+1>=m)b[qr.id]=1,ans[qr.id]=sg.qr(qr.l);
        }
    }
    for(int i=1;i<=q;++i){
        if(b[i])printf("%lld\n",(ll)ceil(ans[i]*1./m-1e-8));
        else puts("unbounded");
    }
    return 0;
}
```

::::
