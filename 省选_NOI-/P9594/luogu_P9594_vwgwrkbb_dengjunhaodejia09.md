这道题我想了一堆伪算，下面是思路与代码。

首先，这道题类似于动态规划，因为很多类似的都可以用数据结构优化动态规划解决。而这道题对顺序无要求，我们就要自己排序规定顺序。

首先看以右端点排序，此时若是当前区间包含另两区间，且这两区间颜色不同且无交，当前区间与后一区间颜色相同，就会出现问题。可自己画图理解。

发现包含且颜色相同不好处理，但由题目可得，颜色相同且包含是肯定会选的，可从这里入手。

我们考虑按右端点排序，对于不相交的区间，当然是直接转移即可，注意此时要加上完全包含且颜色相同的区间。对于相交颜色相同但不包含的区间，加上中间部分颜色相同且包含的区间便是正确的转移。完美考虑了包含的情况。

并，建议升紫。


```cpp
#include<bits/stdc++.h>
using namespace std;
int n,l,r,c,w,lsh[200005],tot,res,dp[200005];
map<int,int>id;
struct node{
    int l,r,c,w;
}a[100005];
inline bool cmp(node x,node y){
    if(x.r==y.r){
        return x.l>y.l;
    }
    return x.r<y.r;
}
int cnt,tree[10000007],lson[10000007],rson[10000007],vis[10000007],root1[200005],root2[200005];
void push_down(int id){
    if(lson[id]==0){
        lson[id]=++cnt;
    }
    if(rson[id]==0){
        rson[id]=++cnt;
    }
    tree[lson[id]]+=vis[id];
    tree[rson[id]]+=vis[id];
    vis[lson[id]]+=vis[id];
    vis[rson[id]]+=vis[id];
    vis[id]=0;
}
void insertt(int id,int l,int r,int W,int Ans){
    if(l==r){
        tree[id]=max(tree[id],Ans);
        return;
    }
    int mid=(l+r)/2;
    push_down(id);
    if(W<=mid){
        if(lson[id]==0){
            lson[id]=++cnt;
        }
        insertt(lson[id],l,mid,W,Ans);
    }else{
        if(rson[id]==0){
            rson[id]=++cnt;
        }
        insertt(rson[id],mid+1,r,W,Ans);
    }
    tree[id]=tree[lson[id]]+tree[rson[id]];
}
void insert(int id,int l,int r,int W,int Ans){
    if(l==r){
        tree[id]=max(tree[id],Ans);
        return;
    }
    int mid=(l+r)/2;
    push_down(id);
    if(W<=mid){
        if(lson[id]==0){
            lson[id]=++cnt;
        }
        insert(lson[id],l,mid,W,Ans);
    }else{
        if(rson[id]==0){
            rson[id]=++cnt;
        }
        insert(rson[id],mid+1,r,W,Ans);
    }
    tree[id]=max(tree[lson[id]],tree[rson[id]]);
}
void change(int id,int l,int r,int L,int R,int W){
    if(L<=l && r<=R){
        vis[id]+=W;
        tree[id]+=W;
        return;
    }
    push_down(id);
    int mid=(l+r)/2;
    if(R<=mid){
        if(lson[id]==0){
            lson[id]=++cnt;
        }
        change(lson[id],l,mid,L,R,W);
    }else if(L>mid){
        if(rson[id]==0){
            rson[id]=++cnt;
        }
        change(rson[id],mid+1,r,L,R,W);
    }else{
        if(lson[id]==0){
            lson[id]=++cnt;
        }
        change(lson[id],l,mid,L,R,W);
        if(rson[id]==0){
            rson[id]=++cnt;
        }
        change(rson[id],mid+1,r,L,R,W);
    }
    tree[id]=max(tree[lson[id]],tree[rson[id]]);
}
int queryy(int id,int l,int r,int L,int R){
    if(id==0){
        return 0;
    }
    if(L<=l && r<=R){
        return tree[id];
    }
    push_down(id);
    int mid=(l+r)/2;
    if(R<=mid){
        return queryy(lson[id],l,mid,L,R);
    }else if(L>mid){
        return queryy(rson[id],mid+1,r,L,R);
    }else{
        return queryy(lson[id],l,mid,L,R)+queryy(rson[id],mid+1,r,L,R);
    }
}
int query(int id,int l,int r,int L,int R){
    if(id==0){
        return 0;
    }
    if(L<=l && r<=R){
        return tree[id];
    }
    push_down(id);
    int mid=(l+r)/2;
    if(R<=mid){
        return query(lson[id],l,mid,L,R);
    }else if(L>mid){
        return query(rson[id],mid+1,r,L,R);
    }else{
        return max(query(lson[id],l,mid,L,R),query(rson[id],mid+1,r,L,R));
    }
}
int xds[100005];
int Max=0;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>l>>r>>c>>w;
        if(!id[c])id[c]=++cnt;
        c=id[c];
        a[i]={l,r,c,w};
        lsh[++tot]=l,lsh[++tot]=r;
    }
    sort(lsh+1,lsh+1+tot);
    tot=unique(lsh+1,lsh+1+tot)-lsh-1;
    for(int i=1;i<=n;i++){
        a[i].l=lower_bound(lsh+1,lsh+1+tot,a[i].l)-lsh;
        a[i].r=lower_bound(lsh+1,lsh+1+tot,a[i].r)-lsh;
        Max=max(Max,a[i].r);
    }
    sort(a+1,a+1+n,cmp);
    cnt=0;
    // for(rint i=1;i<=n;i++)cerr<<a[i].l<<" "<<a[i].r<<" "<<a[i].c<<" "<<a[i].w<<"\n";
    for(int i=1;i<=n;i++){
        int Ans=queryy(root1[a[i].c],1,Max,a[i].l,a[i].r);
        // int Ans=0;
        // for(int j=1;j<i;j++){
        //     if(a[i].l<=a[j].l && a[j].r<=a[i].r && a[j].c==a[i].c){
        //         Ans+=a[j].w;
        //     }
        // }
        dp[i]=a[i].w+Ans;
        if(a[i].l-1>=1){
            dp[i]=max(dp[i],query(root2[a[i].c],1,Max,1,a[i].l-1)+a[i].w);
            dp[i]=max(dp[i],query(root2[0],1,Max,1,a[i].l-1)+Ans+a[i].w);
        }
        if(root2[a[i].c]==0){
            root2[a[i].c]=++cnt;
        }
        change(root2[a[i].c],1,Max,1,a[i].l,a[i].w);
        insert(root2[a[i].c],1,Max,a[i].l,dp[i]);
        if(root2[0]==0){
            root2[0]=++cnt;
        }
        insert(root2[0],1,Max,a[i].r,dp[i]);
        // for(int j=1;j<i;j++){
        //     if(a[i].c==a[j].c && a[i].l>a[j].l){
        //         dp[i]=max(xds[j]+a[i].w,dp[i]);
        //     }
        //     if(a[j].r<a[i].l){
        //         dp[i]=max(dp[j]+a[i].w+Ans,dp[i]);
        //     }
        // }
        // xds[i]=dp[i];
        // for(int j=1;j<i;j++){
        //     if(a[j].l<=a[i].l && a[j].c==a[i].c){
        //         xds[j]+=a[i].w;
        //     }
        // }
        res=max(res,dp[i]);
        if(root1[a[i].c]==0){
            root1[a[i].c]=++cnt;
        }
        int Num=queryy(root1[a[i].c],1,Max,a[i].l,a[i].l);
        insertt(root1[a[i].c],1,Max,a[i].l,Num+a[i].w);
    }
    cout<<res<<"\n";

    return 0;
}
```
