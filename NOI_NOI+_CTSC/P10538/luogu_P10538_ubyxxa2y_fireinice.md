赛时想了一个单根号但一直 T，赛后过了。

肯定考虑点边互换，容易发现 $(u_i, v_i, a_i, b_i, c_i)$ 要想更新 $(u_j, v_j, a_j, b_j, c_j)$ 会满足 $a_i < b_i < a_j < b_j$，于是可以扫时间去更新。同时饭肯定尽量在车上吃，所以设到第 $i$ 条边终点的花费为 $w_i$，转移是 $w_j = w_i + c_j + \mathrm{cost}(b_i, c_j) \cdot T_{b_i}$，$\mathrm{cost}(l, r)$ 表示被 $l, r$ 完全包含的吃饭区间数量。

于是扫描线扫边的起点时间 $a$，则每次会：
- 插入一条边，即单点修改某个 $w_i$。
- 加入一个新的吃饭区间 $[l, r] (r < a)$ 的贡献，即所有 $b_i < l$ 的区间 $\mathrm{cost}$ 值加一。
- 算当前边的答案，即给定 $k$ 查 $\min_{b_i=k} w_i + \mathrm{cost}(b_i + c_j)T_{b_i}$。

于是它变成一个数据结构题。没有 $k$ 的限制的话是 KTT 板子，即可以把每个 $i$ 的贡献看成 $T_{b_i}x + w_i$ 的一次函数，要支持单点修改和区间对函数平移，查询最小值。有的话看着很难 Poly log 考虑分块，对序列分块，仿照 KTT 对每个块维护每个 $k$ 的答案和这个块发生线段切换的时间，单点修改直接重构，区间加如果超过切换时间暴力重构，就是对的。

诶但这个势能怎么分析？显然对一个颜色，答案关于平移的值 $x$ 是一个下凸壳，最多有 $O(n)$ 段，再发现每次修改都是把函数向下平移，不可能露出新的段，所以一个块最多切换 $\sqrt n$ 次，复杂度 $n\sqrt n$。

如果可能向上平移呢？相当于再支持删线段，发现相当于每个线段有一个 $x < lim_i$ 的范围限制。由上包络线结论切换次数仍然是线性的。

