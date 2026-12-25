~~大量 STL 警告~~

## 题意

有 $n$ 个生物，每个生物有自己的攻击力与防御力 $a_i,b_i$ 定义一场战斗为：选定两个不同的生物，让一个生物攻击另一个生物，若攻击方攻击力大于防守方防御力 $a_i \ge b_j$，则防守方死亡，**没有反击伤害**。

你可以进行无数次战斗以最小化最后存活的生物数量。

额外的，给出若干次修改，每次修改给出 $v_i,x_i,y_i$，代表把 $v_i$ 的攻击与防御修改为 $x_i,y_i$，你需要在每次修改后对于**所有生物**重新进行上述流程。

## thinking

首先考虑如果要最小化最后存活的生物数量，而且攻击方没有任何惩罚，那么我们可以直接选定攻击力最大的生物 $P$ 作为攻击方把所有能打的全打了，最后活下来的生物集合记为 $S,\forall u \in S,B_u > A_P$，既然攻击力最大的生物都无法击杀 $S$ 里的任何生物，那么 $S$ 里的生物一定是**不死的**，最终答案下界为 $|S|$，上界为 $|S|+1$（若 $P$ 存活），接下来我们需要考虑的是能否在 $P$ 死亡的情况下击杀所有除了 $S$ 以外的生物。

最简单的想法是从 $S$ 集合里挑选一个生物把 $P$ 击杀，此时成立的条件为 $\exists u \in S,A_u \ge B_P$，我们从 $S$ 里挑选出来攻击力最大的生物即可。

其实还有另外一种情况，如果 $S$ 内部攻击力最大的生物 $u$ 无法击杀 $P$，但是存在一个生物会被 $u$ 击杀，且这个生物可以击杀 $P$，那么先让 $P$ 把所有其他生物击杀完以后再让这个生物把 $P$ 击杀，再让 $u$ 击杀这个生物，我们可以发现此时比直接让 $P$ 把所有生物击杀更优。

上述形式可以表示为一个三元链 $k_1,k_2,k_3$，链的起点 $k_1 \in S$，链的终点 $k_3 = P$。

根据上述描述可以把三元链推广到更长，且可以得出这个链满足的基本条件为 $\forall i \in [1,m) , A_i \ge B_{i+1}$ 然后你会发现这个东西是不好求的，考虑化简这个链：发现对于 $A_i \le B_i$，$A_{i-1} \ge B_i \ge A_i \ge B_{i+1}$ 完全可以直接舍去 $i$，让 $i-1$ 击杀 $i+1$，这对于答案的贡献是不变的，但是对于我们找链会简单很多。

此时我们发现我们只是随便找了一个攻击力最高的作为 $P$，但是根据上述描述我们选择攻击力最高的里防御力最小的是更优的~~人称玻璃大炮~~。

此时我们需要求的就是对于所有 $A_i > B_i$ 抽象成一个线段 $[B_i,A_i-1]$，对于 $(A_u,B_P]$，是否存在若干线段的并集完全覆盖这一条线段。

## solution

我们现在要求的东西有：

- 集合 $S$。
- 玻璃大炮 $P$。
- 链 $k_1 \sim k_m$。

对于集合 $S$ 我们需要的只有 $|S|$ 以及 $\max_{u \in S}A_i$，我们可以以 $B_i$ 为下标建立线段树，叶子节点维护一个 multiset 来存同防御力下 $A_i$ 的最大值，顺手在线段树上维护区间内生物个数。

对于玻璃大炮 $P$，可以维护一个 map。\
第一维是 $A_i$, 第二维是一个 multiset 存不同的 $B_i$，直接查询 `{map.rbegin()->first,*map.rbegin()->second.begin()}` 就能找到 $P$。

对于链 $k_1 \sim k_m$，维护一个线段树支持区间加区间查询最小值，每次区间加将符合条件的生物的 $[B_i,A_i-1]$ 区间加 1，每次查询查询 $(A_u,B_P]$ 的区间最小值，如果区间最小值不为 0 则认为存在链。

坐标需要离散化，每次修改操作复杂度为 $O(\log n)$，代码整体复杂度在 $n,q$ 同阶下认为是 $O(n\log n)$。

