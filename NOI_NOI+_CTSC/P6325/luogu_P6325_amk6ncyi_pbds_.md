写个简单易懂的单 $\log$ 做法。

首先显然先把 $B$ 离散化。

设询问为 $(A_i,B_i)$，考虑如果我们确定了答案的 $B$，那么想要确定答案的 $A$ 直接开个 `set` 在上面二分即可。

考虑怎么确定答案的 $B$（设为 $B_j$）。首先 $B_j=B_i$ 可以先判掉（找 $B_i$ 对应的 `set` 有没有合法的即可）。对于每个 $B$ 的可能取值 $t$，维护每个 $B=t$ 的点对应的 $A$ 的最大值（记为 $mx_t$），然后查询的时候就需要找到第一个 $B_j>B_i$ 且 $mx_{B_j}\ge A_i$ 的 $B_j$（因为优先要求 $B$ 最小），这个是简单的，直接开一棵维护区间 $\max$ 的线段树，在线段树上二分即可（不能用 ST 表，因为还有修改操作）。确定了 $B_j$ 之后再在 $B_j$ 对应的 `set` 上二分找出答案。然后就做完了，时间复杂度 $O(n\log n)$（修改 $O(\log n)$，线段树上二分 $O(\log n)$，`set` 上二分 $O(\log n)$，共 $O(n)$ 次操作）。

```cpp
#include<bits/stdc++.h>
using namespace std;
int mx[525005];
set<pair<int,int>>st[200005];
int lsh[200005];
unordered_map<int,int>ls;
char op[200005];int a[200005],b[200005],aa[200005],bb[200005];
void update(int k,int l,int r,int x,int v){
    if(l==r){
        mx[k]=max(mx[k],v);
        return;
    }
    int mid=l+r>>1;
    if(x<=mid)update(k<<1,l,mid,x,v);
    else update(k<<1|1,mid+1,r,x,v);
    mx[k]=max(mx[k<<1],mx[k<<1|1]);
}
int query(int k,int l,int r,int x,int v){
    if(mx[k]<v)return r+1;
    if(l==r)return l;
    int mid=l+r>>1;
    if(x>mid)return query(k<<1|1,mid+1,r,x,v);
    else if(l>=x){
        if(mx[k<<1]>=v)return query(k<<1,l,mid,x,v);
        else return query(k<<1|1,mid+1,r,x,v);
    }
    else{
        int ans1=query(k<<1,l,mid,x,v);
        if(ans1<=mid)return ans1;
        else return query(k<<1|1,mid+1,r,x,v);
    }
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n;
    cin>>n;
    int cnt=0;
    for(int i=1;i<=n;i++){
        cin>>op[i]>>a[i];
        if(op[i]=='D')cin>>b[i],lsh[++cnt]=b[i];
    }
    sort(lsh+1,lsh+cnt+1);
    int m=unique(lsh+1,lsh+cnt+1)-lsh-1;
    for(int i=1;i<=m;i++)ls[lsh[i]]=i;
    for(int i=1;i<=n;i++)b[i]=ls[b[i]];
    cnt=0;
    for(int i=1;i<=n;i++){
        if(op[i]=='D'){
            cnt++;
            update(1,1,m,b[i],a[i]);
            aa[cnt]=a[i];
            bb[cnt]=b[i];
            st[b[i]].insert({a[i],cnt});
        }
        if(op[i]=='P'){
            int x=bb[a[i]],y=aa[a[i]];
            auto c=st[x].lower_bound({y+1,0});
            if(c!=st[x].end()){
                cout<<(*c).second<<'\n';
                continue;
            }
            if(x==m){
                cout<<"NE\n";
                continue;
            }
            int bbb=query(1,1,m,x+1,y);
            if(bbb==m+1)cout<<"NE\n";
            else cout<<(*(st[bbb].lower_bound({aa[a[i]],0}))).second<<'\n';
        }
    }
}
```
