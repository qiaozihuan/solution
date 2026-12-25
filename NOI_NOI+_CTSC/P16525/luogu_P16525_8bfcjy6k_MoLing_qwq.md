> 兹白：你，可曾学习过语文？  
> 以防万一你不知道，诗句“飘如陌上尘”出自陶渊明《杂诗十二首·其一》。

## 题意

对非负整数序列 $a_{1\dots n}$，定义 $f(a)$ 为进行如下 $3$ 种操作，代价和为 $m$，使 $a$ 中的所有元素均为相同的自然数 $p$ 时，$m-p$ 的最小值：

- 代价 $1$，区间减 $1$；
- 代价 $0$，前缀减 $1$；
- 代价 $0$，后缀减 $1$。

维护序列 $v$，支持区间推平，区间 $f$ 值（即，求 $f(v_{l\dots r})$）。

### $1$

先刻画 $f$ 的值。

区间减 $1$ 不好做，考虑差分。设 $d_i=a_i-a_{i-1}$（$i=1,2,\dots,n$，$a_0=0$），则操作化为：

1. 代价 $1$，使 $d_l$ 减 $1$，$d_{r+1}$ 加 $1$；
2. 代价 $0$，使 $d_1$ 减 $1$，$d_{r+1}$ 加 $1$；
3. 代价 $0$，使 $d_l$ 减 $1$。

最后所有 $a_i$ 变成同一个自然数 $p$，那么 $d_2=d_3=\dots=d_n=0$，$d_1=p$。

对于操作 $1$，$l=1$ 或 $r=n$ 一定不优，可以假设 $2\le l\le r\le n-1$。

欲使 $m-p$ 最大。发现操作 $1$ 使代价 $m$ 加 $1$（由 $l\neq 1$），操作 $2$ 使 $p$ 减 $1$，这二者均使 $m-p$ 加 $1$；而操作 $3$ 对 $m-p$ 无影响。

操作 $3$ 是单点 $d$ 减 $1$，这意味着可以无代价处理正的 $d$ 值，只需用操作 $1,2$ 消去负的 $d$ 值。因此，操作 $1,2$ 带来的 $m-p$ 的增加量至少为

$$
\sum_{d_i<0}-d_i
$$

并且是容易取等的。考虑从前往后贪心地匹配正/负数 $d$ 值，每次找到最前方的负的 $d$ 值，将这个值前方最近的正的 $d$ 值与其匹配，使负值加 $1$，正值减 $1$。由于 $d$ 的前缀和等于 $a$ 非负，因此不会出现某时刻某个负的 $d$ 前面没有正的 $d$ 的情况。

只需计算初始的 $m-p$ 值。代价 $m$ 初始当然为零，考虑 $p$ 的定义，$p=d_1=a_1$，因此 $m-p$ 初始为 $-a_1$。

综上知

$$
f(a)=(\sum_{d_i<0}-d_i)-a_1=(\sum_{a_i>a_{i+1}}(a_i-a_{i+1}))-a_1
$$

### $2$

下一步，要计算

$$
\sum_{0\le a_i\le v_i,i\in [1,n]}f(a)
$$

考虑**算两次/贡献法/交换和号**，对所有符合要求的序列 $a$，计算 $-a_1$ 之和；对所有满足 $a_i>a_{i+1}$ 的序列 $a$，计算 $a_i-a_{i+1}$ 之和。这些和加在一起，就是答案。

这是一个较简单的组合计数。更简洁地，可以从**期望**的角度看待此问题。考虑求 $f(a)$ 的期望，由线性性立刻知，只需将上述求和中每一项的期望相加，即可。

$-a_1$ 的期望是容易的，由 $a_1$ 在 $[0,v_1]$ 间均匀分布，$-a_1$ 的期望为 $-\frac{v_1}{2}$。

接下来求 $a_i-a_{i+1}$ 的贡献，由于只有 $a_i>a_{i+1}$ 时计入贡献，可以视为求 $\max\{0,a_i-a_{i+1}\}$ 的期望值。可以看到，此时除 $a_i,a_{i+1}$ 两项以外，其它的 $a$ 的值无关紧要。

