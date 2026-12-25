有一个转化：询问 $[l,r]$ 的和看作在 $l-1$ 和 $r$ 之间连一条边权 $w(l,r)=\gcd(a_l,a_{l+1},\dots,a_r)$ 的边。则询问的变成了整个图的最小生成树。直接用 Prim 做是 $qn^2\log n$ 的，可以获得 $15$ 分。考虑发掘更多性质。

我们发现 $\gcd(a_l,\dots,a_{r-1})\le\gcd(a_l,a_{l+1},\dots,a_r)$，也就是越长的区间边权越小。考虑按照 Prim 的思想，每个点有用的边只有 $(0,i)$ 和 $(i,n)$ 两条边。于是整张图就只有 $O(n)$ 条边了。时间复杂度 $O(qn\log n)$，可以获得 $47$ 分。

继续考虑优化。我们发现，一定存在一个分界点 $p$ 使得 $\forall i\le p,w(0,p)\ge w(p,n),\forall i>p,w(0,p)\le w(p,n)$。这个 $p$ 可以通过线段树二分求出。于是我们就要求 $\sum_{i=1}^p w(0,i)+\sum_{i=p+1}^{n-1} w(i,n)$。这个东西可以分别在线段树上求出。可以把 $\gcd$ 相同的一段区间一起计算，不同的分别递归计算。时间复杂度 $O(q\log n\log V)$。

代码中线段树递归时会传一些前后缀信息的参，要想清楚每个参的意义。
```cpp
#include<bits/stdc++.h>
#ifndef __linux__
#define gc getchar
#define pc putchar
#else
#define gc getchar_unlocked
#define pc putchar_unlocked
#endif
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define per(i,a,b) for(int i=a;i>=b;--i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
template<typename T>
inline void read(T &x){
    x=0;bool f=1;
    char c=gc();
    while(c<'0'||c>'9'){if(c=='-')f=0;c=gc();}
    while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=gc();
    x=f?x:-x;
}
template<typename T>
void write(T x){
    if(x<0) pc('-'),x=-x;
    if(x>9) write(x/10);
    pc(x%10+'0');
}
const int N=1e5+5;
int n,q;
int a[N];
struct SGT{
    #define ls i<<1
    #define rs i<<1|1
    int t[N<<2];
    inline void pushup(int i){
        t[i]=__gcd(t[ls],t[rs]);
    }
    void build(int i,int l,int r){
        if(l==r){
            t[i]=a[l];
            return;
        }
        int mid=l+r>>1;
        build(ls,l,mid);
        build(rs,mid+1,r);
        pushup(i);
    }
    void update(int i,int l,int r,int x,int k){
        if(l==r){
            t[i]=k;
            return;
        }
        int mid=l+r>>1;
        if(x<=mid) update(ls,l,mid,x,k);
        else update(rs,mid+1,r,x,k);
        pushup(i);
    }
    int bnfind(int i,int l,int r,int p,int q){
        if(l==r) return l;
        int mid=l+r>>1;
        int x=__gcd(p,t[ls]),y=__gcd(t[rs],q);
        if(x<=y) return bnfind(ls,l,mid,p,y);
        else return bnfind(rs,mid+1,r,x,q);
    }
    int query1(int i,int l,int r,int p,int v){//后缀
        if(l==r) return __gcd(t[i],v);
        int mid=l+r>>1,x=__gcd(v,t[rs]);
        if(p<=mid) return query1(ls,l,mid,p,x);
        else if(x==__gcd(x,t[ls])) return (mid-l+1)*x+query1(rs,mid+1,r,p,v);
        else return query1(ls,l,mid,p,x)+query1(rs,mid+1,r,p,v);
    }
    int query2(int i,int l,int r,int p,int v){//前缀
        if(l==r) return __gcd(t[i],v);
        int mid=l+r>>1,x=__gcd(v,t[ls]);
        if(p>mid) return query2(rs,mid+1,r,p,x);
        else if(x==__gcd(x,t[rs])) return (r-mid)*x+query2(ls,l,mid,p,v);
        else return query2(rs,mid+1,r,p,x)+query2(ls,l,mid,p,v);
    }
}sgt;
inline void solve(){
    int ans=0,p=sgt.bnfind(1,1,n,0,0);
    ans=sgt.query1(1,1,n,p,0)+sgt.query2(1,1,n,p,0)-sgt.t[1];//-t[1]是因为(0,n)被算了两边
    write(ans),pc('\n');
}
signed main(){
    read(n),read(q);
    rep(i,1,n) read(a[i]);
    sgt.build(1,1,n);
    solve();
    while(q--){
        int x,k;
        read(x),read(k);
        sgt.update(1,1,n,x,k);
        solve();
    }
    return 0;
}
```
