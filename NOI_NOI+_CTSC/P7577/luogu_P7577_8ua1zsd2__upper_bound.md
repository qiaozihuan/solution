~~我嘞个简单模拟题呀。~~

前置知识：主席树在线求解区间内出现过的数的数量。

这里我简单讲一下，记 $pre_i$ 表示前面出现过的最近的下标 $k$ 满足 $a_i=a_k$。那么区间内出现过的数的数量就等价于求区间 $[l,r]$ 中 $pre_i<l$ 的 $i$ 的个数，用主席树求解。

# 正题
观察一下原式：

$$\sum_{L=a}^{b}[e\le G(F(L,c),F(L,c+1),\cdots,F(L,d))\le f]$$

~~好像观察不出什么东西。~~

但是，我们可以发现，$G$ 函数里面包含的 $F$ 函数，他的区间范围是不断扩大的。而 $F$ 函数表示区间不同的数的个数，那么区间扩大意味着函数值单调不降。所以外面的 $G$ 函数是可以化简掉的。因为 $G$ 函数里面的值单调不降，且每次要么不加，要么只加一。所以原式可以化简为：

$$\sum_{L=a}^{b}[e\le F(L,d)-F(L,c)+1\le f]$$

~~然后就做不下去了。~~

接下来，我们考虑把外面的和式也给他去掉。怎么去掉呢？还是从单调性入手。想象一下看，当 $L$ 变成 $L+1$，那么 $F(L,d)$ 和 $F(L,c)$ 会怎么变？首先由于 $[L,d]$ 一定包含 $[L,c]$，那么如果 $a_L$ 是大区间里的唯一一个值为 $a_L$ 的。那么他一定是小区间里唯一一个值为 $a_L$ 的，也就是说，如果大区间的 $F$ 函数值下降了，那么小区间的肯定也下降了，所以 $F(L,d)−F(L,c)+1$ 的值的变化是不下降的。那处理一个有单调性的数列可以怎么办，二分呗。设 $val_L=F(L,d)−F(L,c)+1$，那么我们二分找到第一个 $L_1$ 满足 $val_{L_1}\ge e$，找到第一个 $L_2$ 满足 $val_{L_2}\le f$，那么答案就是 $L_2-L_1+1$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=3e5+5;
map<int,int> mp;
int n,q,lst,root[maxn],tot,cc[4],a,b,c,d,e,f,x;
struct node{
    int l,r,val;
}w[maxn<<5];
void update(int &rt,int l,int r,int k){
    w[++tot]=w[rt];rt=tot;w[rt].val++;
    if(l==r) return;int mid=l+r>>1;
    if(k<=mid) update(w[rt].l,l,mid,k);
    else update(w[rt].r,mid+1,r,k);
}
int query(int v,int u,int l,int r,int k){
    if(l==r||r<=k) return w[u].val-w[v].val;
    int mid=l+r>>1;
    if(k<=mid) return query(w[v].l,w[u].l,l,mid,k);
    else return w[w[u].l].val-w[w[v].l].val+query(w[v].r,w[u].r,mid+1,r,k);
}
int qwq(int x){return query(root[x-1],root[d],0,n,x-1)-query(root[x-1],root[c],0,n,x-1)+1;}
int solve(){
    if(f<qwq(a)||qwq(b)<e) return 0;
    int l=a,r=b;
    while(l<r){
        int mid=l+r>>1;
        if(e<=qwq(mid)) r=mid;
        else l=mid+1;
    }
    int ans=l;l=a;r=b;
    while(l<r){
        int mid=l+r+1>>1;
        if(qwq(mid)<=f) l=mid;
        else r=mid-1;
    }
    return l-ans+1;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        root[i]=root[i-1];cin>>x;
        if(mp.count(x)) update(root[i],0,n,mp[x]);
        else update(root[i],0,n,0);
        mp[x]=i;
    }
    while(q--){
        for(int i=0;i<4;i++) cin>>cc[i],cc[i]=(cc[i]+lst)%n+1;
        sort(cc,cc+4);a=cc[0];b=cc[1];c=cc[2];d=cc[3];
        cin>>e>>f;lst=solve();cout<<lst<<"\n";
    }
    return 0;
}
```
