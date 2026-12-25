## 前言

被这题硬控了三天，然后虚空调试了一上午。

刚看这题的时候还是黑，现在已经是紫了。（lxl 的大手发力了）

## Description

给定长为 $n$ 的序列 $a$。

$q$ 次询问，每次询问有六个参数 $l$、$r$、$L$、$R$、$p$、$x$。

求：

$$
\sum_{i=l}^{r}[L\le a_i\le R\texttt{ 且 }a_i\bmod p =x]

$$

的值。

强制在线。

## Solution

线段树显然维护不了，所以考虑序列分块。

但是 $p$ 的限制非常烦人。再考虑对 $p$ 根号分治，设阈值为 $P=\sqrt{V}$。

---

若 $p\ge P$，则可能有贡献的只有 $O(\sqrt V)$ 种数。

预处理 $b_{i,j}$ 表示前 $i$ 个块中，值为 $j$ 的数的数量。简单处理散块，一一枚举可能贡献的数字，直接统计答案即可，这部分比较简单，空间复杂度 $O(V\sqrt n)$，时间复杂度 $O(n+V\sqrt n)-O(\sqrt n+\sqrt V)$。

---

若 $p\lt P$，则整个序列 $\bmod\ p$ 之后只可能有 $O(p)$ 种可能的取值。

把 $O(\sqrt V)$ 个序列都处理出来，以 $\bmod\ p$ 之后的值为第一关键字，下标为第二关键字排序。空间复杂度 $O(n\sqrt V)$。

其中任意一个序列，都形如 $[0,0,1,1,1,\ldots,p-1]$。除此之外，还需要记录每个位置在原序列上对应的下标。

不难注意到，原序列 $[l,r]$ 中 $\bmod\ p=x$ 的数在排序后的序列上是一个连续段。我们要查询的就是这个连续段上原本的值在 $[L,R]$ 内的数。

---

所以我们可以再对这 $O(\sqrt V)$ 个序列分别分块。

但是这个时候我们遇见了一个大问题：没办法处理原值在 $[L,R]$ 之间的数的限制。

所以我们再对值域进行分块，记 $g_{p,i,j}$ 表示在 $\bmod\ p$ 对应的序列上，前 $i$ 个序列块、前 $j$ 个值域块总共有多少个数。

这是一个二维前缀和状物，简单预处理即可。空间复杂度 $O(V\sqrt n)$，时间复杂度 $O(n\sqrt V)$。

---

这个时候就需要注意一下计算顺序了。

我们先处理 $[l,r]$ 限制的散块，只保留整块信息。

然后处理 $[L,R]$ 的限制，对值域散块枚举每个有贡献的值，而又因为已经提前处理了原序列的散块，所以可以简单使用 $b$ 数组的信息计算。

然后处理出来上文提到的在 $\bmod\ p$ 对应的序列上的连续段左右端点，简单二分即可，计算这个散块。要注意不能算重，**只能统计不在值域散块内的值**的数的量。

最后剩下的就都是整块了，简单使用二维前缀和计算即可。

## Code

本人第一次提交使用的是关同步流的 `cin` 和 `cout`，并没有卡常，一次通过了。

这里给出替换为快读快写的代码。