设 $a_i\in[0,L]$，$a_{i+1}\in[0,R]$。则选择 $a_i$ 与 $a_{i+1}$ 有 $(L+1)(R+1)$ 种方案。

若 $L\le R$，则确定 $a_i$，使 $a_i>a_{i+1}$ 的 $a_{i+1}$ 可以取遍 $0,1,\dots a_i-1$，这些 $(a_i,a_{i+1})$ 对，$a_i-a_{i+1}$ 的和为：

$$
\sum_{a_i=0}^L\sum_{a_{i+1}=0}^{a_i-1}(a_i-a_{i+1})=\sum_{a_i=0}^L\frac{a_i(a_i+1)}{2}=\frac{L(L+1)(L+2)}{6}
$$

若 $L\gt R$，则 $a_i\in [0,R]$ 部分，$\max\{0,a_i-a_{i+1}\}$ 的和为

$$
\frac{R(R+1)(R+2)}{6}
$$

$a_i\in (R,L]$ 部分，为使 $a_i>a_{i+1}$，$a_{i+1}$ 可以取遍 $0,1,\dots,R$。此时 $a_i$ 的期望为 $\frac{L+R+1}{2}$，$a_{i+1}$ 的期望为 $\frac{R}{2}$。因此可以求出此时 $a_i-a_{i+1}$ 的期望，乘以方案数即得到 $a_i-a_{i+1}$ 的和。与 $a_i\in[0,R]$ 部分相加，就得到了所有 $\max\{0,a_i-a_{i+1}\}$ 的和。

用 $\max\{0,a_i-a_{i+1}\}$ 的和除以方案数，即得到期望，记为 $e(L,R)$。

那么 $f(a)$ 的期望值为

$$
(\sum_{i=1}^{n-1}e(v_i,v_{i+1}))-\frac{v_1}{2}
$$

乘以 $\prod_{i=1}^n v_i$ 即得 $f(a)$ 之和。

至此做到单次询问 $O(n)$。

### $3$

最后一步，数据结构。

我们需要维护区间求值：

$$
((\sum_{i=l}^{r-1}e(v_i,v_{i+1}))-\frac{v_l}{2})\prod_{i=l}^r v_i
$$

线段树，结点维护区间乘积 $M$，左/右端点 $v$ 值 $L,R$，以及区间 $e(v_i,v_{i+1})$ 之和 $E$。

考虑结点信息合并。对于结点 $l,r$，将 $l/r$ 作为左/右侧区间，合并为 $p$ 时，$L_p/R_p$ 继承 $L_l/R_r$，$M_p=M_l\times M_r$，$E_p$ 要额外计算区间交界处的贡献，为 $E_l+E_r+e(R_l,L_r)$。

区间推平时，需要对一个结点打懒标记。设区间 $[l,r]$ 赋值为 $d$，则结点信息中，$L,R$ 为 $d$，$M$ 为 $d^{r-l+1}$，$E$ 则为 $(r-l)e(d,d)$。

需要快速幂，至此做到 $O((n+q)\log n\log p)$（$p$ 为模数），由于大常数不能通过。

### $4$

快速幂出现于两处：其一，打标记的 $d^{r-l+1}$；其二，合并信息，计算 $e(L,R)$ 时需要 $(L+1)^{-1}(R+1)^{-1}$，求逆元。

先解决逆元。对每个结点额外存储 $(L+1)^{-1}$ 与 $(R+1)^{-1}$ 即可。回顾，$L,R$ 是区间左/右端点的值。一次区间推平为 $d$，打标记时，新的端点逆元值都是同一个：$(d+1)^{-1}$，预先算好即可消除 log。

再解决打标记的 $d^{r-l+1}$。注意到此时 $d$ 一定是某次区间推平的参数值 $x$，这样的值至多有 $O(q)$ 个。考虑将线段树维护的序列长度补全至 $2$ 的幂，那么其成为满二叉树，打标记时 $r-l+1$ 作为区间长度，一定是 $2$ 的幂。对每个参数 $x$ 存储 $x^{2^k}$ 即可。

