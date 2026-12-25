不用线段树，ODT 等数据结构也能做！

## 做法
首先二分答案。若当前二分到的数为 $x$，把不小于 $x$ 的数改为 $1$，其它的改为 $0$。若最后位置为 $q$ 的数为 $1$，把左端点改为 $x$，否则把右端点改为 $x-1$。容易证明，这样是正确的。

考虑如何将一个 $01$ 序列升序排序，使用 bitset 维护。先数出这个 $01$ 序列中有多少个 $1$，然后把这些 $1$ 全部填充至末尾。把 $0$ 填充至前面。降序排序同理。

区间数 $1$ 可以使用函数 `__builtin_popcountll(x)`。

时间复杂度：$O\left(\dfrac{mn\log n}{w}\right)$。由于 bitset 的常数远比线段树小，所以[可过](https://www.luogu.com.cn/record/292597219)。
:::success[正确代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
int n,m,a[114514],q;ull t[1600],l1[64],r1[64];
struct operation{int op,l,r;}ask[114514];
inline int query(int l,int r){
    int bl=l>>6,br=r>>6,p=l-(bl<<6),q=r-(br<<6),res=0;
    ull tmpl=t[bl],tmpr=t[br];
    if(bl==br)t[bl]&=r1[63-p]&l1[q];
    else{t[bl]&=r1[63-p];t[br]&=l1[q];}
    for(int i=bl;i<=br;++i)res+=__builtin_popcountll(t[i]);
    t[bl]=tmpl;t[br]=tmpr;return res;
}
inline void set0(int l,int r){
    if(l>r)return;
    int bl=l>>6,br=r>>6,p=l-(bl<<6),q=r-(br<<6),res=0;
    if(bl==br)t[bl]&=(p==0?0:l1[p-1])|(q==63?0:r1[62-q]);
    else{t[bl]&=(p==0?0:l1[p-1]);t[br]&=(q==63?0:r1[62-q]);}
    for(int i=bl+1;i<br;++i)t[i]=0;
}
inline void set1(int l,int r){
    if(l>r)return;
    int bl=l>>6,br=r>>6,p=l-(bl<<6),q=r-(br<<6),res=0;
    if(bl==br)t[bl]|=r1[63-p]&l1[q];
    else{t[bl]|=r1[63-p];t[br]|=l1[q];}
    for(int i=bl+1;i<br;++i)t[i]=-1llu;
}
bool check(int x){
    memset(t,0,sizeof(t));
    for(int i=1;i<=n;++i)
        if(a[i]>=x)
            t[i-1>>6]|=1llu<<(i-1&63);
    for(int i=1;i<=m;++i){
        int cnt=query(ask[i].l-1,ask[i].r-1);
        if(ask[i].op){
            set1(ask[i].l-1,ask[i].l+cnt-2);
            set0(ask[i].l+cnt-1,ask[i].r-1);
        }else{
            set1(ask[i].r-cnt,ask[i].r-1);
            set0(ask[i].l-1,ask[i].r-cnt-1);
        }
    }
    return query(q-1,q-1);
}
int main(){
    l1[0]=1;r1[0]=1llu<<63;scanf("%d%d",&n,&m);
    for(int i=1;i<64;++i)r1[i]=r1[i-1]|1llu<<63-i;
    for(int i=1;i<64;++i)l1[i]=l1[i-1]|1llu<<i;
    for(int i=1;i<=n;++i)scanf("%d",&a[i]);
    for(int i=1;i<=m;++i)
        scanf("%d%d%d",&ask[i].op,&ask[i].l,&ask[i].r);
    int l=1,r=n;scanf("%d",&q);
    while(l<r){
        int mid=l+r+1>>1;
        if(check(mid))l=mid;
        else r=mid-1;
    }
    printf("%d",l);
}
```
:::
