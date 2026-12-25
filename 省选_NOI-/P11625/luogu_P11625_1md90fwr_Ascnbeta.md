独立切题很爽，记录一下思维过程。

## 题目大意
给定 $q$ 个区间 $[l,r]$，求每个区间里满足逆序对数 $\ge c$ 且 $\le d$ 的子区间数。

## 思路分析
首先我们肯定要求逆序对，显然的是这题肯定用树状数组而非归并求逆序对数。

因为序列是静态的，所以我们考虑将询问离线，使用扫描线的方法。

考虑一个询问区间 $[l,r]$，显然它的所有子区间都可以按右端点进行归类。所以我们可以考虑当扫描线扫到右端点时，把所有以该点为右端点满足条件的区间的贡献维护在左端点上，或者说假设 $y$ 是目前扫描线的右端点，对于所有以 $y$ 为右端点的区间 $[x,y]$，如果这个区间满足条件，就在 $x$ 上增加 $1$ 的贡献。

这样回答询问时，如果我们目前扫描线的端点就是询问区间右端点 $r$，则 $[l,r]$ 的贡献和就是这次询问的答案。因为如果这个贡献出现在 $[l,r]$ 里，那么它的位置就是满足条件区间的左端点，而它的右端点因为扫描线到了 $r$，所以一定小于等于 $r$，这样这个区间就会对询问产生贡献，这样就保证了统计到的贡献不多不少。

但是我们还有一个问题，就是不能够快速地求出对于右端点为 $y$ 的区间 $[x,y]$，有哪些 $x$ 使得区间 $[x,y]$ 满足条件。

思考一下可以发现，如果右端点固定，随着左端点左移，区间逆序对数单调不减。换句话说，满足条件的区间左端点一定是一个连续的区间。这样在最后统计贡献的时候我们可以利用**线段树区间求和与查询**来进行统计。

但是光知道连续还没什么用，但是有单调性我们可以考虑二分，这样我们就需要快速求出 $[l,r]$ 逆序对数，然后你就可以开始挑战图灵奖了。

说人话就是这么做不行，那怎么办呢？

考虑整个过程，你会发现对于一个右端点的所有满足条件区间的左端点区间，伴随着右端点右移，这个满足条件的区间左右端点也是单调不降的。

所以在树状数组求逆序对的时候我们维护两个指针 $l,r$，$l$ 表示对于目前的右端点 $y$，$[l,y]$ 是长度最长的能使区间逆序对数 $\le d$ 的区间，$[r,y]$ 是长度最短的能使区间逆序对数 $\ge c$ 的区间。如何维护指针？我们可以利用单调性，指针的右移相当于撤销这个点原来对逆序对的贡献。我们求出这个贡献，看看删去之后还能否满足条件，如果可以就右移。这样我们就做完了。

