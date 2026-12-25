这个题还是有点强的。

首先注意到贪心策略，就是从大到小，每次尽量往右边选，然后就是最优的。

本来想用这么做的，但是发现不可能每次对于每个时间都保证从大到小插入，那么肯定就是要每次判断一下。

接着思路一是每次找前面的最小的替换，但是错了。

发现这样是要反悔贪心的，去掉的点可能在其他地方还能插入。

那就只能想如何快速判断这个点能不能插入，然后快速判断替换以及删除之类的。

首先每个点都可选编号次，那么加入一个事件，直接把它到末尾都减一，判断是否大于零即可。

那么插入时，若是可以直接插，就插。不行，就找到最小的零的位置，在这之前找一个最小的，看能不能替换即可。

删除就是先判断选没选，没选很好处理，选了就判断删掉后能不能补上其他的即可。

用一棵线段树维护次数，一棵维护选了的，一棵维护没选的即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
struct Tree1{
    int tree[1200005],tree_wei[1200005],tree_wei_y[1200005],vis[1200005];
    void push_down(int id){
        if(vis[id]){
            tree[id*2]+=vis[id];
            tree[id*2+1]+=vis[id];
            vis[id*2]+=vis[id];
            vis[id*2+1]+=vis[id];
            vis[id]=0;
        }
    }
    void push_up(int id){
        if(tree[id*2]<=tree[id*2+1]){
            tree[id]=tree[id*2];
            tree_wei[id]=tree_wei[id*2];
        }else{
            tree[id]=tree[id*2+1];
            tree_wei[id]=tree_wei[id*2+1];
        }
        if(tree[id*2]<tree[id*2+1]){
            tree_wei_y[id]=tree_wei_y[id*2];
        }else{
            tree_wei_y[id]=tree_wei_y[id*2+1];
        }
    }
    void insert(int id,int l,int r,int W,int w){
        if(l==r){
            tree[id]=w;
            tree_wei_y[id]=l;
            tree_wei[id]=l;
            return;
        }
        push_down(id);
        int mid=(l+r)/2;
        if(W<=mid){
            insert(id*2,l,mid,W,w);
        }else{
            insert(id*2+1,mid+1,r,W,w);
        }
        push_up(id);
    }
    void change(int id,int l,int r,int L,int R,int w){
        if(L<=l && r<=R){
            tree[id]+=w;
            vis[id]+=w;
            return;
        }
        push_down(id);
        int mid=(l+r)/2;
        if(R<=mid){
            change(id*2,l,mid,L,R,w);
        }else if(L>mid){
            change(id*2+1,mid+1,r,L,R,w);
        }else{
            change(id*2,l,mid,L,R,w);
            change(id*2+1,mid+1,r,L,R,w);
        }
        push_up(id);
    }
    pair<int,int> query(int id,int l,int r,int L,int R){
        if(L<=l && r<=R){
            return make_pair(tree[id],tree_wei[id]);
        }
        push_down(id);
        int mid=(l+r)/2;
        if(R<=mid){
            return query(id*2,l,mid,L,R);
        }else if(L>mid){
            return query(id*2+1,mid+1,r,L,R);
        }else{
            pair<int,int> id1=query(id*2,l,mid,L,R),id2=query(id*2+1,mid+1,r,L,R);
            if(id1.first<=id2.first){
                return id1;
            }
            return id2;
        }
    }
    pair<int,int> query_y(int id,int l,int r,int L,int R){
        if(L<=l && r<=R){
            return make_pair(tree[id],tree_wei_y[id]);
        }
        push_down(id);
        int mid=(l+r)/2;
        if(R<=mid){
            return query_y(id*2,l,mid,L,R);
        }else if(L>mid){
            return query_y(id*2+1,mid+1,r,L,R);
        }else{
            pair<int,int> id1=query_y(id*2,l,mid,L,R),id2=query_y(id*2+1,mid+1,r,L,R);
            if(id1.first<id2.first){
                return id1;
            }
            return id2;
        }
    }
}T1;
struct Tree2{
    multiset<int> S[300005];
    int tree[1200005],tree_wei[1200005];
    void push_up(int id){
        if(tree[id*2]<=tree[id*2+1]){
            tree[id]=tree[id*2];
            tree_wei[id]=tree_wei[id*2];
        }else{
            tree[id]=tree[id*2+1];
            tree_wei[id]=tree_wei[id*2+1];
        }
    }
    void insert(int id,int l,int r,int W,int w,int opt){
        if(l==r){
            if(opt==-1){
                S[l].erase(S[l].lower_bound(w));
            }else{
                S[l].insert(w);
            }
            tree_wei[id]=l;
            if(S[l].size()==0)tree[id]=1e12;
            else tree[id]=(*S[l].begin());
            return;
        }
        int mid=(l+r)/2;
        if(W<=mid){
            insert(id*2,l,mid,W,w,opt);
        }else{
            insert(id*2+1,mid+1,r,W,w,opt);
        }
        push_up(id);
    }
    pair<int,int> query(int id,int l,int r,int L,int R){
        if(L<=l && r<=R){
            return make_pair(tree[id],tree_wei[id]);
        }
        int mid=(l+r)/2;
        if(R<=mid){
            return query(id*2,l,mid,L,R);
        }else if(L>mid){
            return query(id*2+1,mid+1,r,L,R);
        }else{
            pair<int,int> id1=query(id*2,l,mid,L,R),id2=query(id*2+1,mid+1,r,L,R);
            if(id1.first<=id2.first){
                return id1;
            }
            return id2;
        }
    }
    bool check(int id,int l,int r,int W,int w){
        if(l==r){
            auto id=S[l].find(w);
            if(id!=S[l].end()){
                return 1;
            }
            return 0;
        }
        int mid=(l+r)/2;
        if(W<=mid){
            return check(id*2,l,mid,W,w);
        }
        return check(id*2+1,mid+1,r,W,w);
    }
}T2;
struct Tree3{
    multiset<int> S[300005];
    int tree[1200005],tree_wei[1200005];
    void push_up(int id){
        if(tree[id*2]>=tree[id*2+1]){
            tree[id]=tree[id*2];
            tree_wei[id]=tree_wei[id*2];
        }else{
            tree[id]=tree[id*2+1];
            tree_wei[id]=tree_wei[id*2+1];
        }
    }
    void insert(int id,int l,int r,int W,int w,int opt){
        if(l==r){
            if(opt==-1){
                S[l].erase(S[l].lower_bound(w));
            }else{
                S[l].insert(w);
            }
            tree_wei[id]=l;
            if(S[l].size()==0)tree[id]=0;
            else {
                auto idt=S[l].end();
                idt--;
                tree[id]=(*idt);
            }
            return;
        }
        int mid=(l+r)/2;
        if(W<=mid){
            insert(id*2,l,mid,W,w,opt);
        }else{
            insert(id*2+1,mid+1,r,W,w,opt);
        }
        push_up(id);
    }
    pair<int,int> query(int id,int l,int r,int L,int R){
        if(L<=l && r<=R){
            return make_pair(tree[id],tree_wei[id]);
        }
        int mid=(l+r)/2;
        if(R<=mid){
            return query(id*2,l,mid,L,R);
        }else if(L>mid){
            return query(id*2+1,mid+1,r,L,R);
        }else{
            pair<int,int> id1=query(id*2,l,mid,L,R),id2=query(id*2+1,mid+1,r,L,R);
            if(id1.first>=id2.first){
                return id1;
            }
            return id2;
        }
    }
}T3;
void build(int id,int l,int r){
    if(l==r){
        T2.tree[id]=1e9;
        T2.tree_wei[id]=l;
        T3.tree_wei[id]=l;
        T3.tree[id]=0;
        return;
    }
    int mid=(l+r)/2;
    build(id*2,l,mid);
    build(id*2+1,mid+1,r);
    T2.push_up(id);
    T3.push_up(id);
}
signed main(){
    freopen("1.in","r",stdin);
    freopen("1.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int n,Q;
    cin>>n>>Q;
    build(1,1,n);
    for(int i=1;i<=n;i++){
        T1.insert(1,1,n,i,i);
    }
    int daan=0;
    for(int i=1;i<=Q;i++){
        int t,p;
        string S;
        cin>>S>>t>>p;
        t=min(t,n);
        if(S=="ADD"){
            pair<int,int> W=T1.query(1,1,n,t,n);
            if(W.first>=1){
                daan+=p;
                T2.insert(1,1,n,t,p,1);
                T1.change(1,1,n,t,n,-1);
            }else{
                pair<int,int> W2=T2.query(1,1,n,1,W.second);
                if(W2.first<p){
                    T3.insert(1,1,n,W2.second,W2.first,1);
                    T2.insert(1,1,n,W2.second,W2.first,-1);
                    T1.change(1,1,n,W2.second,n,1);
                    T2.insert(1,1,n,t,p,1);
                    T1.change(1,1,n,t,n,-1);
                    daan+=p-W2.first;
                }else{
                    T3.insert(1,1,n,t,p,1);
                }
            }
        }else{
            bool Chk=T2.check(1,1,n,t,p);
            if(Chk){
                T2.insert(1,1,n,t,p,-1);
                T1.change(1,1,n,t,n,1);
                daan-=p;
            }else{
                T3.insert(1,1,n,t,p,-1);
            }
            pair<int,int> ww=T1.query_y(1,1,n,1,n);  
            if(ww.first!=0){
                ww.second=0;
            }
            if(ww.second==n){
            }else{
                // cout<<"yuanshengouzi\n";
                pair<int,int> W=T3.query(1,1,n,ww.second+1,n);
                if(W.first!=0){
                    T2.insert(1,1,n,W.second,W.first,1);
                    T1.change(1,1,n,W.second,n,-1);
                    T3.insert(1,1,n,W.second,W.first,-1);
                    daan+=W.first;
                }
            }
        }
        cout<<daan<<'\n';
    }
    return 0;
}
```
