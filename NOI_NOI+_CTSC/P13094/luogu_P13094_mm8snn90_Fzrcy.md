直接统计 $[l,r]$ 内满足条件的 $j$ 的个数的复杂度爆炸，所以我们需要转换思路，考虑每个元素可以对哪些区间产生贡献。

设 $[L_i,R_i]$ 为 $i$ 可以对其产生贡献的最大区间，即 $i$ 对且仅对所有满足 $l\in[L_i,i],r\in [i,R_i]$ 的区间 $[l,r]$ 有贡献。

由于 $R_i$ 的求法与 $L_i$ 相似，所以我们只需考虑 $L_i$ 如何求。

我们按照 $x_i$ 从大到小的顺序依次考虑每个 $i$，问题变为求在 $i$ 左侧的离 $i$ 最近的 $j$，使得 $y_j\ge y_i$。$L_i$ 即为 $j+1$。二分加线段树的复杂度是单次 $O(\log^2n)$ 的，我们可以直接在线段树上二分，单次复杂度为 $O(\log n)$，

注意：题目没有要求 $x_i$ 两两不同，所以对于所有 $x_i$ 相同的 $i$，我们要放在一起考虑，不能分先后。

求出 $L_i,R_i$ 后将询问离线，直接扫描线即可。

总复杂度为 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e6+9;
struct node{int x,y,id;}a[N];
int n,q,L[N],R[N];
struct tree{
    int t[N<<2];
    inline void cls(int k=1,int l=1,int r=n){
        t[k]=-1;if(l==r)return;int mid=l+r>>1;
        cls(k<<1,l,mid),cls(k<<1|1,mid+1,r);
    }
    inline void ins(int x,int y,int k=1,int l=1,int r=n){
        if(l==r){t[k]=y;return;}int mid=l+r>>1;
        if(x<=mid)ins(x,y,k<<1,l,mid);
        else ins(x,y,k<<1|1,mid+1,r);
        t[k]=max(t[k<<1],t[k<<1|1]);
    }
    inline int fl(int x,int v,int k=1,int l=1,int r=n){
        if(t[k]<v)return l;
        if(l==r)return (v>t[k]||x==l)?l:l+1; int mid=l+r>>1;
        if(x<=mid)return fl(x,v,k<<1,l,mid);
        int ans=(t[k<<1|1]<v)?(mid+1):fl(x,v,k<<1|1,mid+1,r);
        if(ans>mid+1)return ans;
        if(t[k<<1]<v)return l;
        return fl(x,v,k<<1,l,mid);
    }
    inline int fr(int x,int v,int k=1,int l=1,int r=n){
        if(t[k]<v)return r;
        if(l==r)return (v>t[k]||x==l)?l:l-1; int mid=l+r>>1;
        if(x>mid)return fr(x,v,k<<1|1,mid+1,r);
        int ans=(t[k<<1]<v)?mid:fr(x,v,k<<1,l,mid);
        if(ans<mid)return ans;
        if(t[k<<1|1]<v)return r;
        return fr(x,v,k<<1|1,mid+1,r);
    }
}tr;
struct BIT{
    int c[N];
    inline void ins(int x,int v){
        for(;x<=n;x+=x&-x)c[x]+=v;
    }
    inline int Q(int x){
        int r=0;
        for(;x;x-=x&-x)r+=c[x];
        return r;
    }
}T1,T2;
int Ans[N],ql[N],qr[N];
vector<int>idx[N],Era[N];
int main(){
    cin>>n>>q,tr.cls();
    for(int i=1;i<=n;i++)cin>>a[i].x,a[i].id=i;
    for(int i=1;i<=n;i++)cin>>a[i].y;
    sort(a+1,a+n+1,[=](node x,node y){return x.x>y.x;});
    for(int i=1,j;i<=n;i=j){
        for(j=i;a[j].x==a[i].x&&j<=n;j++)tr.ins(a[j].id,a[j].y);
        for(int k=i;k<j;k++)
            L[a[k].id]=tr.fl(a[k].id,a[k].y),
            R[a[k].id]=tr.fr(a[k].id,a[k].y),
            Era[R[a[k].id]].push_back(a[k].id);
    }
    for(int i=1;i<=q;i++)
        cin>>ql[i]>>qr[i],idx[qr[i]].push_back(i);
    for(int i=1;i<=n;i++){
        T1.ins(L[i],1),T2.ins(i,1);
        for(auto j:idx[i]){
            int l=ql[j],r=qr[j];
            Ans[j]=T1.Q(l)-T2.Q(l-1);
        }
        for(auto j:Era[i])T1.ins(L[j],-1),T2.ins(j,-1);
    }
    for(int i=1;i<=q;i++)cout<<Ans[i]<<endl;
    return 0;
}
```
