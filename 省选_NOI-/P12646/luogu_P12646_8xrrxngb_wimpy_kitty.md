# 题意
记 $f(a)$ 为序列 $a$ 通过若干次单点 $\times 2$ 变为上升序列的最少操作次数，给定序列和多次询问，求 $f(S_{l,r})$。  
$n\le 2.5\times 10^5$。
# 做法
很好的题目，比较有用的 trick。  
首先考虑如果存在一个 $a_i\le a_{i+1}$ 并且 $a_i\times 2 >a_{i+1}$，那么就说明这个位置如果乘二了，那么后面的 $i+1$ 也要乘二。接着发现如果一个位置乘二了，那么他会带动后面非常非常多的点一起乘二，并且都乘二的部分是一个块，那么我们可以维护一个链表，每一次合并两个代表在这个块内的一个点 $\times 2$ 之后，他后面一直到块末都会 $\times 2$，同时因为块末乘二了，所以他又有可能和后面的数合并，所以可以使用链表维护。  
接着考虑怎么统计答案，如果从左到右扫描线会造成后效性，那么这个时候就可以考虑倒序枚举干掉后效性，即挂在左端点，然后从右往左，如果这个数字已经比后面的小了就考虑合并块，否则就用线段树维护一下每一个位置会被乘几次，暴力将后面的数字乘到比他大即可，具体每一个位置是否被乘二可以使用链表维护开头结尾。  
没有什么细节，主要是倒序枚举干掉后效性的 trick。
# 代码
```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<climits>
#include<vector>
#include<cmath>
#define ll long long
#define P pair<int,int>
#define fi first
#define se second

using namespace std;
const int N=3e5+9;
ll n,q,a[N],pre[N],suf[N],ans[N];
vector<P>vec[N];

struct List{
    int nxt,lst;
    ll lt,rt;
    ll tl;
}list[N];

struct Node{
    int lt,rt;
    ll sum,tag;
};
struct SGT{
    #define lson(x) x<<1
    #define rson(x) x<<1|1
    
    Node tr[N<<2];
    inline Node merge(Node x,Node y){
        return {x.lt,y.rt,x.sum+y.sum,0};
    }
    inline void build(int id,int l,int r){
        tr[id].lt=l;tr[id].rt=r;
        if(l==r) return void();
        int mid=l+r>>1;
        build(lson(id),l,mid);
        build(rson(id),mid+1,r);
        tr[id]=merge(tr[lson(id)],tr[rson(id)]);
    }

    inline void pushdown(int id){
        if(tr[id].tag){
            tr[lson(id)].tag+=tr[id].tag;
            tr[rson(id)].tag+=tr[id].tag;
            tr[lson(id)].sum+=(tr[lson(id)].rt-tr[lson(id)].lt+1)*tr[id].tag;
            tr[rson(id)].sum+=(tr[rson(id)].rt-tr[rson(id)].lt+1)*tr[id].tag;
            tr[id].tag=0;
        }
    }

    inline void change(int id,int l,int r,int x){
        if(tr[id].lt>=l && tr[id].rt<=r){
            tr[id].sum+=(tr[id].rt-tr[id].lt+1)*x;
            tr[id].tag+=x;
            return void();
        }
        pushdown(id);
        int mid=tr[id].lt+tr[id].rt>>1;
        if(l<=mid) change(lson(id),l,r,x);
        if(r>mid) change(rson(id),l,r,x);
        tr[id]=merge(tr[lson(id)],tr[rson(id)]);
    }

    inline Node query(int id,int l,int r){
        if(tr[id].lt>=l && tr[id].rt<=r) return tr[id];
        pushdown(id);int mid=tr[id].lt+tr[id].rt>>1;
        if(r<=mid) return query(lson(id),l,r);
        else if(l>mid) return query(rson(id),l,r);
        else return merge(query(lson(id),l,r),query(rson(id),l,r));
    }

    #undef lson
    #undef rson
}seg;

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);

    cin>>n>>q;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1;i<=n;i++){
        if(i!=1){
            ll tmp=a[i];
            while(tmp<a[i-1])
                tmp=tmp*2,pre[i]++;
        }
        if(i!=n){
            ll tmp=a[i];
            while(tmp<=a[i+1])
                tmp=tmp*2,suf[i]++;
        }
    }
    // for(int i=1;i<=n;i++)
    //     cout<<suf[i]<<' ';
    // cout<<endl;
    for(int i=1;i<=n;i++){
        list[i].lt=list[i].rt=i;
        list[i].nxt=i+1;
        list[i].lst=i-1;
        list[i].tl=suf[i]-1;
    }
    for(int i=1;i<=q;i++){
        int l,r;
        cin>>l>>r;
        if(l==r){
            ans[i]=0;
            continue;
        }
        vec[l].push_back({r,i});
    }

    seg.build(1,1,n);
    for(int i=n-1;i>=1;i--){
        if(a[i]<=a[i+1]){
            if(a[i]*2>a[i+1]){
                list[i].lt=i;
                list[i].rt=list[list[i].nxt].rt;
                list[i].tl=list[list[i].nxt].tl;
                list[i].nxt=list[list[i].nxt].nxt;
            }
        }else{
            while(pre[i+1]){
                pre[i+1]--;
                list[list[i].nxt].tl--;
                seg.change(1,i+1,list[list[i].nxt].rt,1);
                if(list[list[i].nxt].tl==0 && list[list[i].nxt].nxt!=0){
                    int nxt=list[i].nxt;
                    list[nxt].rt=list[list[nxt].nxt].rt;
                    list[nxt].tl=list[list[nxt].nxt].tl;
                    list[nxt].nxt=list[list[nxt].nxt].nxt;
                }
            }
            list[i].lt=i;
            list[i].rt=list[list[i].nxt].rt;
            list[i].tl=list[list[i].nxt].tl;
            list[i].nxt=list[list[i].nxt].nxt;
        }
        // cout<<i<<endl;
        // for(int j=i;j!=n+1;j=list[j].nxt){
        //     cout<<"block : "<<list[j].lt<<' '<<list[j].rt<<' '<<list[j].lst<<' '<<list[j].nxt<<' '<<list[j].tl<<endl;
        // }
        for(auto j:vec[i]){
            ans[j.se]=seg.query(1,i,j.fi).sum;
        }
    }

    for(int i=1;i<=q;i++)
        cout<<ans[i]<<'\n';
    
    return 0;
}
/*
5 2 7 12 16  18 24 24 24 40
*/
```
