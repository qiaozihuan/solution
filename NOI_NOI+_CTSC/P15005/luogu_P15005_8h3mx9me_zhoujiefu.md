套路拼拼题。

首先观察到题目中只有分裂连通块的操作，于是想到时光倒流，将拆分转化成合并。于是减去人转化为加入人。由于每个点的人数始终非负，合并只会把每个点的幸福值变大，因此答案是具有单调性的，即对于一个时间 $t$ 符合限制，那么 $0\sim t-1$ 一定符合同样的限制。

考虑对于每一个问题暴力枚举，按照时间从后往前暴力做每一个合并和连通块加的操作，使用并查集维护连通块的和可以做到 $O(sd)$ 次并查集操作。

但是对于每一个问题分开做太蠢了。套路的考虑整体二分，不难发现其实可以每一个问题二分一下再用同样的办法检验，而这个形式的问题就可以整体二分优化了。具体地，设当前层的二分范围是 $[l,r]$，检验的时候先把时间 $(mid+1,r]$ 的时间用并查集维护，依次判断每个问题，再分别放到对应的两部分递归下去。

现在又遇到一个问题：整体二分需要撤销当前层的操作再递归一侧，而普通并查集无法删除或撤销。于是我们使用可撤销并查集（其实就是使用一个栈记录下来每一次对并查集元素的修改，然后依次从栈顶复原）维护即可。注意栈要开 $d\log d$ 的空间，因为整体二分有 $\log d$ 层。时间复杂度 $O(d\log d\log n)$，其中 $\log n$ 是并查集的复杂度。
```cpp
#include<bits/stdc++.h>
#ifndef __linux__
#define gc getchar
#define pc putchar
#else
#define gc getchar_unlocked
#define pc putchar_unlocked
#endif
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define ui unsigned int
#define pii pair<int,int>
#define pll pair<ll,ll>
#define pull pair<ull,ull>
#define db double
#define ld long double
#define fi first
#define se second
#define vi vector<int>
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
        x.clear();
        char c=gc();
        while(isspace(c)&&c!=EOF) c=gc();
        while(!isspace(c)&&c!=EOF) x.push_back(c),c=gc();
    }
    inline void write(char x){pc(x);}
    inline void write(string x){for(auto c:x) pc(c);}
};using namespace IO;
const int N=2e5+5;
int n,m,d,s;
int a[N];
pii e[N];
map<pii,bool>mp;
struct Oper{
    int op,x,y;
}op[N];
int fa[N],sz[N],tp;
pii stk[N*20];
ll val[N];
inline int find(int x){return fa[x]==x?x:find(fa[x]);}
inline void merge(int x,int y){
    x=find(x),y=find(y);
    if(x==y) return;
    if(sz[x]>sz[y]) swap(x,y);
    stk[++tp]={x,y};
    fa[x]=y,sz[y]+=sz[x],val[y]+=val[x];
}
struct node{
    int x,y,z,id;
};
int ans[N];
void solve(int l,int r,vector<node>&v){
    if(l==r){
        for(auto x:v) ans[x.id]=l;
        return;
    }
    int mid=(l+r)>>1;
    vector<node>vl,vr;
    vl.reserve(v.size()),vr.reserve(v.size());
    int ntp=tp;
    rep(i,mid+1,r){
        auto[o,x,y]=op[i];
        if(o==1) merge(x,y);
        else val[find(x)]+=y,stk[++tp]={-find(x),y};
    }
    for(auto[x,y,z,id]:v){
        if(val[find(x)]+val[find(y)]>=z) vr.push_back({x,y,z,id});
        else vl.push_back({x,y,z,id});
    }
    solve(l,mid,vl);
    while(tp>ntp){
        auto[x,y]=stk[tp--];
        if(x>0){
            sz[y]-=sz[x],val[y]-=val[x],fa[x]=x;
        }else{
            x=-x,val[x]-=y;
        }
    }
    solve(mid+1,r,vr);
}
signed main(){
    read(n),read(m),read(d),read(s);
    rep(i,1,n) read(a[i]);
    rep(i,1,m){
        int u,v;
        read(u),read(v);
        if(u>v) swap(u,v);
        e[i]={u,v};
        mp[e[i]]=1;
    }
    rep(i,1,d){
        int o,x,y;
        read(o),read(x),read(y);
        if(o==1){
            if(x>y) swap(x,y);
            mp[{x,y}]=0;
        }else a[x]-=y;
        op[i]={o,x,y};
    }
    rep(i,1,n) fa[i]=i,sz[i]=1,val[i]=a[i];
    for(auto it:mp) if(it.se) merge(it.fi.fi,it.fi.se);
    vector<node>v;
    rep(i,1,s){
        int x,y,z;
        read(x),read(y),read(z);
        if(val[find(x)]+val[find(y)]>=z) ans[i]=d+1;
        else v.push_back({x,y,z,i});
    }
    solve(0,d,v);
    rep(i,1,s) write(ans[i]-1),pc('\n');
    return 0;
}
```