:::success[丑陋的代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 1600010
#define il inline
using namespace std;
il int read(){
    int x=0,f=0;
    char c=getchar();
    while(!isdigit(c)){ f|=c=='-'; c=getchar(); }
    while(isdigit(c)){ x=x*10+c-48; c=getchar(); }
    return f?-x:x;
}
int n,q;
int A[N],B[N];
struct Op{int v,x,y;}op[N];
vector<int> coords, bvals;
struct SEG{
    struct node{ int cnt, mx; } w[N<<2];
    multiset<int> st[N];      
    void change(int u,int l,int r,int pos,int v,int atk){
        w[u].cnt += v;
        if(l==r){
            if(v == -1) st[l].erase(st[l].find(atk));
            else        st[l].insert(atk);
            w[u].mx = st[l].empty() ? -1 : *st[l].rbegin();
            return;
        }
        int mid=l+r>>1;
        if(pos<=mid) change(u<<1,l,mid,pos,v,atk);
        else         change(u<<1|1,mid+1,r,pos,v,atk);
        w[u].cnt = w[u<<1].cnt + w[u<<1|1].cnt;
        w[u].mx  = max(w[u<<1].mx, w[u<<1|1].mx);
    }
    int query_c(int u,int l,int r,int L,int R){
        if(L>r||R<l) return 0;
        if(L<=l&&r<=R) return w[u].cnt;
        int mid=l+r>>1;
        return query_c(u<<1,l,mid,L,R) + query_c(u<<1|1,mid+1,r,L,R);
    }
    int query_mx(int u,int l,int r,int L,int R){
        if(L>r||R<l) return -1;
        if(L<=l&&r<=R) return w[u].mx;
        int mid=l+r>>1;
        return max(query_mx(u<<1,l,mid,L,R), query_mx(u<<1|1,mid+1,r,L,R));
    }
}SB;
map<int,multiset<int>> bgA_smB;
struct COV{
    int mn[N<<2], lazy[N<<2];
    void build(int u,int l,int r){
        mn[u]=lazy[u]=0;
        if(l==r) return;
        int mid=l+r>>1;
        build(u<<1,l,mid);
        build(u<<1|1,mid+1,r);
    }
    void add(int u,int l,int r,int L,int R,int v){
        if(L<=l&&r<=R){ mn[u]+=v; lazy[u]+=v; return; }
        int mid=l+r>>1;
        if(L<=mid) add(u<<1,l,mid,L,R,v);
        if(mid<R)  add(u<<1|1,mid+1,r,L,R,v);
        mn[u]=min(mn[u<<1],mn[u<<1|1])+lazy[u];
    }
    int query(int u,int l,int r,int L,int R){
        if(L<=l&&r<=R) return mn[u];
        int mid=l+r>>1,res=INT_MAX;
        if(L<=mid) res=min(res,query(u<<1,l,mid,L,R));
        if(mid<R)  res=min(res,query(u<<1|1,mid+1,r,L,R));
        return res+lazy[u];
    }
}CO;
int mc;
void cov_add(int l,int r,int v){
    if(l>=r) return;
    int L=lower_bound(coords.begin(),coords.end(),l)-coords.begin();
    int R=lower_bound(coords.begin(),coords.end(),r)-coords.begin();
    if(L<=R-1 && mc>0) CO.add(1,0,mc-1,L,R-1,v);
}
int cov_query(int l,int r){
    if(l>=r) return 1;
    int L=lower_bound(coords.begin(),coords.end(),l)-coords.begin();
    int R=lower_bound(coords.begin(),coords.end(),r)-coords.begin();
    if(L<=R-1 && mc>0) return CO.query(1,0,mc-1,L,R-1);
    return 1;
}
int solve(){
    auto it=bgA_smB.rbegin();
    int amax=it->first;
    int bmin=*it->second.begin();
    int MB=(int)bvals.size();
    int pi = upper_bound(bvals.begin(), bvals.end(), amax) - bvals.begin();
    int cnt=0, maxa=-1;
    if(pi < MB){
        cnt  = SB.query_c (1,0,MB-1,pi,MB-1);
        maxa = SB.query_mx(1,0,MB-1,pi,MB-1);
    }
    if(cnt==0)       return 1;
    if(bmin>amax)    return cnt;
    if(bmin<=maxa)   return cnt;
    int t=cov_query(maxa,amax);
    if(t>0)          return cnt;
    return cnt+1;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        cin>>A[i]>>B[i];
        coords.push_back(A[i]);
        coords.push_back(B[i]);
        bvals.push_back(B[i]);
    }
    for(int i=1;i<=q;i++){
        cin>>op[i].v>>op[i].x>>op[i].y;
        coords.push_back(op[i].x);
        coords.push_back(op[i].y);
        bvals.push_back(op[i].y);
    }
    sort(coords.begin(),coords.end());
    coords.erase(unique(coords.begin(),coords.end()),coords.end());
    sort(bvals.begin(),bvals.end());
    bvals.erase(unique(bvals.begin(),bvals.end()),bvals.end());
    mc=coords.size()-1;
    if(mc>0) CO.build(1,0,mc-1);
    int MB=(int)bvals.size();
    for(int i=1;i<=n;i++){
        int p = lower_bound(bvals.begin(), bvals.end(), B[i]) - bvals.begin();
        SB.change(1,0,MB-1,p,1,A[i]);
        bgA_smB[A[i]].insert(B[i]);
        if(B[i]<=A[i]) cov_add(B[i],A[i],1);
    }
    cout<<solve()<<'\n';
    for(int i=1;i<=q;i++){
        int v=op[i].v,x=op[i].x,y=op[i].y;
        int oa=A[v],ob=B[v];
        int p1 = lower_bound(bvals.begin(), bvals.end(), ob) - bvals.begin();
        SB.change(1,0,MB-1,p1,-1,oa);
        auto it=bgA_smB.find(oa);
        it->second.erase(it->second.find(ob));
        if(it->second.empty()) bgA_smB.erase(it);
        if(ob<=oa) cov_add(ob,oa,-1);
        A[v]=x; B[v]=y;
        int p2 = lower_bound(bvals.begin(), bvals.end(), y) - bvals.begin();
        SB.change(1,0,MB-1,p2,1,x);
        bgA_smB[x].insert(y);
        if(y<=x) cov_add(y,x,1);
        cout<<solve()<<'\n';
    }
}
```
:::
