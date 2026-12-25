# 前言
为啥题解没有珂朵莉啊。
# 思路
发现每一次会把第一维合并为一段，所以直接树剖然后用珂朵莉暴力维护即可，你发现第二维就是将第一维不等于 $c$ 的全部覆盖成 $z$ 即可，这种区间覆盖当然也可以写珂朵莉，所以直接两棵珂朵莉就行了，感觉就是暴力啊也非常好写。
# 代码
::::success[AC 代码]
```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define int long long
#define il inline
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=1e6+10;
int n,m;
int dfn[N],sz[N];
int son[N],fat[N];
vector<int>v[N];
struct odt{
    int l,r;
    mutable int v;
    friend bool operator<(const odt&a,const odt&b) {
        return a.l!=b.l?a.l<b.l:a.r<b.r;
    }
};
set<odt>se;
typedef set<odt>::iterator IT;
IT split(int p) {
    auto it=se.lower_bound({p,-1,-1});
    if(it!=se.end()&&it->l==p) {
        return it;
    }
    it--;
    if(it->r<p) return se.end();
    int l=it->l,r=it->r,vl=it->v;
    se.erase(it);
    se.insert({l,p-1,vl});
    return se.insert({p,r,vl}).first;
}
void gai(int l,int r,int x) {
    auto itr=split(r+1),itl=split(l);
    se.erase(itl,itr);
    se.insert({l,r,x});
}
int get(int x) {
    auto it=se.upper_bound({x,n+1,n+1});
    it--;
    return it->v;
}
set<odt>se1;
IT split1(int p) {
    auto it=se1.lower_bound({p,-1,-1});
    if(it!=se1.end()&&it->l==p) {
        return it;
    }
    it--;
    if(it->r<p) return se1.end();
    int l=it->l,r=it->r,vl=it->v;
    se1.erase(it);
    se1.insert({l,p-1,vl});
    return se1.insert({p,r,vl}).first;
}
void gai1(int l,int r,int x,int c) {
    auto itr=split1(r+1),itl=split1(l);
    for(auto it=itl;it!=itr;it++) {
        if(it->v!=x) {
            gai(it->l,it->r,c);
        }
    }
    se1.erase(itl,itr);
    se1.insert({l,r,x});
}
int get1(int x) {
    auto it=se1.upper_bound({x,n+1,n+1});
    it--;
    return it->v;
}
int dep[N];
void dfs(int x,int fa) {
    fat[x]=fa;
    dep[x]=dep[fa]+1;
    sz[x]=1;
    for(auto to:v[x]) {
        if(to==fa) continue;
        dfs(to,x);
        if(sz[to]>sz[son[x]]) son[x]=to;
        sz[x]+=sz[to];
    }
}
int top[N],idx;
void dfs1(int x,int h) {
    top[x]=h;
    dfn[x]=++idx;
    if(!son[x]) return;
    dfs1(son[x],h);
    for(auto to:v[x]) {
        if(to==son[x]||to==fat[x]) continue;
        dfs1(to,to);
    }
}
void solve() {
    in(n),in(m);
    rep(i,1,n-1) {
        int x;
        in(x);
        v[x].pb(i+1);
    }
    dfs(1,0);
    dfs1(1,1);
    se.insert({1,n,0});
    se1.insert({1,n,0});
    int ct=0;
    while(m--) {
        ct++;
        int op;
        in(op);
        if(op==1) {
            int x,c;
            in(x),in(c);
            while(top[x]!=1) {
                gai1(dfn[top[x]],dfn[x],c,ct);
                x=fat[top[x]];
            }
            gai1(1,dfn[x],c,ct);
        }else {
            int x;
            in(x);
            printf("%lld %lld\n",get1(dfn[x]),get(dfn[x]));
        }
    }
}
signed main() {
    while(T--) {
        solve();
    }
    return false;
}
```
::::
