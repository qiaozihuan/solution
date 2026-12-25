~~本蒟蒻竟写了一篇紫题题解~~
# 题意
有一个 $n$ 个节点的树，共 $m$ 次操作：\
询问：给出 $a,b$，记 $S$ 为 $a$ 到 $b$ 路径经过的所有点的点权集合，输出 $\sum_{T \subseteq S}\bigoplus_{x \in T}x$。\
修改：给出 $a,b,c$，将 $a$ 到 $b$ 路径经过的所有点的点权异或 $c$。

# 初步思路
对每个二进制位单独计算（下文第 $i$ 位均为二进制下），记 $cnt$ 为集合 $S$ 内所有数第 $i$ 位为 $1$ 的个数，则第 $i$ 位对 $ans$ 贡献为 $sum_i=2^i \cdot 2^{len-cnt} \cdot (C_{cnt}^1+C_{cnt}^3+C_{cnt}^5 \dots)$。\
记 $len=|S|$，对 $sum_i$ 化简：$sum_i=2^i \cdot 2^{len-cnt} \cdot 2^{cnt-1}=2^{i+len-1}$。


证明：$(C_{cnt}^1+C_{cnt}^3+C_{cnt}^5 \dots)=2^{cnt-1}$ 

1. 配对法：\
    考虑拿出一个数 $a$，其余所有数任选有 $2^{cnt-1}$ 种方案，设取出数组成集合 $S$，若 $|S|$ 为偶数，则把 $a$ 放入 $S$；否则不放入。\
    显然，配对后 $2^{cnt-1}$ 个集合大小均为奇数。

2. 二项式定理：
    $$
    \begin{aligned}

    (1+1)^{cnt} &= \sum_{i=0}^{cnt} C_{cnt}^i \\
    (1-1)^{cnt} &= \sum_{i=0}^{cnt} C_{cnt}^i(-1)^i \\

    \end{aligned}
    $$
    上式减下式得：
    $$
    \begin{aligned}

    2^{cnt} &= 2 \cdot (C_{cnt}^1+C_{cnt}^3+C_{cnt}^5 \dots) \\
    2^{cnt-1} &= (C_{cnt}^1+C_{cnt}^3+C_{cnt}^5 \dots)

    \end{aligned}
    $$

    证毕。


现在知道 $sum_i$ 与 $cnt$ 无关，则当 $S$ 中有数第 $i$ 位为 $1$，可将 $sum_i$ 统计入 $ans$。\
即设 $or$ 为 $S$ 中所有数按位或的结果，$ans=\sum_{i=0}^{29} 2^{i+len-1} \cdot [or\ 第\ i\ 位上为\ 1]$。