code:
```cpp
#include "train.h"
#include<set>
#include<iostream>
#include<cstdio>
#include<algorithm>
#include<vector>
#include<cstring>
#include<array>
#define endl '\n'
using namespace std;
using ll = long long;
using pi2 = array<int,2>;
using pi3 = array<int,3>;
using pi5 = array<int,5>;
using pl2 = array<ll,2>;
typedef vector<int> veci;
const int N=1e5+500,S=5000;
const ll inf=1e15;
using Line = array<ll,2>;
ll switch_time(Line cur,Line b){
    if(cur[1]<=b[1])return inf;
    return  (b[0]-cur[0])/(cur[1]-b[1]);
}
ll eval(Line l,int x){
    return l[1]*x+l[0];
}
struct DS{
    int col[N];
    Line a[N];
    ll mt[S];
    int tag[S];
    int ans[S][S];
    vector<pi2> cp[N];
    int B=320;
    int n;
    int blk(int x){
        return (x-1)/B+1;
    }
    int lft(int x){
        return min(n+1,(x-1)*B+1);
    }
    void init(){
        for(int b=1;b<=blk(n);b++){
            vector<int> cs;
            for(int i=lft(b);i<lft(b+1);i++)
                cs.push_back(col[i]);
            sort(cs.begin(),cs.end()),cs.erase(unique(cs.begin(),cs.end()),cs.end());
            for(int i=0;i<cs.size();i++)
                cp[cs[i]].push_back({b,i+1});
            for(int i=lft(b);i<lft(b+1);i++)
                col[i]=lower_bound(cs.begin(),cs.end(),col[i])-cs.begin()+1;
        }
        for(int b=1;b<=blk(n);b++)
            remake(b);
    }
    void remake(int b){
        for(int i=lft(b);i<lft(b+1);i++)ans[b][col[i]]=-1;
        for(int i=lft(b);i<lft(b+1);i++)
            a[i][0]+=a[i][1]*tag[b],
            ans[b][col[i]]=(ans[b][col[i]]==-1||a[i]<a[ans[b][col[i]]])?i:ans[b][col[i]];
        tag[b]=0;
        mt[b]=inf;
        for(int i=lft(b);i<lft(b+1);i++)    
            if(i!=ans[b][col[i]])
                mt[b]=min(mt[b],switch_time(a[ans[b][col[i]]],a[i]));
    }
    void pset(int p,ll x){
        a[p][0]=x;
        remake(blk(p));
    }
    ll query(int c){
        ll res=inf;
        for(pi2 p:cp[c])
            res=min(res,eval(a[ans[p[0]][p[1]]],tag[p[0]]));
        return res;
    }
    void range_add(int p){
        for(int i=1;i<blk(p);i++){
            tag[i]++;
            if(tag[i]>mt[i])remake(i);
        }
        for(int i=lft(blk(p));i<=p;i++)
            a[i][0]+=a[i][1];
        remake(blk(p));
    }
} ds;

vector<pi2> rg;
vector<pi5> edges;
int ids[N];
vector<int> vs;
ll dis[N];
int pre[N];
ll  solve(int N, int M, int W, veci T, veci X, veci Y,veci A, veci B, veci C, veci L,veci R){
    for(int i=0;i<M;i++)vs.push_back(A[i]),vs.push_back(B[i]);
    vs.push_back(1e9+1);
    vs.push_back(0);
    sort(vs.begin(),vs.end()),vs.erase(unique(vs.begin(),vs.end()),vs.end());

    for(int i=0;i<M;i++){
        int na=lower_bound(vs.begin(),vs.end(),A[i])-vs.begin(),
            nb=lower_bound(vs.begin(),vs.end(),B[i])-vs.begin();
        edges.push_back(pi5{X[i],Y[i],na,nb,C[i]});
    }
    edges.push_back(pi5{0,0,0,0,0}),edges.push_back(pi5{N-1,N-1,int(vs.size()-1),int(vs.size()-1),0});
    for(int i=0;i<edges.size();i++)ids[i]=i;
    for(int i=0;i<W;i++)rg.push_back({L[i],R[i]});
    sort(edges.begin(),edges.end(),[](const pi5& a,const pi5& b){return a[3]<b[3];});
    sort(ids,ids+edges.size(),[](int a,int b){return edges[a][2]<edges[b][2];});
    sort(rg.begin(),rg.end(),[](pi2 a,pi2 b){return a[1]<b[1];});
    for(int i=0;i<edges.size();i++)ds.col[i+1]=edges[i][1],ds.a[i+1][1]=T[ds.col[i+1]],ds.a[i+1][0]=inf;
    ds.n=edges.size();
    ds.init();

    int p=0;
    set<pi2> toinsert;
    toinsert.insert({0,0});
    ll ans=-1;
    for(int _=0;_<edges.size();_++){
        int i=ids[_];
        while(toinsert.size()&&toinsert.begin()->at(0)<=edges[i][2]){
            ds.pset(1+toinsert.begin()->at(1),dis[toinsert.begin()->at(1)]),toinsert.erase(toinsert.begin());
        }
        while(p<rg.size()&&rg[p][1]<vs[edges[i][2]]){
            int t=lower_bound(vs.begin(),vs.end(),rg[p][0])-vs.begin()-1;
            int pos=upper_bound(edges.begin(),edges.end(),pi5{0,0,0,t,0},[](const pi5&a ,const pi5& b){return a[3]<b[3];})-edges.begin()-1;
            ds.range_add(pos+1);
            p++;
        }
        dis[i]=ds.query(edges[i][0])+edges[i][4];
        if(dis[i]<inf&&edges[i]==pi5{N-1,N-1,int(vs.size()-1),int(vs.size()-1),0})
            ans=dis[i];
        toinsert.insert({edges[i][3],i});
    }
    return ans;
}
```
