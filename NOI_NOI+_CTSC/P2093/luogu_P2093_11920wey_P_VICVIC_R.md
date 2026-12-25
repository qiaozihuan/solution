~~再不写题解又要橙回去了~~

----

### 前置知识：

[KD-Tree](https://oi-wiki.org/ds/kdt/)：一种可以**高效处理  $k$ 维空间信息**的数据结构。

### 题意：

求平面内距离给定点**第 $k$ 远**的点。

### 思路：

邻域查询的板板，类似于求最近的点，可以先找出离他最远的 $k$ 个点，然后搞个优先队列（小根堆）输出堆顶就行。

### code:

```c++
#include <bits/stdc++.h>
#define int long long 
using namespace std;
static const int N=1000000;
static const int INF=LONG_LONG_MAX;
int n,m;
int idx,Root;
struct Point{
    int cr[2];
    int id;
    inline int& operator[](int k){
        return cr[k];
    }
}P[N];
struct Node{
    int Ls,Rs;
    int Hg[2];
    int Lw[2];
    Point cr;
}T[N];

struct ans{
    int id,val;
    ans(int a=0,int b=0):id(a),val(b){}
    inline bool operator<(const ans& orh)const {
        return (val==orh.val?id<orh.id:val>orh.val);
    }
    inline bool operator>(const ans& orh)const {
        return (val==orh.val?id<orh.id:val>orh.val);
    }
};
priority_queue<ans> AnsSet;

inline void PushUp(int rt){
    for(auto i:{0,1}){
        T[rt].Hg[i]=T[rt].Lw[i]=T[rt].cr[i];
        if(T[rt].Ls){
            T[rt].Hg[i]=max(T[rt].Hg[i],T[T[rt].Ls].Hg[i]);
            T[rt].Lw[i]=min(T[rt].Lw[i],T[T[rt].Ls].Lw[i]);
        }
        if(T[rt].Rs){
            T[rt].Hg[i]=max(T[rt].Hg[i],T[T[rt].Rs].Hg[i]);
            T[rt].Lw[i]=min(T[rt].Lw[i],T[T[rt].Rs].Lw[i]);
        }
    }
}
inline int SetUp(int l,int r,int k){
    if(l>r)
        return 0;
    int rt=++idx;
    int mid=(l+r)>>1;
    auto judge=[k](Point a,Point b)->bool{return a[k]<b[k];};
    nth_element(P+l,P+mid,P+r,judge);
    T[rt].cr=P[mid];
    T[rt].Ls=SetUp(l,mid-1,k^1);
    T[rt].Rs=SetUp(mid+1,r,k^1);
    PushUp(rt);
    return rt;
}
inline int Dis(Point a,Point b){
    return 1ll*(a[0]-b[0])*(a[0]-b[0])+1ll*(a[1]-b[1])*(a[1]-b[1]);
}
inline int measure (Node T,Point Pl){
    int res=0;
    for(int i:{0,1})
		res+=(max(abs(Pl[i]-T.Hg[i]),abs(Pl[i]-T.Lw[i])))*(max(abs(Pl[i]-T.Hg[i]),abs(Pl[i]-T.Lw[i])));
    return res;
}
inline void Query(int rt,Point P){
    if(!rt)
        return ;
    ans p(T[rt].cr.id,Dis(P,T[rt].cr));
    if(p>AnsSet.top())
        AnsSet.pop(),
        AnsSet.push(p);

    int Lv=-LONG_LONG_MAX;
    int Rv=-LONG_LONG_MAX;                                
    if(T[rt].Ls)
        Lv=measure(T[T[rt].Ls],P);
    if(T[rt].Rs)
        Rv=measure(T[T[rt].Rs],P);
    if(Lv<Rv){
        if(Rv>=AnsSet.top().val)
            Query(T[rt].Rs,P);
        if(Lv>=AnsSet.top().val)
            Query(T[rt].Ls,P);
    }
    else{
        if(Lv>=AnsSet.top().val)
            Query(T[rt].Ls,P);
        if(Rv>=AnsSet.top().val)
            Query(T[rt].Rs,P);
    }
}

signed main(){
    std::cin.tie(nullptr)->sync_with_stdio(false);
    std::cout.tie(nullptr)->sync_with_stdio(false);
    int n;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>P[i][0]>>P[i][1];
        P[i].id=i;
    }
    Root=SetUp(1,n,0);
    cin>>m;
    while(m--){
        int k;
        Point lp;
        cin>>lp[0]>>lp[1]>>k;
        while(!AnsSet.empty())
            AnsSet.pop();
        while(k--)
            AnsSet.push(ans(0,-1));
        Query(Root,lp);
        cout<<AnsSet.top().id<<'\n';
    }
    return 0;
}
```