## 具体实现
双指针实现起来不是那么容易，这里使用两个树状数组分别来进行维护 $l,r$，可以参照代码进行理解。
```cpp
#include <bits/stdc++.h>
typedef long long ll;
using namespace std;
inline void read(ll &x){
    x=0;int f=1;char ch=getchar();
    while (ch<'0'||ch>'9') {
        if (ch=='-') f=-1;
        ch=getchar();
    }
    while (ch>='0'&&ch<='9') {
        x=(x<<3)+(x<<1)+(ch^48);
        ch=getchar();
    }
    x*=f;
}
inline void read(int &x){
    x=0;int f=1;char ch=getchar();
    while (ch<'0'||ch>'9') {
        if (ch=='-') f=-1;
        ch=getchar();
    }
    while (ch>='0'&&ch<='9') {
        x=(x<<3)+(x<<1)+(ch^48);
        ch=getchar();
    }
    x*=f;
}//IO
const int maxn = 5e5+20;
int n,q;
ll c,d;
ll t1[maxn],t2[maxn];//1是用来维护r的，2是用来维护l的。
int a[maxn];
inline int lowbit(int x) {
    return x&-x;
}
inline void modifyc(int p,int x) {
    while (p <= 5e5) {
        t1[p] += x;
        p += lowbit(p);
    }
}
inline ll queryc(int p) {
    ll ret = 0;
    while (p > 0) {
        ret += t1[p];
        p -= lowbit(p);
    }
    return ret;
}
inline void modifyd(int p,int x) {
    while (p <= 5e5) {
        t2[p] += x;
        p += lowbit(p);
    }
}
inline ll queryd(int p) {
    ll ret = 0;
    while (p > 0) {
        ret += t2[p];
        p -= lowbit(p);
    }
    return ret;
}
struct zone{
    int l,r,id;
    ll ans;
    bool operator < (const zone &y) const {
        return r < y.r;
    }
}z[maxn];
bool cmp(const zone &x,const zone &y) {
    return x.id < y.id;
}
ll cntc = 0,cntd = 0;
inline bool checkc(int p) {
    ll tmp = queryc(a[p]-1);//我们求出取消当前r对逆序对的贡献会减少的逆序对数
    if (cntc - tmp >= c) {//如果发现去掉之后逆序对数仍大于等于c，那么说明目前的r不是最大的，继续右移
        modifyc(a[p],-1);//撤销a[r]对逆序对的贡献
        cntc -= tmp;
        return true;
    }
    else return false;
}
//以下是线段树区间加区间求和板子
#define ls p<<1
#define rs p<<1|1
ll sum[maxn<<2],tag[maxn<<2];
inline void pushup(int p) {
    sum[p] = sum[ls] + sum[rs];
}
inline void pushdown(int p,int l,int r) {
    int mid = (l + r) >> 1;
    sum[ls] += tag[p]*(mid-l+1);
    sum[rs] += tag[p]*(r-mid);
    tag[ls] += tag[p];
    tag[rs] += tag[p];
    tag[p] = 0;
}
inline void modify(int p,int s,int e,int v,int l,int r) {
    if (s <= l && r <= e) {
        sum[p] += 1ll*v*(r-l)+1;
        tag[p] += 1ll*v;
        return;
    }
    int mid = (l + r) >> 1;
    if (l != r && tag[p]) pushdown(p,l,r);
    if (s <= mid) modify(ls,s,e,v,l,mid);
    if (e > mid) modify(rs,s,e,v,mid+1,r);
    pushup(p); 
}
inline ll query(int p,int s,int e,int l,int r) {
    if (s <= l && r <= e) {
        return sum[p];
    }
    int mid = (l + r) >> 1;
    if (l != r && tag[p]) pushdown(p,l,r);
    ll ret = 0;
    if (s <= mid) ret += query(ls,s,e,l,mid);
    if (e > mid) ret += query(rs,s,e,mid+1,r);
    return ret;
}
int main () {
    read(n),read(c),read(d);
    for (int i = 1; i <= n; i++) read(a[i]);
    read(q);
    for (int i = 1; i <= q; i++) read(z[i].l),read(z[i].r),z[i].id=i;
    sort(z+1,z+q+1);//询问离线按右端点排序。
    int l = 1,r = 1;
    int cur = 1;
    for (int i = 1; i <= n; i++) {
        ll tmp = queryc(5e5)-queryc(a[i]);
        cntc += tmp;//计算右端点为i时新增的逆序对
        modifyc(a[i],1);//添加a[i]对逆序对的贡献
        if (cntc >= c) {//如果个数超过c，尝试是否能右移r
            while (r<=i&&checkc(r)) ++r;//能右移就右移，注意不要超过i
        }
        tmp = queryd(5e5)-queryd(a[i]);
        cntd += tmp;
        modifyd(a[i],1);//同上，只不过是为了维护逆序对数不要超过d
        if (cntd > d) {//如果个数超过d，尽力右移
            do{
                tmp = queryd(a[l]-1);
                modifyd(a[l],-1);
                cntd -= tmp;
                ++l;//撤销a[l]对逆序对贡献
            }while(l<i&&cntd>d);//使用do while是因为进入if代表当前l已经非法，必须先考虑右移，注意我们允许l越界1位（因为可能出现对于目前右端点i没有合法l,r的情况，这时让l>r就可以）
        }
        if (l<=r&&cntc>=c&&cntd<=d) modify(1,l,r,1,1,n);//只有目前区间合法才能对答案产生贡献
        while (z[cur].r <= i && cur <= q) {
            z[cur].ans = query(1,z[cur].l,z[cur].r,1,n);
            ++cur;
        }//离线回答询问
    }
    sort(z+1,z+q+1,cmp);
    for (int i = 1; i <= q; i++) {
        printf("%lld\n",z[i].ans);
    }
    return 0;
}
```
