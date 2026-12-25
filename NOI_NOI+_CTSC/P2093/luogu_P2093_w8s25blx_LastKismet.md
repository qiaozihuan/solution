## 题意
题面很简洁，不作复述。

## 思路
考虑 `2DTree`，对于每个所求点，想办法找出其前 $k$ 大的距离——可以使用小根堆维护。注意题目中的特殊要求，编号小的视作距离更大，所以建议手写 `cmp` 或 `operator`。

我们考虑两种情况：
* 堆中元素不足 $k$ 个，能加就加。
* 堆中元素已有 $k$ 个，那么减枝：
     * 如果当前区间到查询元素的**理想最大距离**小与当前堆顶，直接返回。
     * 否则，尝试用当前节点更新，递归判断子区间。

递归返回之前维护堆大小，那么答案就是堆顶元素。

## 优化
不难发现直接这么写会 $\rm T$，我们每次都先递归**理想最大距离更大**的子区间，就能过了。

## 细节
在建树之后，节点编号与原编号是**不同**的，注意储存原编号。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef unsigned long long ull;
typedef __int128 i128;
typedef double db;
typedef long double ld;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
typedef pair<int,ll> pil;
typedef pair<ll,int> pli;
template <typename Type>
using vec=vector<Type>;
template <typename Type>
using grheap=priority_queue<Type>;
template <typename Type>
using lrheap=priority_queue<Type,vector<Type>,greater<Type> >;
#define fir first
#define sec second
#define pub push_back
#define pob pop_back
#define puf push_front
#define pof pop_front
#define chmax(a,b) a=max(a,b)
#define chmin(a,b) a=min(a,b)
#define dprint(x) cout<<#x<<"="<<x<<"\n"

const int inf=0x3f3f3f3f;
const ll INF=4e18;
const int mod=1e9+7/*998244353*/;

const int N=1e5+5,K=2;

struct node{
    int id;
    ll v[K];
    ll mx[K],mn[K];
    int lson,rson;
}ns[N];
int n,m;

int ak;
inline bool cmp(node a,node b){return a.v[ak]<b.v[ak];}

inline ll dis(ll a,ll b,ll c,ll d){
    return (a-c)*(a-c)+(b-d)*(b-d);
}

struct mpli{
    ll first;
    int second;
};
inline bool operator>(const mpli a,const mpli b){
    if(a.fir!=b.fir)return a.fir>b.fir;
    else return a.sec<b.sec;
}

lrheap<mpli> ans;

struct kdtree{
    inline void update(int x){
        for(int k=0;k<K;k++){
            ns[x].mx[k]=ns[x].mn[k]=ns[x].v[k];
            if(ns[x].lson)chmax(ns[x].mx[k],ns[ns[x].lson].mx[k]),chmin(ns[x].mn[k],ns[ns[x].lson].mn[k]);
            if(ns[x].rson)chmax(ns[x].mx[k],ns[ns[x].rson].mx[k]),chmin(ns[x].mn[k],ns[ns[x].rson].mn[k]);
        }
    }
    inline int build(int l,int r,int k=0){
        int m=l+r>>1;
        ak=k;nth_element(ns+l,ns+m,ns+r+1,cmp);
        if(l<m)ns[m].lson=build(l,m-1,(k+1)%K);
        if(m<r)ns[m].rson=build(m+1,r,(k+1)%K);
        update(m);
        return m;
    }
    inline ll mxdis(pii q,int x){
        return max({
            dis(q.fir,q.sec,ns[x].mx[0],ns[x].mx[1]),
            dis(q.fir,q.sec,ns[x].mx[0],ns[x].mn[1]),
            dis(q.fir,q.sec,ns[x].mn[0],ns[x].mx[1]),
            dis(q.fir,q.sec,ns[x].mn[0],ns[x].mn[1])
        });
    }
    inline void query(pii q,int x,int kk){
        if(ans.size()>=kk&&mxdis(q,x)<ans.top().fir)return;
        if(ans.size()<kk||dis(q.fir,q.sec,ns[x].v[0],ns[x].v[1])>=ans.top().fir)ans.push({dis(q.fir,q.sec,ns[x].v[0],ns[x].v[1]),ns[x].id});
        if(ns[x].lson&&ns[x].rson){
            if(mxdis(q,ns[x].lson)>mxdis(q,ns[x].rson)){
                query(q,ns[x].lson,kk);
                query(q,ns[x].rson,kk);
            }else{
                query(q,ns[x].rson,kk);
                query(q,ns[x].lson,kk);
            }
        }else if(ns[x].lson)query(q,ns[x].lson,kk);
        else if(ns[x].rson)query(q,ns[x].rson,kk);
        while(ans.size()>kk)ans.pop();
        return;
    }
}kdt;

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        ns[i].id=i;
        cin>>ns[i].v[0]>>ns[i].v[1];
        ns[i].lson=ns[i].rson=0;
    }
    int rt=kdt.build(1,n);
    cin>>m;
    int a,b,c;
    while(m--){
        cin>>a>>b>>c;
        while(!ans.empty())ans.pop();
        kdt.query({a,b},rt,c);
        cout<<ans.top().sec<<"\n";
    }
    return 0;
}
```
