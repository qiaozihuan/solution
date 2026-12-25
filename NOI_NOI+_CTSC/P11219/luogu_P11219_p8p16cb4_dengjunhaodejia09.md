这道题首先你可以先把所有的 yy 能涂色的区间找到，此时你会发现这些区间的最左边的左端点到最右边的右端点若 youyou 能一次性读完，即是 youyou 胜，否则 yy 胜。这是为什么呢？让我们来证明一下。

首先，我们判掉区间最大值大于 w1 的情况，若 youyou 此时能一次全部涂红，那 youyou 可以先把除了这个区间以外的所有位置全涂红，再把这个区间涂红。如果 youyou 一次不能涂完这个区间，那 yy 可以反复涂边界上的区间，这样 youyou 便不能涂完这个区间了，那么 yy 获胜。

接下来只需要话区间为单点，改单点修改为区间修改，再线段树二分找的这个区间即可。注意要特判几种情况。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
struct node{
    int tree[1919810],vis[1919810];
    void push_down(int id,int l,int r){
        int mid=(l+r)/2;
        tree[id*2]+=vis[id];
        tree[id*2+1]+=vis[id];
        vis[id*2]+=vis[id];
        vis[id*2+1]+=vis[id];
        vis[id]=0;
    }
    void push_up(int id){
        tree[id]=max(tree[id*2],tree[id*2+1]);
    }
    void change(int id,int l,int r,int L,int R,int W){
        if(L<=l && r<=R){
            tree[id]+=W;
            vis[id]+=W;
            return;
        }
        push_down(id,l,r);
        int mid=(l+r)/2;
        if(R<=mid){
            change(id*2,l,mid,L,R,W);
        }else if(L>mid){
            change(id*2+1,mid+1,r,L,R,W);
        }else{
            change(id*2,l,mid,L,R,W);
            change(id*2+1,mid+1,r,L,R,W);
        }
        push_up(id);
    }
    int query(int id,int l,int r,int L,int R){
        if(L<=l && r<=R){
            return tree[id];
        }
        push_down(id,l,r);
        int mid=(l+r)/2;
        if(R<=mid){
            return query(id*2,l,mid,L,R);
        }else if(L>mid){
            return query(id*2+1,mid+1,r,L,R);
        }else{
            return max(query(id*2,l,mid,L,R),query(id*2+1,mid+1,r,L,R));
        }
    }
    int mid_query_r(int id,int l,int r,int L,int R,int ans){
        if(L<=l && r<=R){
            if(tree[id]<=ans){
                return -1;
            }
        }
        if(l==r){
            return 1;
        }
        push_down(id,l,r);
        int mid=(l+r)/2;
        if(R<=mid){
            return mid_query_r(id*2,l,mid,L,R,ans);
        }else if(L>mid){
            int ansa=mid_query_r(id*2+1,mid+1,r,L,R,ans);
            if(ansa==-1){
                return -1;
            }
            return mid-l+1+ansa;
        }else {
            int Ans=mid_query_r(id*2+1,mid+1,r,L,R,ans);
            if(Ans==-1){
                return mid_query_r(id*2,l,mid,L,R,ans);
            }
            return mid-l+1+Ans;
        }
    }
    int mid_query_l(int id,int l,int r,int L,int R,int ans){
        // cout<<l<<' '<<r<<' '<<L<<" "<<R<<' '<<tree[id]<<"\n";
        if(L<=l && r<=R){
            if(tree[id]<=ans){
                return -1;
            }
        }
            // cout<<"\n"<<"SS "<<l<<' '<<r<<' '<<L<<" "<<R<<' '<<tree[id]<<'\n';
        if(l==r){
            return 1;
        }
        push_down(id,l,r);
        int mid=(l+r)/2;
        if(R<=mid){
            return mid_query_l(id*2,l,mid,L,R,ans);
        }else if(L>mid){
            int ansa=mid_query_l(id*2+1,mid+1,r,L,R,ans);
            if(ansa==-1){
                return -1;
            }
            return mid-l+1+ansa;
        }else {
            int Ans=mid_query_l(id*2,l,mid,L,R,ans);
            if(Ans==-1){
                int ansa=mid_query_l(id*2+1,mid+1,r,L,R,ans);
                if(ansa==-1){
                    return -1;
                }
                return mid-l+1+ansa;
            }
            return Ans;
        }
        
    }
}Tree_l;
struct nodea{
    int tree[1919810],vis[1919810],M=1;
    void build(int n){
        while(M<n+2){
            M<<=1;
        }
    }
    void insert(int id,int W){
        int idl=id+M;
        while(idl){
            tree[idl]+=W;
            idl>>=1;
        }
    }
    int query(int L,int R){
        int l=L+M-1,r=R+M+1,ans=0;
        for(;(l>>1)!=(r>>1);l>>=1,r>>=1){
            if(!(l&1)){
                ans+=tree[l^1];
            }
            if(r&1){
                ans+=tree[r^1];
            }
        }
        return ans;
    }
}Tree;
struct nodeb{
    int tree[1919810],vis[1919810],M=1;
    void build(int n){
        while(M<n+2){
            M<<=1;
        }
    }
    void insert(int id,int W){
        int idl=id+M;
        tree[id+M]+=W;
        while(idl){
            tree[idl]=max(tree[id+M],tree[idl]);
            idl>>=1;
        }
    }
    int query(int L,int R){
        int l=L+M-1,r=R+M+1,ans=0;
        for(;(l>>1)!=(r>>1);l>>=1,r>>=1){
            if(!(l&1)){
                ans=max(ans,tree[l^1]);
            }
            if(r&1){
                ans=max(ans,tree[r^1]);
            }
        }
        return ans;
    }
}Tree_M;
int read(){
    int ch=getchar(),x=0,f=1;
    for(;!isdigit(ch);ch=getchar())f=(ch=='-'?-1:1);
    for(;isdigit(ch);ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
int a[1919810];
signed main(){
    int n,q,cx,cy,wx,wy;
    n=read();
    q=read();
    cx=read();
    cy=read();
    wx=read();
    wy=read();
    Tree.build(n);
    Tree_M.build(n);
    for(int i=1;i<=n;i++){
        a[i]=read();
        Tree.insert(i,a[i]);
        Tree_M.insert(i,a[i]);
    }
    int Sum=0,l=1,r=0;
    for(int i=1;i<=n;i++){
        r++;
        Sum+=a[r];
        if(r-l+1>cy){
            Sum-=a[l];
            l++;
        }
        if(r-l+1==cy){
            Tree_l.change(1,1,n,l,l,Sum);
        }
    }
    int cnt=0;
    for(int i=1;i<=q;i++){
        int opt=read(),l=read(),r=read();
        if(opt==1){
            Tree_l.change(1,1,n,max(1ll,l-cy+1),l,r);
            Tree.insert(l,r);
            Tree_M.insert(l,r);
        }else{
                cnt++;
                // cout<<cnt<<'\n';
                // cout<<wy<<'\n';
            if(Tree_M.query(l,r)>wx){
                cout<<"tetris\n";
                continue;
            }
            if(r-l+1<=cx && Tree.query(l,r)<=wx){
                cout<<"cont\n";
                continue;
            }
            if(r-l+1<=cy){
                if(Tree.query(l,r)>wy){
                    cout<<"tetris\n";
                }else{
                    cout<<"cont\n";
                }
            }else{
                // cout<<l<<' '<<r<<"\n";
                if(Tree_l.query(1,1,n,l,r-cy+1)<=wy){
                    cout<<"cont\n";
                    continue;
                }
                int L=Tree_l.mid_query_l(1,1,n,l,r-cy+1,wy),R=-1+cy+Tree_l.mid_query_r(1,1,n,l,r-cy+1,wy);
                // cout<<L<<' '<<R<<' '<<l<<' '<<r-cy+1<<"\n";
                // cout<<Tree_l.query(1,1,n,1,1)<<"\n";
                if(R-L+1<=cx && Tree.query(L,R)<=wx){
                    cout<<"cont\n";
                }else{
                    cout<<"tetris\n";
                }
            }
        }
    }
    return 0;
}
```
