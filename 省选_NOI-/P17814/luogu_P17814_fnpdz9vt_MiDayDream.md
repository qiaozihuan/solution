# 题解：P17814 [ICPC 2019 Nanchang R] Tree
## 闲话
CSP 考前写题解攒 rp，祝大家 CSP rp++。
## 题解
## 思路
首先肯定是要枚举 $\mathrm{LCA}(x,y)$，记它为 $u$，然后考虑去刻画一下条件：

- $x\ne y$；
- $x,y$ 在 $z$ 的不同儿子子树中；
- $dep_x+dep_y-2dep_z\le k$；
- $v_x+v_y=2v_z$。

相当于就是要找满足
$$
v_y=2v_z-v_x
$$
$$
dep_y\le k+2dep_z-dep_x
$$
的点数。由于是有序队，那么答案就要 $\times 2$。

然后考虑启发式合并，每次找重儿子，再将所有轻儿子插入，同时计算更新答案。

那么相当于我们需要一种数据结构，它能支持插入，查询一个特定的权值下所有深度 $\le 2v_z-v_x$ 的点的个数。

不难想到树状数组，考虑对每一个权值开一个树状数组，下标为深度的离散化排名。然后将这些树状数组首尾相接拼成一个大的树状数组即可，具体可以看实现。

空间：$O(n)$，时间 $O(n\log^2 n)$。

完结撒花，RP 加加。
## 代码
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
int n,k,idx,a[100050],d[100050],sz[100050],son[100050],dfn[100050],rk[100050],cnt[100050],st[100050],ln[100050],bs[100050],td[100050],fp[100050],pos[100050],bit[200050],ans;
vc<int> es[100050];

inline void add(int x,int val){
    for(int i = pos[x];i <= ln[a[x]];i+=(i&-i)) bit[i+bs[a[x]]]+=val;
}
inline int query(int x,int val){
    if(x < 0 || x > n || ln[x] == 0) return 0;
    int pos = upper_bound(td+st[x],td+st[x]+ln[x],val)-td-st[x],res = 0;
    for(int i = pos;i;i-=(i&-i)) res+=bit[bs[x]+i];
    return res;
}
inline void dfs1(int u){
    dfn[u] = ++idx;
    rk[idx] = u;
    sz[u] = 1;
    int mx = 0;
    for(int v:es[u]){
        d[v] = d[u]+1;
        dfs1(v);
        sz[u]+=sz[v];
        if(sz[v] > mx) mx = sz[v],son[u] = v;
    }
}
inline void dfs2(int u,bool flag){
    for(int v:es[u]){
        if(v != son[u]) dfs2(v,0);
    }
    if(son[u]) dfs2(son[u],1);
    for(int v:es[u]){
        if(v == son[u]) continue;
        for(int i = dfn[v];i < dfn[v]+sz[v];++i) ans+=2*query(2*a[u]-a[rk[i]],k+2*d[u]-d[rk[i]]);
        for(int i = dfn[v];i < dfn[v]+sz[v];++i) add(rk[i],1);
    }
    add(u,1);
    if(!flag){
        for(int i = dfn[u];i < dfn[u]+sz[u];++i) add(rk[i],-1);
    }
}

signed main(){
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    HACKILLER_FAST;
    cin>>n>>k;
    for(int i = 1;i <= n;++i) cin>>a[i];
    for(int i = 2,x;i <= n;++i){
        cin>>x;
        es[x].pb(i);
    }
    dfs1(1);
    for(int i = 1;i <= n;++i) cnt[a[i]]++;
    int nw = 1;
    for(int i = 0;i <= n;++i) st[i] = nw,nw+=cnt[i];
    for(int i = 0;i <= n;++i) fp[i] = st[i];
    for(int i = 1;i <= n;++i) td[fp[a[i]]++] = d[i];
    for(int w = 0;w <= n;++w){
        if(!cnt[w]){
            ln[w] = 0;
            continue;
        }
        sort(td+st[w],td+st[w]+cnt[w]);
        ln[w] = 0;
        for(int i = 0;i < cnt[w];++i){
            if(!ln[w] || td[st[w]+ln[w]-1] != td[st[w]+i]){
                td[st[w]+ln[w]] = td[st[w]+i];
                ++ln[w];
            }
        }
    }
    nw = 1;
    for(int w = 0;w <= n;++w) bs[w] = nw,nw+=ln[w]+1;
    for(int i = 1;i <= n;++i) pos[i] = lower_bound(td+st[a[i]],td+st[a[i]]+ln[a[i]],d[i])-td-st[a[i]]+1;
    dfs2(1,1);
    cout<<ans;
    ForEverLOVE();
    return 0;
}
//Follow the dream and goes
/*
他们说 一切都是
最好的安排
那就让 爱教我
学会忍耐
我愿意承受 所有
绝望与苦难
如果一切 是最好的
安排
*/
```
