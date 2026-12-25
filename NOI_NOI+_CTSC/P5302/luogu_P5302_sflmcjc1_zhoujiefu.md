写一发题解以纪念这道让我总共写和调了五个半小时的题。

## 题目理解
我们发现这道题是两道题拼起来的。一部分是处理被看到的点，一部分是处理每个交点如何决策。

## 做法
### 部分 1
先把所有交点搞出来。我们发现，所有 $y_{i,0}<y_{j,0}$ 且 $y_{i,1}>y_{j,1}$ 的 $(i,j)$ 都可以贡献一个交点。我们可以开一个 `set` 来维护，和普通二维偏序本质差不多，也可以写一个分治。当我们统计出了每一对 $(i,j)$，我们要算两条直线的交点。每条直线都过 $(x_st,y_{i,0})$ 和 $(x_ed,y_{i,1})$ 两点。我们可以算出它的方程。两条直线的交点也就可以求了。
### 部分 2
我们要看有多少个交点被矩形覆盖了。因为这些矩形是斜着的，不好处理，所以我们可以把每个点 $(x,y)$ 变成 $(x+y,x-y)$，这就是把坐标系转了 $45°$。于是就变成一个经典扫描线模型了。在扫到每个矩形左侧时个对应高度加一，扫出这个矩形时给对应高度减一即可。每次查询一个点所对应的高度矩形数是否大于一即可计算答案。
### 部分 3
显然，每个交点都让原本在上的飞机在上是显然合法的。于是，我们只需要求最多交换多少个位置可以使排列最后不变。这也是经典问题。令 $p_i$ 表示右边第 $i$ 个点在左边的位置，连一条 $i\to p_i$ 的边，求置换环个数 $cnt$，答案就是 $n-cnt$。
### 细节
由于交点是小数，所以得先离散化。具体地，把所有点的下标和有用的矩形边界扔到一起排序离散化。注意精度问题。笔者在调题的时候遇到了 $0.5\neq0.5$ 的问题，所以被迫手写了去重和二分。