至此时间复杂度降为 $O((n+q)(\log n+\log p))$。使用线性求逆元可进一步得到 $O((n+q)\log n)$。

::::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 800004
#define ll long long
#define mod 1000000007
ll qpow(ll a,ll b){
    ll r=1;
    while(b)(b&1)&&(r=r*a%mod),a=a*a%mod,b>>=1;
    return r;
}
#define inv(x) qpow(x,mod-2)
const ll i6=inv(6);
const ll i2=inv(2);
int n,q,a[N],pw;ll e[N][20],iv[N];
struct node{
    ll il,ir,l,r,c,s;
}tr[N];
bool f[N];ll t[N],it[N];
node merge(const node&l,const node&r){
    node t;
    t.c=l.c*r.c%mod;
    t.l=l.l,t.r=r.r,t.il=l.il,t.ir=r.ir;
    ll L=l.r,R=r.l;
    ll d;
    if(L<=R)d=(L+2)*L%mod*(L+1)%mod*i6%mod;
    else d=((R+2)*R%mod*(R+1)%mod*i6%mod+(L+1)*(R+1)%mod*(L-R)%mod*i2%mod);
    t.s=(l.s+r.s+d*l.ir%mod*r.il)%mod;
    return t;
}
void bd(int pl,int pr,int p){
    if(pl==pr){
        ll iv=inv(a[pl]+1);
        tr[p]={iv,iv,a[pl],a[pl],a[pl]+1,0};
        return;
    }
    int mid=(pl+pr)>>1;
    bd(pl,mid,p<<1),bd(mid+1,pr,p<<1|1);
    tr[p]=merge(tr[p<<1],tr[p<<1|1]);
}
inline void tag(int pl,int pr,int p,int o){
    ll d=e[o][0]-1,id=iv[o];
    f[p]=1,t[p]=o;
    tr[p]={id,id,d,d,e[o][__builtin_ctz(pr-pl+1)],(d+2)*d%mod*(d+1)%mod*i6%mod*(pr-pl)%mod*id%mod*id%mod};
}
void pd(int pl,int pr,int p){
    if(f[p]){
        int mid=(pl+pr)>>1;
        tag(pl,mid,p<<1,t[p]),tag(mid+1,pr,p<<1|1,t[p]);
        f[p]=0;
    }
}
void upd(int l,int r,int pl,int pr,int p,int id){
    if(l<=pl&&pr<=r){tag(pl,pr,p,id);return;}
    pd(pl,pr,p);int mid=(pl+pr)>>1;
    if(l<=mid)upd(l,r,pl,mid,p<<1,id);
    if(r>mid)upd(l,r,mid+1,pr,p<<1|1,id);
    tr[p]=merge(tr[p<<1],tr[p<<1|1]);
}
node qr(int l,int r,int pl,int pr,int p){
    if(l<=pl&&pr<=r)return tr[p];
    pd(pl,pr,p);int mid=(pl+pr)>>1;
    if(l>mid)return qr(l,r,mid+1,pr,p<<1|1);
    if(r<=mid)return qr(l,r,pl,mid,p<<1);
    return merge(qr(l,r,pl,mid,p<<1),qr(l,r,mid+1,pr,p<<1|1));
}
inline int read(){
    static char c;
    static int r;r=0;
    while(c<48)c=getchar();
    while(c>47)r=(r<<1)+(r<<3)+(c^48),c=getchar();
    return r;
}
int main(){
    n=read(),q=read();
    pw=0;
    while((1<<pw)<n)++pw;
    for(int i=1;i<=n;++i)a[i]=read();
    bd(1,1<<pw,1);
    for(int o=1;o<=q;++o){
        int op,l,r,x;
        op=read(),l=read(),r=read();
        if(op==1){
            x=read();
            e[o][0]=x+1;iv[o]=inv(x+1);
            for(int i=1;i<=pw;++i)e[o][i]=e[o][i-1]*e[o][i-1]%mod;
            upd(l,r,1,1<<pw,1,o);
        }
        else{
            node t=qr(l,r,1,1<<pw,1);
            printf("%lld\n",(t.s-t.l*i2%mod+mod)*t.c%mod);
        }
    }
    return 0;
}
```

::::
