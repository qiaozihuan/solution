一道很好的~~常数优化~~线段树题目，~~使我对 $\sout\LaTeX$ 运用更加得心应手~~。

考虑将询问差分并离线，得到若干次区间加、区间历史平方和。

考虑维护状态：$S_k=\sum a_i^k$（注意到 $S_0$ 代表区间长度），并令 $H$ 为历史平方和。有区间加 $v$ 的转移：

$$\begin{bmatrix}S_2 \\ S_1 \\ S_0 \\ H\end{bmatrix}_{new} = \begin{bmatrix} 1&2v&v^2&0 \\ 0&1&v&0 \\ 0&0&1&0 \\ 0&0&0&1 \end{bmatrix} \begin{bmatrix} S_2 \\ S_1 \\ S_0 \\ H \end{bmatrix}_{old}$$

注意这里我们的 $H$ 暂原地不动。

同时每轮修改后，我们需要令时间前进 $1$，这部分全局转移：

$$\begin{bmatrix}S_2 \\ S_1 \\ S_0 \\ H\end{bmatrix}_{new} = \begin{bmatrix} 1&0&0&0 \\ 0&1&0&0 \\ 0&0&1&0 \\ 1&0&0&1 \end{bmatrix} \begin{bmatrix} S_2 \\ S_1 \\ S_0 \\ H \end{bmatrix}_{old}$$

到这里我们有一个 $\mathcal O(k^3n \log n)$ 的做法，其中 $k=4$。显然常数太大，不过能够通过本题。

我们尝试压缩矩阵。不难发现，矩阵只与 $v$ 和左下角的 $0/1$ 值 $b$ 有关，尝试用二元组 $(v,b)$ 描述转移矩阵。乘法展开：

$$\begin{cases} S_2'=S_2+2vS_1+v^2S_0 \\ S_1' = S_1+vS_0 \\ S_0'=S_0 \\ H=H+bS_2\end{cases}$$

我们对它用 $(V,B)$ 进行二次变换：

$$\begin{cases} \begin{aligned}S_2''&=S_2'+2VS_1'+V^2S_0'\\&=\left(S_2+2vS_1+v^2S_0\right)+2V\left(S_1+vS_0\right)+V^2S_0 \\&=S_2+2(v+V)S_1+(v+V)^2S_0 \end{aligned}\\ \begin{aligned}S_1'' &= S_1'+VS_0' \\&=(S_1+vS_0)+VS_0 \\&=S_1+(v+V)S_0 \end{aligned} \\ S_0''=S_0 \\ \begin{aligned}H''&=H'+BS_2' \\&=H+bS_2+B(S_2+2vS_1+v^2S_0) \\&=H+(b+B)S_2+2vBS_1+Bv^2S_0\end{aligned}\end{cases}$$

我们不难发现，问题出在 $H$ 的变换上。这里多出了两个上述没有的参数，于是我们重新设计标记 $(v,b,x,y)$，后两个参数只参与 $H$ 的变换：

$$H'=H+bS_2+xS_1+yS_0$$

我们重新推导 $H$ 经过标记 $(v,b,x,y),(V,B,X,Y)$ 的连续变换：

$$\begin{aligned}H''&=H'+BS_2'+XS_1'+YS_0' \\&=\left(H+bS_2+xS_1+yS_0\right)+B(S_2+2vS_1+v^2S_0)+X(S_1+vS_0)+YS_0 \\&=H+(b+B)S_2+(x+2vB+X)S_1+(y+Y+Bv^2+Xv)S_0\end{aligned}$$

这下我们结合上述式子可以推出：

> 将 $(V,B,X,Y)$ 打到标记 $(v,b,x,y)$ 上，进行的变换是：
>
> $$\begin{cases} v'=v+V \\b'=b+B \\ x'=x+2vB+X \\ y'=y+Y+Bv^2+Xv\end{cases}$$

在区间加 $v$ 的时候，我们打上标记 $(v,0,0,0)$；在全局更新的时候，我们打上标记 $(0,1,0,0)$ 即可。

我们的理论复杂度依旧是 $\mathcal O(Cn\log n)$，但是这个常数因子 $C$ 很小，所以快了很多。代码不需卡常便拿到了你谷最优解。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define ls x<<1
#define rs x<<1|1
#define pb push_back
typedef long long ll;
using namespace std;

