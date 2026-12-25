~~这道题真没上一题难吧，可他们非要把这题放后面。~~

这题居然撞了吗，可惜了。

考虑我们先固定一个起点 $l$，设其终点为 $r$，表示 $l$ 之后第一个使得 $\text{mex} \ge k$ 的位置。

我们考虑 $k$ 从 $0$ 到 $n$ 的过程。

初始 $k=0$，显然 $r=l$。

当 $k$ 不断增大时，设后面第一个等于 $k-1$ 的位置为 $pos$，那么 $r=\max(r,pos)$，
那么我们每次拿这一次的 $r$ 减去上一次的 $r$ 就可以得到以 $l$ 开始，$\text{mex}=k-1$ 的区间数量。

考虑我们对每一个 $l$，都维护一个 $r$，假设当前 $\text{mex}=k$。
那么设第 $i$ 个 $k-1$ 所在的位置为 $pos_i$，特别的，我们认为在第 $n+1$ 个位置上存在所有的数，并且 $pos_0=0$。
那么，每次我们对 $r$ 的修改可以认为是，对 $(pos_{i-1},pos_i)$ 中的位置所对应的 $r$ 对 $pos_i$ 取 $\max$。
然后为了统计区间数量，我们还要维护所有 $r$ 的和，即全局求和。

那么我们需要进行的操作就是区间取 $\max$，全局求和，并且我们在任意时刻 $r$ 序列都是单调不降的。
我们可以用 Segment tree beats 维护这个序列，均摊时间复杂度 $O(n\log n)$。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long
#define ls (x<<1)
#define rs (x<<1|1)
using namespace std;
const int N=1e6+10,inf=1e9;
struct node{
    int mn,mnn,num,sum;
    node operator + (node t){
        node res=(node){0,0,0,sum+t.sum};
        if(mn<t.mn) res.mn=mn,res.mnn=min(mnn,t.mn),res.num=num;
        else if(mn>t.mn) res.mn=t.mn,res.mnn=min(t.mnn,mn),res.num=t.num;
        else res.mn=mn,res.mnn=min(mnn,t.mnn),res.num=num+t.num;
        return res;
    }
    node operator + (int t){
        return (node){t,mnn,num,sum+(t-mn)*num};
    }
}tr[N<<2];
int s[N],tag[N<<2];
vector<int> pos[N];
void up(int x){
    tr[x]=tr[ls]+tr[rs];
    return ;
}
void down(int x){
    if(!tag[x]) return ;
    if(tag[x]>tr[ls].mn) tr[ls]=tr[ls]+tag[x],tag[ls]=tag[x];
    if(tag[x]>tr[rs].mn) tr[rs]=tr[rs]+tag[x],tag[rs]=tag[x];
    tag[x]=0;
    return ;
}
void build(int x,int l,int r){
    if(l==r){
        tr[x]=(node){l,inf,1,l};
        return ;
    }
    int mid=(l+r)>>1;
    build(ls,l,mid),build(rs,mid+1,r),up(x);
    return ;
}
void upd(int x,int l,int r,int L,int R,int k){
    if(k<=tr[x].mn) return ;
    if(L<=l&&r<=R&&k<tr[x].mnn){
        tr[x]=tr[x]+k,tag[x]=k;
        return ;
    }
    int mid=(l+r)>>1;
    down(x);
    if(L<=mid) upd(ls,l,mid,L,R,k);
    if(R>mid) upd(rs,mid+1,r,L,R,k);
    up(x);
    return ;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int n,ans=0;
    cin >>n;
    for(int i=1,x;i<=n;i++) cin >>x,pos[x].push_back(i);
    for(int i=0;i<=n;i++) pos[i].push_back(n+1);
    build(1,1,n),s[0]=tr[1].sum;
    for(int i=1;i<=n+1;i++){
        int lst=1;
        for(auto j:pos[i-1]) if(lst<=n) upd(1,1,n,lst,j-1,j),lst=j+1;
        s[i]=tr[1].sum;
    }
    for(int i=0;i<=n;i++) ans^=i*((s[i+1]-s[i])&1);
    cout <<ans;
    return 0;
}

```
:::