此时可以获得[暴力 $20$ 分](https://www.luogu.com.cn/record/297915182)。

# 正解
暴力复杂度瓶颈在于每次操作都遍历 $a$ 到 $b$ 路径上所有点，我们需要快速查询 $a$ 到 $b$ 路径上所有点按位或的结果。\
怎么做呢？可以用 **树链剖分+线段树** 实现（[模板 P3384](https://www.luogu.com.cn/problem/P3384)，~~没学的快去学模板~~）。

我们把树剖成几条链，$a$ 到 $b$ 路径上所有点必然可以由几条链的部分组成，我们可以 $O(\log n)$ 跳链获取查询区间。\
接着对于获取的几个区间映射到线段树上进行 $O(\log n)$ 的修改或查询。

对于线段树，我们记录 $all0,all1$ 表示节点 $p$ 表示的区间内所有数按位或的结果的第 $i$ 位上是否全为 $0$ 或 $1$。
- 修改：把一个区间内的数全异或 $k$，则对于第 $i$ 位，若 $all0$ 为 $1$ 且 $k$ 为 $1$，则 $all1$ 为 $1$，若 $all1$ 为 $1$ 且 $k$ 为 $1$，则 $all0$ 为 $1$，其余不变。
- 查询：对于节点 $p$ 的返回值 $res$ 的第 $i$ 位，若 $all0$ 为 $1$，则 $res$ 为 $0$，否则为 $1$。

时间复杂度：$O(m\log^2 n)$。

[完结撒花！](https://www.luogu.com.cn/record/298116953)

# AC code
```cpp line-numbers
#include <iostream>
#include <vector>
using namespace std;
using ll=long long;
constexpr int mod=1e9+7;
constexpr int maxn=2e5+10;
int n,m,idx;
vector<int> gra[maxn];
int val[maxn],fa[maxn],siz[maxn],son[maxn],dep[maxn],dfn[maxn],top[maxn];
int read(){
    char c=getchar();
    int res=0,f=1;
    while(c<'0'||c>'9'){
        if(c=='-') f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        res=res*10+c-'0';
        c=getchar();
    }
    return f*res;
}
int qpow(int a,int b){
    ll res=1,base=a;
    while(b){
        if(b&1) res=res*base%mod;
        base=base*base%mod;
        b>>=1;
    }
    return res%mod;
}
struct segtree{
    int tag[maxn<<2],all0[maxn<<2],all1[maxn<<2];
    segtree()=default;
    void pushup(int p){
        all0[p]=all0[p<<1]&all0[p<<1|1];
        all1[p]=all1[p<<1]&all1[p<<1|1];
    }
    void build(int p,int l,int r,const vector<int>&a){
        if(l==r){
            all0[p]=(1<<30)-1&~a[l];
            all1[p]=a[l];
            return;
        }
        build(p<<1,l,l+(r-l>>1),a);
        build(p<<1|1,l+(r-l>>1)+1,r,a);
        pushup(p);
    }
    void updlz(int p,int k){
        tag[p]^=k;
        int new0=(all0[p]&~k)|(all1[p]&k);
        int new1=(all1[p]&~k)|(all0[p]&k);
        all0[p]=new0;
        all1[p]=new1;
    }
    void pushdown(int p){
        if(tag[p]){
            updlz(p<<1,tag[p]);
            updlz(p<<1|1,tag[p]);
            tag[p]=0;
        }
    }
    void upd(int p,int l,int r,int ql,int qr,int k){
        if(ql<=l&&r<=qr){
            updlz(p,k);
            return;
        }
        pushdown(p);
        if(ql<=l+(r-l>>1)) upd(p<<1,l,l+(r-l>>1),ql,qr,k);
        if(l+(r-l>>1)<qr) upd(p<<1|1,l+(r-l>>1)+1,r,ql,qr,k);
        pushup(p);
    }
    int qry(int p,int l,int r,int ql,int qr){
        if(ql<=l&&r<=qr){
            return (1<<30)-1&~all0[p];
        }
        pushdown(p);
        int res=0;
        if(ql<=l+(r-l>>1)) res|=qry(p<<1,l,l+(r-l>>1),ql,qr);
        if(l+(r-l>>1)<qr) res|=qry(p<<1|1,l+(r-l>>1)+1,r,ql,qr);
        return res;
    }
};
segtree st;
void dfs1(int u,int f){
    fa[u]=f;
    siz[u]=1;
    son[u]=0;
    dep[u]=dep[f]+1;
    for(int v:gra[u]){
        if(v==f) continue;
        dfs1(v,u);
        siz[u]+=siz[v];
        if(siz[v]>siz[son[u]]) son[u]=v;
    }
}
void dfs2(int u,int h){
    top[u]=h;
    dfn[u]=++idx;
    if(son[u]) dfs2(son[u],h);
    for(int v:gra[u])
        if(v!=fa[u]&&v!=son[u]) dfs2(v,v);
}
void upd(int a,int b,int c){
    while(top[a]!=top[b]){
        if(dep[top[a]]<dep[top[b]]) swap(a,b);
        st.upd(1,1,n,dfn[top[a]],dfn[a],c);
        a=fa[top[a]];
    }
    if(dep[a]>dep[b]) swap(a,b);
    st.upd(1,1,n,dfn[a],dfn[b],c);
}
pair<int,int> qry(int a,int b){
    int res=0;
    int len=0;
    while(top[a]!=top[b]){
        if(dep[top[a]]<dep[top[b]]) swap(a,b);
        res|=st.qry(1,1,n,dfn[top[a]],dfn[a]);
        len+=dfn[a]-dfn[top[a]]+1;
        a=fa[top[a]];
    }
    if(dep[a]>dep[b]) swap(a,b);
    res|=st.qry(1,1,n,dfn[a],dfn[b]);
    len+=dfn[b]-dfn[a]+1;
    return {res,len};
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);

    n=read(),m=read();
    for(int i=1,u,v;i<n;++i){
        u=read(),v=read();
        gra[u].emplace_back(v);
        gra[v].emplace_back(u);
    }
    for(int i=1;i<=n;++i) val[i]=read();
    dfs1(1,0);dfs2(1,1);
    vector<int> nv(n+1);
    for(int i=1;i<=n;++i) nv[dfn[i]]=val[i];
    st.build(1,1,n,nv);
    while(m--){
        int op=read(),a=read(),b=read();
        if(op&1){
            auto [num,len]=qry(a,b);
            ll res=0;
            for(int i=0;i<30;++i)
                if(num>>i&1) res=(res+qpow(2,i+len-1))%mod;
            cout<<res<<'\n';
        }
        else{
            int c=read();
            upd(a,b,c);
        }
    }

    return 0;
}
```