const int N=50005,mod=1e9+7;
int n,m,q,a[N],l[N],r[N],x[N],ans[N];
struct node{int l,r,idx;bool flg;};
vector<node>vec[N];
struct tag{ll v,b,x,y;bool empty()const{return !v&&!b&&!x&&!y;}};
struct SegTree{
    ll s2,s1,h;int s0;
    tag T;
}tr[N<<2];

inline void add(int&x,int y){x+=y;if(x>=mod)x-=mod;}
inline void apply(int x,const tag&nt){
    (tr[x].h+=nt.b*tr[x].s2+nt.x*tr[x].s1+nt.y*tr[x].s0)%=mod;
    (tr[x].s2+=2*nt.v*tr[x].s1+nt.v*nt.v%mod*tr[x].s0)%=mod;
    (tr[x].s1+=nt.v*tr[x].s0)%=mod;
    (tr[x].T.x+=nt.x+2*tr[x].T.v*nt.b)%=mod;
    (tr[x].T.y+=nt.y+nt.b*tr[x].T.v%mod*tr[x].T.v+nt.x*tr[x].T.v)%=mod;
    (tr[x].T.v+=nt.v)%=mod;
    (tr[x].T.b+=nt.b)%=mod;
}
inline void pushdown(int x){
    if(!tr[x].T.empty()){
        apply(ls,tr[x].T);
        apply(rs,tr[x].T);
        tr[x].T={0,0,0,0};
    }
}
inline void pushup(int x){
    tr[x].s1=tr[ls].s1+tr[rs].s1;if(tr[x].s1>=mod)tr[x].s1-=mod;
    tr[x].s2=tr[ls].s2+tr[rs].s2;if(tr[x].s2>=mod)tr[x].s2-=mod;
    tr[x].h=tr[ls].h+tr[rs].h;if(tr[x].h>=mod)tr[x].h-=mod;
}
inline void build(int x,int l,int r){
    tr[x].T={0,0,0,0};
    if(l==r){
        tr[x].s1=a[l],tr[x].s0=1;
        tr[x].h=tr[x].s2=(ll)a[l]*a[l]%mod;
        return;
    }
    int mid=l+r>>1;
    build(ls,l,mid),build(rs,mid+1,r);
    pushup(x);tr[x].s0=tr[ls].s0+tr[rs].s0;
}
inline void modify(int x,int l,int r,int ql,int qr,const tag&nt){
    if(ql<=l&&r<=qr){apply(x,nt);return;}
    pushdown(x);int mid=l+r>>1;
    if(ql<=mid)modify(ls,l,mid,ql,qr,nt);
    if(qr>mid)modify(rs,mid+1,r,ql,qr,nt);
    pushup(x);
}
inline int query(int x,int l,int r,int ql,int qr){
    if(ql<=l&&r<=qr)return tr[x].h;
    pushdown(x);int mid=l+r>>1,ret=0;
    if(ql<=mid)add(ret,query(ls,l,mid,ql,qr));
    if(qr>mid)add(ret,query(rs,mid+1,r,ql,qr));
    return ret;
}

signed main(){
    cin.tie(0)->sync_with_stdio(false);
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++){cin>>a[i];add(a[i],mod);}
    for(int i=1;i<=m;i++){cin>>l[i]>>r[i]>>x[i];add(x[i],mod);}
    for(int i=1,l,r,x,y;i<=q;i++){
        cin>>l>>r>>x>>y;
        if(x)vec[x-1].pb({l,r,i,0});
        vec[y].pb({l,r,i,1});
    }
    build(1,1,n);
    tag tmp1={0,1,0,0},tmp2={0,0,0,0};
    for(int i=0;i<=m;i++){
        for(auto[l,r,x,v]:vec[i]){
            int tmp=query(1,1,n,l,r);
            add(ans[x],v?tmp:mod-tmp);
        }
        tmp2.v=x[i+1];
        if(i<m)modify(1,1,n,l[i+1],r[i+1],tmp2);
        modify(1,1,n,1,n,tmp1);
    }
    for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
}
```
:::
