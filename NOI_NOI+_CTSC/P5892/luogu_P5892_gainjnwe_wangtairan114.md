[题目传送门](https://www.luogu.com.cn/problem/P5892)
## 题意
给定长度为 $n$ 的序列 $a_i$，起点 $start$ 和总时间 $d$。每天可以从当前点向左或向右走一步，或者不走，增加 $a_i$ 的权值。每个点的权值只能取一次。求最大化权值和。
## 思路

注意到有四种行走方式：

1. 一直向左
2. 一直向右
3. 先向左走，再向右走
4. 先向右走，再向左走

可以证明，除了这四种行走方式，其它方式都是不优的。

同时，如果移动了 $k$ 步，我们一定取移动范围内权值最大的前 $(d-k)$ 个点权。

前两种走法很好处理，用优先队列维护一下即可。
```
    ll sum=0;
    priority_queue<ll,vector<ll>,greater<ll>> q;
    for (int i=st; i >= 1; i--) {
        q.push(a[i]);
        sum+=a[i];
        int len=abs(i-st);
        while (q.size()&&q.size()+len>d) {
            sum-=q.top();
            q.pop();
        }
        ans=max(ans,sum);
    }
    while (q.size())q.pop();
    sum=0;
    for (int i=st; i <= n; i++) {
        q.push(a[i]);
        sum+=a[i];
        int len=abs(i-st);
        while (q.size()&&q.size()+len>d) {
            sum-=q.top();
            q.pop();
        }
        ans=max(ans,sum);
    }
```
对于后两种走法，显然有决策单调性。记行走区间最左的点为左端点，最右的点为右端点。当左端点向右移动时，右端向左移动显然不优。

我们对值域维护一棵可持久化线段树，支持查询区间前 $k$ 大之和。将两种走法分别进行分治，统计最大值即可。

## 代码
```
#include <bits/stdc++.h>
using namespace std;
#define INF 0x3f3f3f3f3f3f3f3fll
#define IINF 0x3f3f3f3f
#define DINF 10000000
#define ll long long
#define sc scanf
#define pr printf
#define v1 first
#define v2 second
#define lowbit(x) ((x)&(-x))
const int N=1e5+5;
ll a[N];
int son[N<<5][2];
int sz[N<<5];
ll val[N<<5];
#define lson son[k][0],l,mid
#define rson son[k][1],mid+1,r
#define mid ((l+r)>>1)
#define lson2 son[k1][0],son[k2][0],l,mid
#define rson2 son[k1][1],son[k2][1],mid+1,r
int tot=0;
void push_up(int k) {
    sz[k]=sz[son[k][0]]+sz[son[k][1]];
    val[k]=val[son[k][0]]+val[son[k][1]];
}
void modify(int lst,int &k,int l,int r,int lbor,ll va) {
    if (!k)
        k=++tot;
    if (l==r) {val[k]=va;sz[k]=1;return;}
    if (mid>=lbor) {son[k][1]=son[lst][1];modify(son[lst][0],lson,lbor,va);}
    else {son[k][0]=son[lst][0];modify(son[lst][1],rson,lbor,va);}
    push_up(k);
}
ll query(int k1,int k2,int l,int r,int k) {
    if (k<=0)return 0;
    if (l==r)return val[k2]-val[k1];
    if (sz[son[k2][1]]-sz[son[k1][1]]>k)return query(rson2,k);
    return val[son[k2][1]]-val[son[k1][1]]+query(lson2,k-sz[son[k2][1]]+sz[son[k1][1]]);
}
#undef mid
int rt[N];
int loc[N];
int d,st,n;
ll get_val(int lb,int rb,int tp) {
    int ldis=abs(st-lb),rdis=abs(st-rb);
    if(tp)return query(rt[lb-1],rt[rb],1,n,d-ldis*2-rdis);//记录折叠的情况
    return query(rt[lb-1],rt[rb],1,n,d-ldis-rdis*2);
}
ll ans;
void solve(int x,int y,int l,int r,int tp){
    if (l>r||x>y)
        return;
    int mid=(l+r)>>1;
    ll maxn=0;
    int maxpos=0;
    for (int i=x; i <= y; i++) {
        ll res=get_val(i,mid,tp);
        if (res>=maxn) {
            maxn=res;
            maxpos=i;
        }
    }
    ans=max(ans,maxn);
    solve(x,maxpos,l,mid-1,tp);
    solve(maxpos,y,mid+1,r,tp);
}
vector<pair<ll,int>> v;
int main() {
    sc("%d%d%d",&n,&st,&d);
    st++;
    for (int i=1; i <= n; i++) {
        sc("%lld",&a[i]);
        v.push_back({a[i],i});
    }
    sort(v.begin(),v.end());
    for (int i=0; i < v.size(); i++)
        loc[v[i].v2]=i+1;
    for (int i=1; i <= n; i++)
        modify(rt[i-1],rt[i],1,n,loc[i],a[i]);
    ll sum=0;
    priority_queue<ll,vector<ll>,greater<ll>> q;
    for (int i=st; i >= 1; i--) {//走法1，2
        q.push(a[i]);
        sum+=a[i];
        int len=abs(i-st);
        while (q.size()&&q.size()+len>d) {
            sum-=q.top();
            q.pop();
        }
        ans=max(ans,sum);
    }
    while (q.size())q.pop();
    sum=0;
    for (int i=st; i <= n; i++) {
        q.push(a[i]);
        sum+=a[i];
        int len=abs(i-st);
        while (q.size()&&q.size()+len>d) {
            sum-=q.top();
            q.pop();
        }
        ans=max(ans,sum);
    }
    solve(1,st-1,st+1,n,1);//走法3
    solve(1,st-1,st+1,n,0);//走法4
    cout << ans;
    return 0;
}
```