```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3f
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
template <typename Tp,typename...Ts> static inline void read(Tp&x,Ts&...Args){read(x),read(Args...);}

template <typename Tp> static inline void print(Tp x){
    if(x<0) putchar('-'),x=-x;
    if(x<=9) putchar(x^48);
    else print(x/10),putchar((x%10)^48);
}
template <typename Tp,typename...Ts> static inline void print(Tp x,Ts ...Args){print(x),putchar('\n'),print(Args...);}

int n,type,q,V=200000;
int a[100010];
int P;

int block_length,belong[100010];
int block_begin[320];
int block[320][200010];

int Vblock_length,Vbelong[200010];
int Vblock_begin[450];

vector<int> tmp[450];
int modiv[450][100010];
int g[450][320][450];

int query1(int block_l,int block_r,int l,int r,int L,int R,int p,int x){
    int ans=0;
    for(int i=l;i<block_begin[block_l+1];i++) ans+=(a[i]%p==x&&L<=a[i]&&a[i]<=R);
    for(int i=block_begin[block_r];i<=r;i++) ans+=(a[i]%p==x&&L<=a[i]&&a[i]<=R);
    for(int i=x;i<=R;i+=p) if(L<=i) ans+=block[block_r-1][i]-block[block_l][i];
    return ans;
}

int getl(int p,int x,int pos){
    int l=1,r=n;
    while(l<r){
        int mid=(l+r)>>1;
        if(a[modiv[p][mid]]%p<x) l=mid+1;
        else if(a[modiv[p][mid]]%p==x&&modiv[p][mid]<pos) l=mid+1;
        else r=mid;
    }
    if(a[modiv[p][l]]%p!=x) return -1;
    if(modiv[p][l]<pos) return -1;
    return l;
}

int getr(int p,int x,int pos){
    int l=1,r=n;
    while(l<r){
        int mid=(l+r+1)>>1;
        if(a[modiv[p][mid]]%p>x) r=mid-1;
        else if(a[modiv[p][mid]]%p==x&&modiv[p][mid]>pos) r=mid-1;
        else l=mid;
    }
    if(a[modiv[p][l]]%p!=x) return -1;
    if(modiv[p][l]>pos) return -1;
    return l;
}

int query2(int block_l,int block_r,int l,int r,int L,int R,int p,int x){
    int ans=0;
    for(int i=l;i<block_begin[block_l+1];i++) ans+=(a[i]%p==x&&L<=a[i]&&a[i]<=R);
    for(int i=block_begin[block_r];i<=r;i++) ans+=(a[i]%p==x&&L<=a[i]&&a[i]<=R);

    l=block_begin[block_l+1];
    r=block_begin[block_r]-1;
    block_l=belong[l];
    block_r=belong[r];

    if(l>r) return ans;

    int block_L=Vbelong[L],block_R=Vbelong[R];
    if(block_L==block_R){
        for(int i=L;i<=R;i++) if(i%p==x) ans+=block[block_r][i]-block[block_l-1][i];
    }else{
        for(int i=L;i<Vblock_begin[block_L+1];i++) if(i%p==x) ans+=block[block_r][i]-block[block_l-1][i];
        for(int i=Vblock_begin[block_R];i<=R;i++) if(i%p==x) ans+=block[block_r][i]-block[block_l-1][i];

        if(block_L+1==block_R) return ans;
        
        int ll=getl(p,x,l);
        int rr=getr(p,x,r);

        if(ll==-1||rr==-1||ll>rr) return ans;
        int block_ll=belong[ll],block_rr=belong[rr];

        if(block_ll==block_rr){
            for(int i=ll;i<=rr;i++) ans+=(L<=a[modiv[p][i]]&&a[modiv[p][i]]<=R&&!(Vbelong[a[modiv[p][i]]]==block_L||Vbelong[a[modiv[p][i]]]==block_R));
        }else{
            for(int i=ll;i<block_begin[block_ll+1];i++) ans+=(L<=a[modiv[p][i]]&&a[modiv[p][i]]<=R&&!(Vbelong[a[modiv[p][i]]]==block_L||Vbelong[a[modiv[p][i]]]==block_R));
            for(int i=block_begin[block_rr];i<=rr;i++) ans+=(L<=a[modiv[p][i]]&&a[modiv[p][i]]<=R&&!(Vbelong[a[modiv[p][i]]]==block_L||Vbelong[a[modiv[p][i]]]==block_R));

            if(block_ll+1==block_rr) return ans;
            
            ans+=g[p][block_rr-1][block_R-1]-g[p][block_ll][block_R-1]-g[p][block_rr-1][block_L]+g[p][block_ll][block_L];
        }
    }
    return ans;
}

int main(){
    read(n,type);
    for(int i=1;i<=n;i++) read(a[i]);

    // init 1
    block_length=sqrt(n);
    for(int i=1;i<=n;i++){
        belong[i]=(i-1)/block_length+1;
        if(!block_begin[belong[i]]) block_begin[belong[i]]=i;
    }
    block_begin[belong[n]+1]=n+1;

    for(int i=1;i<=n;i++) block[belong[i]][a[i]]++;
    for(int i=1;i<=belong[n];i++) for(int j=1;j<=V;j++) block[i][j]+=block[i-1][j];

    // init 2
    P=sqrt(V);
    Vblock_length=sqrt(V);
    for(int i=1;i<=V;i++){
        Vbelong[i]=(i-1)/Vblock_length+1;
        if(!Vblock_begin[Vbelong[i]]) Vblock_begin[Vbelong[i]]=i;
    }
    Vblock_begin[Vbelong[V]+1]=V+1;

    for(int nowp=1;nowp<P;nowp++){
        for(int i=1;i<=n;i++) tmp[a[i]%nowp].push_back(i);
        int cnt=0;
        for(int i=0;i<nowp;i++){
            for(int x:tmp[i]) modiv[nowp][++cnt]=x;
            tmp[i].clear();
        }
        for(int i=1;i<=n;i++) g[nowp][belong[i]][Vbelong[a[modiv[nowp][i]]]]++;
        for(int i=1;i<=belong[n];i++) for(int j=1;j<=Vbelong[V];j++) g[nowp][i][j]+=g[nowp][i-1][j];
        for(int i=1;i<=belong[n];i++) for(int j=1;j<=Vbelong[V];j++) g[nowp][i][j]+=g[nowp][i][j-1];
    }

    // calc
    int lastans=0;
    read(q);
    while(q--){
        int l,r,L,R,p,x;read(l,r,L,R,p,x);
        if(type) l^=lastans,r^=lastans,L^=lastans,R^=lastans,p^=lastans,x^=lastans;

        int ans=0;
        int block_l=belong[l],block_r=belong[r];
        if(block_l==block_r) for(int i=l;i<=r;i++) ans+=(a[i]%p==x&&L<=a[i]&&a[i]<=R);
        else{
            if(p>=P) ans=query1(block_l,block_r,l,r,L,R,p,x);
            else ans=query2(block_l,block_r,l,r,L,R,p,x);
        }
        lastans=ans;
        print(lastans),putchar(0xa);
    }
    
    # ifdef TakanashiHoshino
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
