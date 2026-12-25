## 前言

卡常。

## Description

> 给定长为 $n$ 的序列 $a$，$m$ 次查询区间 $[l,r]$ 模 $k$ 意义下的最小值。
>
> $1\le n,m\le 3\times 10^5$，$1\le a_i,k\le 10^5$，空间限制 $128\mathrm{MB}$。

## Solution

考虑对 $k$ 根号分治。

### $k\le P$

等价于有 $P$ 个序列，序列的每一项都是 $a_i\bmod k$，每次查询其中一个序列的区间最小值。

分块预处理，这部分是简单的。

预处理 $O(Pn)$，查询总复杂度 $O(m\sqrt n)$。

### $k\gt P$

把每个查询都拆成 $O(\dfrac{V}{P})$ 次询问，查询区间中 $\ge tk$ 的数的最小值。

需要 $O(\sqrt n)$ 修改，$O(1)$ 查区间最小值。

考虑分块，对块间建立 ST 表，块内维护前后缀最小值。

每次修改对 ST 表的影响只有 $O(\sqrt n)$ 个位置，排序后扫描线即可。

---

取 $P=\sqrt V$，$n$、$m$、$V$ 同阶时总复杂度 $O(n\sqrt n)$。

## Code

卡常导致代码可读性大幅下降。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif

template <typename Tp> static inline void read(Tp&x){
    int f=1;x=0;char c=getchar();
    while(c<'0'||c>'9') f=(c=='-'?-f:f),c=getchar();
    while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=getchar();
    x*=f;
}
template <typename Tp,typename...Ts> static void read(Tp&x,Ts&...Args){read(x),read(Args...);}

template <typename Tp> static void printsingle(Tp x){(x>9)?(printsingle(x/10),putchar((x%10)^48)):(putchar(x^48));}
template <typename Tp> static inline void print(Tp x){if(x<0) x=-x,putchar('-');printsingle(x);}
template <typename Tp> static inline void println(Tp x){print(x),putchar(0xa);}

#define N 300000
#define V 100000
#define P 470

unsigned int n,m;
unsigned int a[N+10];

#define block_length 550

unsigned int belong[N+10],block_begin[N/block_length+10];
void block_init(){
    for(unsigned int i=n;i>=1;--i) belong[i]=(i-1)/block_length+1,block_begin[belong[i]]=i;
    block_begin[belong[n]+1]=n+1;
}

unsigned int block_min_leP[P+10][N/block_length+10];
void init_leP(){
    for(unsigned int k=1;k<=P;++k){
        for(unsigned int i=1;i<=belong[n];++i) block_min_leP[k][i]=k;
        for(unsigned int i=1;i<=n;++i) block_min_leP[k][belong[i]]=min(block_min_leP[k][belong[i]],a[i]%k);
    }
}

static inline unsigned int query_leP(unsigned int l,unsigned int r,unsigned int k){
    unsigned int res=k;
    unsigned int block_l=belong[l],block_r=belong[r];
    if(block_l==block_r) for(unsigned int i=l;i<=r;++i) res=min(res,a[i]%k);
    else{
        for(unsigned int i=l;i<block_begin[block_l+1];++i) res=min(res,a[i]%k);
        for(unsigned int i=block_l+1;i<block_r;++i) res=min(res,block_min_leP[k][i]);
        for(unsigned int i=block_begin[block_r];i<=r;++i) res=min(res,a[i]%k);
    }
    return res;
}

static inline unsigned int query_brute(unsigned int l,unsigned int r,unsigned int k){
    unsigned int res=k;
    for(unsigned int i=l;i<=r;++i) res=min(res,a[i]%k);
    return res;
}

unsigned int lgn[N/block_length+10],st[13][N/block_length+10];
unsigned int premin[N+10],sufmin[N+10];
void init_gtP(){
    for(unsigned int i=2;i<=belong[n];++i) lgn[i]=lgn[i>>1]+1;
    for(unsigned int i=1;i<=belong[n];++i) st[0][i]=UINT_MAX;
    for(unsigned int j=1;(1u<<j)<=belong[n];++j) for(unsigned int i=1;i+(1u<<j)-1<=belong[n];++i) st[j][i]=min(st[j-1][i],st[j-1][i+(1u<<(j-1))]);
    for(unsigned int i=1;i<=n;++i) premin[i]=sufmin[i]=UINT_MAX;
}

static inline unsigned int query(unsigned int l,unsigned int r){
    if(l>r) return UINT_MAX;
    unsigned int plen=lgn[r-l+1];
    return min(st[plen][l],st[plen][r-(1u<<plen)+1]);
}

static inline void modify_st(unsigned int pos,unsigned int val){
    for(unsigned int j=0;(1u<<j)<=belong[n];++j) for(unsigned int i=(pos<=(1u<<j)?1:pos-(1u<<j)+1);i<=pos&&i+(1u<<j)-1<=belong[n];++i) st[j][i]=val;
}

static inline void modify_block(unsigned int pos,unsigned int val){
    unsigned int block=belong[pos],l=block_begin[block],r=block_begin[block+1]-1;
    for(unsigned int i=pos;i<=r;++i) premin[i]=val;
    for(unsigned int i=pos;i>=l;--i) sufmin[i]=val;
    modify_st(block,sufmin[l]);
}

static inline unsigned int query_min_gtP(unsigned int l,unsigned int r){
    unsigned int block_l=belong[l],block_r=belong[r];
    return min({sufmin[l],query(block_l+1,block_r-1),premin[r]});
}

unsigned int Ans[N+10];

struct node{
    unsigned int l,r,k,id;
}qr[N+10];int qrcnt;
unsigned int kbegin[V+10];

vector<unsigned int> val[N+10];

int main(){
    read(n,m);
    for(unsigned int i=1;i<=n;++i) read(a[i]),val[a[i]].push_back(i);

    block_init();
    init_leP();

    for(unsigned int i=1;i<=m;++i){
        Ans[i]=UINT_MAX;
        unsigned int l,r,k;read(l,r,k);
        if(r-l<=799) Ans[i]=query_brute(l,r,k);
        else if(k<=P) Ans[i]=query_leP(l,r,k);
        else qr[++qrcnt]={l,r,k,i};
    }

    sort(qr+1,qr+1+qrcnt,[&](node x,node y){return x.k<y.k;});
    for(unsigned int i=qrcnt;i>=1;i--) kbegin[qr[i].k]=i;
    kbegin[V+1]=qrcnt+1;
    for(unsigned int i=V;i>=1;i--) if(!kbegin[i]) kbegin[i]=kbegin[i+1];
    
    init_gtP();
    for(unsigned int i=V;i>=1;i--){
        for(auto id:val[i]) modify_block(id,a[id]);
        for(unsigned int p=1;p*p<=i;p++) if(i%p==0){
            for(unsigned int sid=kbegin[p];sid<kbegin[p+1];sid++){
                auto [l,r,k,id]=qr[sid];
                Ans[id]=min(Ans[id],query_min_gtP(l,r)-i);
            }
            if(p*p!=i) for(unsigned int sid=kbegin[i/p];sid<kbegin[i/p+1];sid++){
                auto [l,r,k,id]=qr[sid];
                Ans[id]=min(Ans[id],query_min_gtP(l,r)-i);
            }
        }
    }

    for(unsigned int sid=1;sid<=qrcnt;sid++){
        auto [l,r,k,id]=qr[sid];
        Ans[id]=min(Ans[id],query_min_gtP(l,r));
    }

    for(unsigned int i=1;i<=m;++i) println(Ans[i]);

    # ifdef TakanashiHoshino
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
