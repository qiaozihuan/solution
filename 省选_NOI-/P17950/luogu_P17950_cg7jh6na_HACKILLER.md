# 题解：P17950 [NCPC 2022] Keyboard Queries
## 思路
简单题，但是场上没调完，输。

首先有一个很显然的 $O(nq\alpha(n))$ 做法，直接考虑用并查集维护有哪些位置是确定相等的，然后每次操作暴力枚举判断和合并即可。

考虑如何优化这件事情，不难想到使用一种数据结构去维护一段区间的哈希值。然后你发现有效的合并至多只有 $O(n)$ 次。

那么你考虑使用线段树去维护区间的哈希值，然后每次二分找到第一个需要去合并的位置，然后暴力合并即可。

由于合并次数上限是 $O(n)$，每次二分的复杂度是 $O(\log n)$，加上线段树那么总复杂度就是 $O(n \log^2 n)$ 的，能过。

另外使用线段树上二分可以做到 $O(n \log n)$ 的，但是我没写。

## 代码（$O(n \log^2 n)$ 版）
```cpp
#include<bits/stdc++.h>
//Things will always be better, just let time play
using namespace std;
#define HACKILLER_FAST ios::sync_with_stdio(false),cin.tie(0)
#define mem(a,val) memset(a,val,sizeof(a))
#define int long long
#define ull unsigned long long
#define db double
#define pii pair<int,int>
#define vc vector
#define pb push_back
#define ls x<<1
#define rs x<<1|1
template<class T>
inline void chkmx(T &a,const T &b){
    if(a < b) a = b;
}
template<class T>
inline void chkmn(T &a,const T &b){
    if(a > b) a = b;
}
namespace MiDayDream_FAST{
    const int S = 1<<20;
    char ib[S],*p = ib,*e = ib;
    char ob[S],*q = ob;
    inline int gc(){
        if(p == e) e = ib+fread(ib,1,S,stdin),p = ib;
        return(p == e) ? EOF : *p++;
    }
    inline void flush(){
        fwrite(ob,1,q-ob,stdout);
        q = ob;
    }
    inline void pc(char c){
        if(q == ob+S) flush();
        *q++ = c;
    }
    inline bool rd(int &x){
        x = 0;
        int f = 1,c = gc();
        while(c != EOF && (c < '0' || c > '9')){
            if(c == '-') f = -1;
            c = gc();
        }
        if(c == EOF) return false;
        while(c >= '0' && c <= '9'){
            x = x*10+(c-'0');
            c = gc();
        }
        x*=f;
        return true;
    }
    inline void wt(int x){
        if(x < 0) pc('-'),x = -x;
        if(x > 9) wt(x/10);
        pc(x%10+'0');
    }
}
inline bool pl(int &x){
    return MiDayDream_FAST::rd(x);
}
inline void pt0(int x){
    MiDayDream_FAST::wt(x);
}
inline void pt1(int x){
    MiDayDream_FAST::wt(x),MiDayDream_FAST::pc(' ');
}
inline void pt2(int x){
    MiDayDream_FAST::wt(x),MiDayDream_FAST::pc('\n');
//  for(int i = x.len-1;i >= 0;--i) MiDayDream_FAST::wt(x.a[i]);
//  MiDayDream_FAST::pc('\n');
}
inline void PC(char c){
    MiDayDream_FAST::pc(c);
}
inline char GC(){
    return MiDayDream_FAST::gc();
}
inline void ForEverLOVE(){
    MiDayDream_FAST::flush();
}
int n,Q,op,l,r,x,y;

namespace rainy{
    int fa[100050],sz[100050];
    vc<int> lst[100050];
    inline int fd(int x){
        if(fa[x] == x) return x;
        return fa[x] = fd(fa[x]);
    }
    inline void merge(int u,int v){
        int fu = fd(u),fv = fd(v);
        if(fu == fv) return ;
        if(sz[fu] < sz[fv]) swap(fu,fv);
        fa[fv] = fu,sz[fu]+=sz[fv];
    }
}
namespace night{
    constexpr ull BASE = 5281945,mod = 1e9+9;
    ull p[100050];
    struct SGT{
        int len,tag;
        ull val1,val2;
    }tr[400050];
    inline void pushup(int x){
        tr[x].val1 = (tr[ls].val1+tr[rs].val1*p[tr[ls].len])%mod;
        tr[x].val2 = (tr[rs].val2+tr[ls].val2*p[tr[rs].len])%mod;
    }
    inline void pushdown(int x){
        if(tr[x].tag){
            tr[ls].val1 = tr[x].val1/p[tr[rs].len],tr[rs].val1 = tr[x].val1%p[tr[rs].len];
            tr[ls].val2 = tr[x].val2%p[tr[ls].len],tr[rs].val2 = tr[x].val2/p[tr[ls].len];
            tr[ls].tag = tr[rs].tag =  1;
            tr[x].tag = 0;
        }
    }
    inline void build(int x,int l,int r){
        tr[x].len = r-l+1;
        if(l == r){
            tr[x].val1 = tr[x].val2 = l;
            return ;
        }
        int mid = l+r>>1;
        build(ls,l,mid),build(rs,mid+1,r);
        pushup(x);
        //pt1(l),pt1(r),pt2(tr[x].val1);
    }
    inline ull split(ull x,int ql,int qr,int l,int r){
        ull rr = x%p[qr-l+1];
        return rr/p[qr-r];
    }
    inline void chg(int x,int l,int r,int pos,ull val){
        if(l == r){
            tr[x].val1 = tr[x].val2 = val%mod;
            return;
        }
        int mid = (l+r)>>1;
        if(pos <= mid) chg(ls,l,mid,pos,val);
        else chg(rs,mid+1,r,pos,val);
        pushup(x);
    }
    inline void chg1(int x,int l,int r,int ql,int qr,ull val){
        if(l > qr || r < ql) return ;
        if(ql <= l && r <= qr){
            tr[x].val1 = split(val,ql,qr,l,r);
            //pt1(l),pt1(r),pt2(tr[x].val1);
            tr[x].tag = 1;
            return ;
        }
        pushdown(x);
        int mid = l+r>>1;
        chg1(ls,l,mid,ql,qr,val),chg1(rs,mid+1,r,ql,qr,val);
        pushup(x);
    }
    inline void chg2(int x,int l,int r,int ql,int qr,ull val){
        if(l > qr || r < ql) return ;
        if(ql <= l && r <= qr){
            tr[x].val2 = split(val,ql,qr,l,r);
            //pt1(l),pt1(r),pt2(tr[x].val2);
            tr[x].tag = 1;
            return ;
        }
        pushdown(x);
        int mid = l+r>>1;
        chg2(ls,l,mid,ql,qr,val),chg2(rs,mid+1,r,ql,qr,val);
        pushup(x);
    }
    inline ull query1(int x,int l,int r,int ql,int qr){
        if(l > qr || r < ql) return 0;
        if(ql <= l && r <= qr) return tr[x].val1;
        pushdown(x);
        int mid = l+r>>1;
        int res = query1(ls,l,mid,ql,qr);
        return res+query1(rs,mid+1,r,ql,qr)*p[tr[ls].len];
    }
    inline ull query2(int x,int l,int r,int ql,int qr){
        if(l > qr || r < ql) return 0;
        if(ql <= l && r <= qr) return tr[x].val2;
        pushdown(x);
        int mid = l+r>>1;
        int res = query2(rs,mid+1,r,ql,qr);
        return res+query2(ls,l,mid,ql,qr)*p[tr[rs].len];
    }
    inline SGT merge(SGT a,SGT b){
        if(a.len == 0) return b;
        if(b.len == 0) return a;
        SGT res;
        res.len = a.len+b.len;
        res.tag = 0;
        res.val1 = (a.val1+b.val1*p[a.len])%mod;
        res.val2 = (b.val2+a.val2*p[b.len])%mod;
        return res;
    }
    inline SGT query(int x,int l,int r,int ql,int qr){
        if(l > qr || r < ql) return {0,0,0,0};
        if(ql <= l && r <= qr) return {tr[x].len,tr[x].tag,tr[x].val1,tr[x].val2};
        int mid = (l+r)>>1;
        return merge(query(ls,l,mid,ql,qr),query(rs,mid+1,r,ql,qr));
    }
    inline void init(){
        p[0] = 1;
        for(int i = 1;i <= n;++i) p[i] = p[i-1]*BASE%mod;
        build(1,1,n);
    }
}
inline void unite(int u, int v){
    u = rainy::fd(u),v = rainy::fd(v);
    if(u == v) return ;
    if(rainy::sz[u] < rainy::sz[v]) swap(u,v);
    for(int pos : rainy::lst[v]) night::chg(1,1,n,pos,u);
    rainy::lst[u].insert(rainy::lst[u].end(), rainy::lst[v].begin(),rainy::lst[v].end());
    rainy::lst[v].clear();
    rainy::fa[v] = u;
    rainy::sz[u]+=rainy::sz[v];
}
inline bool cmp(int l,int len,int r){
    if(len == 0) return true;
    return night::query(1,1,n,l,l+len-1).val1 == night::query(1,1,n,r-len+1,r).val2;
}
inline void out1(){
    PC('E'),PC('q'),PC('u'),PC('a'),PC('l');
    PC('\n');
}
inline void out2(){
    PC('N'),PC('o'),PC('t'),PC(' '),PC('e'),PC('q'),PC('u'),PC('a'),PC('l');
    PC('\n');
}
inline void out3(){
    PC('U'),PC('n'),PC('k'),PC('n'),PC('o'),PC('w'),PC('n');
    PC('\n');
}

signed main(){
    //freopen("string.in","r",stdin);
    //freopen("string.out","w",stdout);
    //HACKILLER_FAST;
    pl(n),pl(Q);
    for(int i = 1;i <= n;++i){
        rainy::fa[i] = i;
        rainy::sz[i] = 1;
        rainy::lst[i].pb(i);
    }
    if(n <= 5000){
        while(Q--){
            pl(op),pl(l),pl(r);
            if(op == 1){
                for(int i = l;i < (r+l+1)/2;++i) rainy::merge(i,r+l-i);
            }
            else{
                pl(x),pl(y);
                if(y-x+1 != r-l+1){
                    out2();
                    continue;
                }
                bool flag = true;
                for(int i = l;i <= r;++i){
                    int j = x+i-l;
                    //cerr<<i<<' '<<j<<'\n';
                    if(rainy::fd(i) != rainy::fd(j)){
                        out3();
                        flag = false;
                        break;
                    }
                }
                if(flag == true) out1();
            }
        }
        ForEverLOVE();
        return 0;
    }
    using namespace night;
    init();
    //for(int i = 1;i <= n;++i){
    //    for(int j = i;j <= n;++j) pt1(i),pt1(j),pt2(query1(1,1,n,i,j));
    //}
    while(Q--){
        pl(op),pl(l),pl(r);
        if(op == 1){
            while(1){
                int ll = 0,rr = (r-l+1)/2,res = 0;
                while(ll <= rr){
                    int mid = ll+rr>>1;
                    if(cmp(l,mid,r)) res = mid,ll = mid+1;
                    else rr = mid-1;
                }
                if(res >= (r-l+1)/2) break;
                unite(l+res,r-res);
            }
        }
        else{
            pl(x),pl(y);
            if(y-x+1 != r-l+1){
                out2();
                continue;
            }
            if(night::query(1,1,n,l,r).val1 == night::query(1,1,n,x,y).val1) out1();
            else out3();
        }
    }
    ForEverLOVE();
    return 0;
}
//Follow the dream and goes
//yuyeqingge

```
