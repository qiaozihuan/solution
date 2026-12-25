大家都在说本题，其实本题挺像三位偏序板子的，我就重点说一说算法吧。

---

前置知识：

- [P10815 【模板】快速读入](https://www.luogu.com.cn/problem/P10815)（没错，这题特别特别卡常）
- [P3374 【模板】树状数组 1](https://www.luogu.com.cn/problem/P3374)

---

三维偏序是 CDQ 分治的一个分支，也是一个重要应用。CDQ 分治的其他应用包括 CDQ 分治优化 DP、ex 斜率优化 DP 等。

想必大家都听过分治这个思想吧（类似线段树），CDQ 分治也是如此，通过把序列分成左右两端最后合并答案，能够把时间复杂度降到 $O(n\log n)$ 级别。

首先把序列按 $a_i$ 从小到大排序。

假如我们现在已经写好了 `CDQ(l,r)`，并且已经求出了 `CDQ(l,mid)` 和 `CDQ(mid+1,r)`，那么我们要求的就是在 $1\leq p\leq mid,mid+1\leq q\leq r$ 中，有多少数对 $(p,q)$ 满足 $a_p<a_q,b_p<b_q,c_p<c_q$。

由于此时 $a$ 有序，条件转化为 $p<q$，一定满足，所以我们只看后两个条件。我们把 $[l,mid],(mid,r]$ 两段按 $b_i$ 排序，然后使用双指针，枚举每个 $q$ 时把所有 $b_p<b_q$ 的 $c_p$ 插入树状数组，然后查找 $<c_q$ 的 $c_p$ 有多少个，统计答案。

三维偏序的一个经典通用优化就是把 $a_i,b_i,c_i$ 均相同的点合并成一个点，答案的权重也为合并的数量。

时间复杂度就是分治的 $O(\log n)$ 加上统计答案双指针的 $O(n)$ 和树状数组的 $O(\log n)$ 等于 $O(n\log^2 n)$。

代码（注意，本题特别卡常）：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+1;
int n,k,l1,l2,b[N];
long long ans;
struct node{
    int a,b,c,cnt,ans;
}a[N],c[N];
inline bool chkdiff(node x,node y){
    return (x.a!=y.a)||(x.b!=y.b)||(x.c!=y.c);
}
inline bool cmp(node x,node y){
    if(x.a!=y.a) return x.a<y.a;
    if(x.b!=y.b) return x.b<y.b;
    return x.c<y.c;
}
inline bool cmp1(node x,node y){
    if(x.b!=y.b) return x.b<y.b;
    return x.c<y.c;
}
inline void add(int x,int k){
    for(;x<=n;x+=x&-x) b[x]+=k;
}
inline int qsum(int x){
    int ans=0;
    for(;x;x-=x&-x) ans+=b[x];
    return ans;
}
inline void CDQ(int l,int r){
    if(l==r) return;
    int mid=(l+r)>>1;
    CDQ(l,mid);
    CDQ(mid+1,r);
    sort(c+l,c+mid+1,cmp1);
    sort(c+mid+1,c+r+1,cmp1);
    int p=l,q=mid+1;
    while(q<=r){
        while(p<=mid&&c[p].b<=c[q].b){
            add(c[p].c,c[p].cnt);
            ++p;
        }
        c[q].ans+=qsum(c[q].c);
        ++q;
    }
    for(int i=l;i<p;++i) add(c[i].c,-c[i].cnt);
}
inline char get(){
    static char buf[1000010],*p1=buf,*p2=buf;
    return p1==p2&&(p2=(p1=buf)+fread(buf,1,1000010,stdin),p1==p2)?EOF:*p1++;
}
inline int read(){
    int x=0;
    char ch=get();
    while(ch<'0'||ch>'9') ch=get();
    while(ch>='0'&&ch<='9') x=(x<<1)+(x<<3)+(ch^48),ch=get();
    return x;
}
int main(){
    n=read();
    for(int i=1;i<=n;++i) read();
    for(int i=1;i<=n;++i) a[read()].a=i;
    for(int i=1;i<=n;++i) a[read()].b=i;
    for(int i=1;i<=n;++i) a[read()].c=i;
    sort(a+1,a+1+n,cmp);
    for(int i=1;i<=n;++i){
        ++l1;
        if(chkdiff(a[i],a[i+1])){
            c[++l2]={a[i].a,a[i].b,a[i].c,l1};
            l1=0;
        }
    }
    CDQ(1,l2);
    for(int i=1;i<=l2;++i) ans+=c[i].ans;
    printf("%lld",ans);
}
```