## 代码
当个乐子看吧，跑的慢得要死。
```cpp
#include<bits/stdc++.h>
using namespace std;
#ifndef __linux__
#define gc getchar
#define pc putchar
#else
#define gc getchar_unlocked
#define pc putchar_unlocked
#endif
#define int long long
#define db long double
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
        x.clear();
        char c=gc();
        while(isspace(c)&&c!=EOF) c=gc();
        while(!isspace(c)&&c!=EOF) x.push_back(c),c=gc();
    }
    inline void write(char x){pc(x);}
    inline void write(string x){for(auto c:x) pc(c);}
};using namespace IO;
const int N=5e6+5;
const db eps=1e-6;
inline bool equ(db a,db b){return fabs(a-b)<eps;}
int n,k,a,b,c,xst,xed,tot,all;
struct node{
    int s,e;
    friend bool operator<(node a,node b){return a.e<b.e;}
}y[N];
inline bool cmps(node a,node b){
    return a.s<b.s;
}
inline bool Cmp(node &a,node &b){return a.e<b.e;}
struct peop{
    int p,q,r;
}d[N];
int p[N];
pii t[N];
vector<pair<db,db>>cro;
struct line{
    db k,b;
    line(int y1,int y2){k=1.0*(y1-y2)/(xst-xed),b=y1-k*xst;}
};
inline pair<db,db> getc(node a,node b){
    line l1(a.s,a.e),l2(b.s,b.e);
    db k1=l1.k,b1=l1.b,k2=l2.k,b2=l2.b;
    db x=(b2-b1)/(k1-k2),y=(k1*b2-k2*b1)/(k1-k2);
    return {x,y};
}
inline int getv(vector<db>&v,db x){
    int l=0,r=v.size();
    while(l<r){
        int mid=l+(r-l)/2;
        if(v[mid]<x-eps) l=mid+1;
        else r=mid;
    }
    return l+1;
}
struct scan{
    int x,y1,y2,k;
}v[N];
inline bool cmp(scan a,scan b){
    if(a.x!=b.x) return a.x<b.x;
    return a.y2>b.y2;
}
struct BIT{
    int c[N];
    inline int lb(int x){return x&-x;}
    inline void add(int x,int k){for(;x<=all;x+=lb(x))c[x]+=k;}
    inline int ask(int x){int ans=0;for(;x;x-=lb(x))ans+=c[x];return ans;}
    inline void add(int l,int r,int x){add(l,x),add(r+1,-x);}
}bit;
bool vis[N];
void dfs(int u){
    vis[u]=1;
    if(!vis[p[u]]) dfs(p[u]);
}
signed main(){
    read(n),read(a),read(b),read(c),read(xst),read(xed);
    rep(i,1,n) read(y[i].s);
    rep(i,1,n) read(y[i].e),t[i]={y[i].e,i};
    sort(t+1,t+n+1);
    rep(i,1,n) p[t[i].se]=i;
    // rep(i,1,n) cerr<<p[i]<<' ';
    int cnt=0;
    rep(i,1,n) if(!vis[i]) dfs(i),++cnt;
    sort(y+1,y+n+1,cmps);
    set<node>s;
    per(i,n,1){
        auto it=s.begin();
        node now={y[i].s,y[i].e};
        while(it!=s.end()&&(*it).e<y[i].e) cro.push_back(getc(*it,now)),++it;
        s.insert(now);
    }
    read(k);
    rep(i,1,k) read(d[i].p),read(d[i].q),read(d[i].r);
    for(auto &p:cro){
        db x=p.fi,y=p.se;
        p.fi=x+y,p.se=x-y;
    }
    vector<db>px,py;
    for(auto p:cro) px.push_back(p.fi),py.push_back(p.se);
    rep(i,1,k){
        int x=d[i].p,y=d[i].q;
        d[i].p=x+y,d[i].q=x-y;
        px.push_back(d[i].p-d[i].r),px.push_back(d[i].p+d[i].r);
        py.push_back(d[i].q-d[i].r),py.push_back(d[i].q+d[i].r);
    }
    sort(px.begin(),px.end()),sort(py.begin(),py.end());
    vector<db>xx,yy;
    xx.push_back(px[0]),yy.push_back(py[0]);
    rep(i,1,(int)px.size()-1) if(!equ(px[i],px[i-1])) xx.push_back(px[i]);
    rep(i,1,(int)py.size()-1) if(!equ(py[i],py[i-1])) yy.push_back(py[i]);
    px=xx,py=yy;
    // cerr<<"size:"<<xx.size()<<' '<<yy.size()<<'\n';
    all=py.size();
    // for(db x:px) cerr<<x<<' ';cerr<<'\n';
    // for(db y:py) cerr<<y<<' ';cerr<<'\n';
    for(auto p:cro) v[++tot]={getv(px,p.fi),getv(py,p.se),0,0};
    // rep(i,1,cro.size()) cerr<<v[i].x<<' '<<v[i].y1<<'\n';
    rep(i,1,k){
        int y1=getv(py,d[i].q-d[i].r),y2=getv(py,d[i].q+d[i].r);
        v[++tot]={getv(px,d[i].p-d[i].r),y1,y2,1};
        v[++tot]={getv(px,d[i].p+d[i].r)+1,y1,y2,-1};
        // cerr<<getv(px,d[i].p-d[i].r)<<"<=x<="<<getv(px,d[i].p+d[i].r)<<","<<y1<<"<=y<="<<getv(py,d[i].q+d[i].r)<<'\n';
    }
    sort(v+1,v+tot+1,cmp);
    int ans=0;
    rep(i,1,tot){
        if(!v[i].y2) ans+=(bit.ask(v[i].y1)>0);
        else bit.add(v[i].y1,v[i].y2,v[i].k);
    }
    ans*=c;
    cnt=n-cnt;
    int ans1=ans+cro.size()*a,ans2=ans+cnt*a+((int)cro.size()-cnt)*b;
    if(a<b) write(ans1),pc(' '),write(ans2);
    else write(ans2),pc(' '),write(ans1);
    return 0;
}
```
