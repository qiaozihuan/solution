真正的三维偏序模板。令 $(qa,qb,qc)$ 为一组询问，那么答案就是 $\sum_{i=1}^n[qa\ge a_i \land qb\ge b_i \land qc\ge c_i]$。使用 cdq 分治解决三维偏序即可。注意排序时要把元素放在询问左边。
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
namespace IO{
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
    inline void read(char &x){while(isspace(x=gc()));}
    inline void read(string &x){
        char c=gc();
        while(isspace(c)) c=gc();
        while(!isspace(c)) x.push_back(c),c=gc();
    }
    inline void write(char x){pc(x);}
    inline void write(string x){for(auto c:x) pc(c);}
};using namespace IO;
const int N=2e5+5;
int n,q,v;
int ans[N],b[N];
struct node{
    int a,b,c,id;
}a[N];
inline bool cmp(node a,node b){
    if(a.a!=b.a) return a.a>b.a;
    if(a.b!=b.b) return a.b>b.b;
    if(a.c!=b.c) return a.c>b.c;
    return a.id<b.id;
}
inline bool cmp1(node a,node b){
    if(a.b!=b.b) return a.b>b.b;
    return a.id<b.id;
}
struct BIT{
    int c[N];
    inline int lb(int x){return x&-x;}
    inline void add(int x,int k){for(;x<=v;x+=lb(x))c[x]+=k;}
    inline int ask(int x){int ans=0;for(;x;x-=lb(x))ans+=c[x];return ans;}
    inline int query(int l,int r){return ask(r)-ask(l-1);}
}bit;
void cdq(int l,int r){
    if(l==r) return;
    int mid=(l+r)>>1;
    cdq(l,mid),cdq(mid+1,r);
    int i=l,j=mid+1;
    for(;j<=r;++j){
        while(i<=mid&&a[i].b>=a[j].b){
            if(a[i].id<=n) bit.add(a[i].c,1);
            ++i;
        }
        if(a[j].id>n) ans[a[j].id]+=bit.query(a[j].c,v);
    }
    rep(j,l,i-1) if(a[j].id<=n) bit.add(a[j].c,-1);
    inplace_merge(a+l,a+mid+1,a+r+1,cmp1);
}
signed main(){
    read(n),read(q);
    rep(i,1,n) read(a[i].a),read(a[i].b),b[i]=a[i].c=a[i].a+a[i].b,a[i].id=i;
    rep(i,n+1,n+q) read(a[i].a),read(a[i].b),read(a[i].c),a[i].id=i,b[i]=a[i].c;
    sort(b+1,b+n+1);
    v=unique(b+1,b+n+1)-b-1;
    rep(i,1,n+q) a[i].c=lower_bound(b+1,b+v+1,a[i].c)-b;
    sort(a+1,a+n+q+1,cmp);
    cdq(1,n+q);
    rep(i,n+1,n+q) write(ans[i]),pc('\n');
    return 0;
}
```
