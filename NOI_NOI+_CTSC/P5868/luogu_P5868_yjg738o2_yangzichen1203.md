简单构造题。

有解当且仅当 $B$ 的颜色段序列为 $A$ 的子序列。

必要性：$A$ 任意操作后得到的颜色段序列都是 $A$ 的子序列。

充分性：给出构造方案，需要做若干个 $a_p\to a_{[l,r]}$ 类型的操作，考虑先做 $a_p\to a_l$，再做 $a_l\to a_{[l,r]}$。

每次查询区间最小值和区间最大值，最多使用 $2$ 次操作就可以完成 $a_l\to a_{[l,r]}$ 或 $a_r\to a_{[l,r]}$。

第一步需要考虑操作顺序，对于 $p>l$，从左到右做；对于 $p<l$，从右到左做。

两步最多需要 $n+n=2n$ 次操作，符合题目要求。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 100005
#define INF (1<<30)
int n,a[MAXN],b[MAXN];
struct Range{
    int c,l,r,p;
};
struct Event{
    char op;
    int l,r;
};
namespace SGT{
    struct Node{
        int min,max,cov;
    }tr[MAXN*4];
    void cover(int c,int k){
        tr[c].min=tr[c].max=tr[c].cov=k;
    }
    void down(int c){
        if(tr[c].cov==-1) return ;
        cover(c*2,tr[c].cov);
        cover(c*2+1,tr[c].cov);
        tr[c].cov=-1;
    }
    void update(int c){
        tr[c].min=min(tr[c*2].min,tr[c*2+1].min);
        tr[c].max=max(tr[c*2].max,tr[c*2+1].max);
    }
    void build(int c,int L,int R){
        tr[c].cov=-1;
        if(L==R){
            tr[c].min=tr[c].max=a[L];
            return;
        }
        int mid=(L+R)>>1;
        build(c*2,L,mid);
        build(c*2+1,mid+1,R);
        update(c);
    }
    void assign(int c,int L,int R,int l,int r,int x){
        if(l<=L&&R<=r){
            cover(c,x);
            return ;
        }
        down(c);
        int mid=(L+R)>>1;
        if(l<=mid) assign(c*2,L,mid,l,r,x);
        if(r>mid) assign(c*2+1,mid+1,R,l,r,x);
        update(c);
    }
    inline pair<int,int> merge(pair<int,int> x,pair<int,int> y){
        return {min(x.first,y.first),max(x.second,y.second)};
    }
    pair<int,int> query(int c,int L,int R,int l,int r){
        if(l<=L&&r>=R){
            return {tr[c].min,tr[c].max};
        }
        down(c);
        int mid=(L+R)>>1;
        pair<int,int> ans={INF,-INF};
        if(l<=mid) ans=merge(ans,query(c*2,L,mid,l,r));
        if(r>mid) ans=merge(ans,query(c*2+1,mid+1,R,l,r));
        return ans;
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n;
    For(i,1,n){
        cin>>a[i];
    }
    For(i,1,n){
        cin>>b[i];
    }
    vector<Range> v;
    int l=1;
    For(i,2,n+1){
        if(b[i]!=b[i-1]){
            v.push_back({b[i-1],l,i-1,-1});
            l=i;
        }
    }
    int now=0;
    For(i,1,n){
        if(now==v.size()){
            break;
        }
        if(a[i]==v[now].c){
            v[now].p=i;
            now++;
        }
    }
    if(now!=v.size()){
        cout<<-1<<'\n';
        return 0;
    }
    SGT::build(1,1,n);
    vector<Event> ans;
    auto paint=[&](int L,int R,int c,bool op){
        if(L==R){
            return ;
        }
        int ql=L+(op?1:0);
        int qr=R-(op?0:1);
        auto [min,max]=SGT::query(1,1,n,ql,qr);
        if(max<=c){
            ans.push_back({'M',L,R});
        }else if(min>=c){
            ans.push_back({'m',L,R});
        }else{
            ans.push_back({'M',ql,qr});
            ans.push_back({'m',L,R});
        }
        SGT::assign(1,1,n,L,R,c);
    };
    for(auto [c,l,r,p]:v){
        if(p>l){
            paint(l,p,c,0);
        }
    }
    dFor(i,v.size()-1,0){
        auto [c,l,r,p]=v[i];
        if(p<l){
            paint(p,l,c,1);
        }
    }
    for(auto [c,l,r,p]:v){
        paint(l,r,c,1);
    }
    cout<<ans.size()<<'\n';
    for(auto [op,l,r]:ans){
        cout<<op<<' '<<l<<' '<<r<<'\n';
    }
    return 0;
}
```

:::
