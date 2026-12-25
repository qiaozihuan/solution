# 题意
给出一个序列，每一次两种操作。
- 1.进行一轮冒泡排序
- 2.求区间 $[l,r]$ 的和
# 做法
首先这是一个很板子的题目，可能想很久都想不出来。

首先考虑一次冒泡排序会怎么样，手玩发现相当于把所有前缀最大值拉到了下一个前缀最大值的位置。

然后考虑区间 $[1,x]$ 的组成部分，发现如果进行了 $c$ 轮，那么组成部分就是 $[1,l+c]$ 前 $l$ 小。

原因是因为每一次都会把前缀最大值往后拉，小的数字往前放，小的数字一次最多往前 $1$ 次，并且小的数字被拉到后面去了也不会超过 $l$，所以 $[1,l]$ 的组成一定是 $[1,l+c]$ 的前 $l$ 小。

考虑怎么做这个题目，直接用主席树维护，求 $[l,r]$ 的和就相当于 $[1,r+c]$ 的前 $r$ 小减去 $[1,l+c-1]$ 的前 $l-1$ 小，主席树板子。
# 代码
```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<climits>
#include<cmath>
#define ll long long

using namespace std;
const int N=5e5+9;
ll lsh[N],cnt;
ll n,q,opt,l,r,a[N],c;

struct node{
    int lson,rson;
    int lt,rt;
    ll sum,siz;
};
int root[N];
struct SGT{
    int index;
    node tr[N<<5];

    inline void build(int id,int l,int r){
        tr[id].lt=l;tr[id].rt=r;
        if(l==r) return void();
        int mid=l+r>>1;
        ++index;tr[id].lson=index;
        build(tr[id].lson,l,mid);
        ++index;tr[id].rson=index;
        build(tr[id].rson,mid+1,r);
    }
    inline void change(int old,int id,ll x,ll y){
        tr[id]=tr[old];
        if(tr[id].lt==tr[id].rt){
            tr[id].siz++;
            tr[id].sum+=y;
            return void();
        }
        int mid=tr[id].lt+tr[id].rt>>1;
        if(x<=mid){
            tr[id].lson=++index;
            change(tr[old].lson,index,x,y);
        }else{
            tr[id].rson=++index;
            change(tr[old].rson,index,x,y);
        }
        tr[id].siz=tr[tr[id].lson].siz+tr[tr[id].rson].siz;
        tr[id].sum=tr[tr[id].lson].sum+tr[tr[id].rson].sum;
    }

    inline ll query(int id,int x){
        if(tr[id].lt==tr[id].rt)
            return x*lsh[tr[id].lt];
        if(tr[tr[id].lson].siz>=x)
            return query(tr[id].lson,x);
        else return tr[tr[id].lson].sum+query(tr[id].rson,x-tr[tr[id].lson].siz);
    }
}seg;

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin>>n;
    for(int i=1;i<=n;i++)
        cin>>a[i],lsh[i]=a[i];
    sort(lsh+1,lsh+n+1);
    cnt=unique(lsh+1,lsh+n+1)-lsh-1;
    root[0]=++seg.index;
    seg.build(1,1,cnt);
    for(int i=1;i<=n;i++){
        a[i]=lower_bound(lsh+1,lsh+cnt+1,a[i])-lsh;
        root[i]=++seg.index;
        seg.change(root[i-1],root[i],a[i],lsh[a[i]]);
    }
    cin>>q;
    while(q--){
        cin>>opt;
        if(opt==1){
            c++;
        }else{
            cin>>l>>r;
            ll ans=seg.query(root[min(r+c,n)],r);
            ans-=seg.query(root[min(l+c-1,n)],l-1);
            cout<<ans<<'\n';
        }
    }
    return 0;
}
```
