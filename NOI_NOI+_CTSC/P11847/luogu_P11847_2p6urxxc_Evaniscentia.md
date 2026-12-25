[题目传送门](https://www.luogu.com.cn/problem/P11847)。

典题。

## 思路

首先对于每个 $k$，将其对应的答案表示出来：

$$ \max_{|S|\ge k}\left(\sum_{i\in S}a_i-\mathrm{sum}(S,k) \right)$$

其中 $\mathrm{sum}(S,k)=\max_{T\subseteq S,|T|=k} \sum_{i\in T}(a_i+b_i)$。

套路的，将序列按 $a_i+b_i$ 排序，枚举 $i$，表示在 $i$ 前面选了 $k$ 个，答案就是：

$$\max_{|S|=k}\left[\max_{j\in S}j\le i\right]\left(\sum_{j=i+1}^n a_j-\sum_{j\in S}b_j \right)$$

直接 set/主席树求即可，单次询问时间复杂度 $\mathcal O(n\log n)$。

对于每个 $k$，使答案最大的 $i$ 我们称为 $k$ 的决策点 $f(k)$，不难发现 $\forall k_1\le k_2$，均有 $f(k_1)\le f(k_2)$（当 $k\gets k+1$ 时，考虑其决策点的走向，不难发现只有决策点右移或不动才是最优的），直接决策单调性分治即可，时间复杂度 $\mathcal O(n\log^2 n)$。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn=2e5+7;
const ll inf=1e12;
int n,m,Q;
struct node{
    int a,b;
}a[Maxn];
int b[Maxn];
ll ans[Maxn];
ll sm[Maxn];

int rt[Maxn],tot;
struct TREE{
    int l,r,o;
    ll val;
}t[Maxn*23];

inline int clone(int node,int val){
    t[++tot]=t[node];
    t[tot].o++,t[tot].val+=val;
    return tot;
}
void buildtree(int &node,int l,int r){
    if(!node) node=++tot;
    if(l==r) ;
    else{
        int mid=(l+r)>>1;
        buildtree(t[node].l,l,mid);
        buildtree(t[node].r,mid+1,r);
    }
}
int modify(int node,int l,int r,int x,int v){
    node=clone(node,v);
    if(l==r) ;
    else{
        int mid=(l+r)>>1;
        if(x<=mid) t[node].l=modify(t[node].l,l,mid,x,v);
        else t[node].r=modify(t[node].r,mid+1,r,x,v);
    }
    return node;
}
ll query(int node,int l,int r,int k){
    if(l==r) return 1ll*b[l]*k;
    int mid=(l+r)>>1,lv=t[t[node].l].o;
    if(k<=lv) return query(t[node].l,l,mid,k);
    else return t[t[node].l].val+query(t[node].r,mid+1,r,k-lv);
}

void solve(int l,int r,int L,int R){
    if(l>r) return ;
    if(L==R){
        for(int i=l;i<=r;i++) ans[i]=sm[L+1]-query(rt[L],1,m,i);
        return ;
    }
    int mid=(l+r)>>1,ansp=0; ll ansv=-inf;

    for(int i=max(L,mid);i<=R;i++){
        if(sm[i+1]-query(rt[i],1,m,mid)>ansv)
            ansv=sm[i+1]-query(rt[i],1,m,mid),ansp=i;
    }
    ans[mid]=ansv;
    solve(l,mid-1,L,ansp), solve(mid+1,r,ansp,R);
}

int main(){
    scanf("%d%d",&n,&Q);
    for(int i=1;i<=n;i++) scanf("%d%d",&a[i].a,&a[i].b),b[i]=a[i].b;

    sort(a+1,a+n+1,[](node x,node y){
        return x.a+x.b>y.a+y.b;
    });
    for(int i=n;i;i--) sm[i]=sm[i+1]+a[i].a;

    sort(b+1,b+n+1);
    m=unique(b+1,b+n+1)-b-1;

    buildtree(rt[0],1,m);
    for(int i=1;i<=n;i++){
        int p=lower_bound(b+1,b+m+1,a[i].b)-b; 
        rt[i]=modify(rt[i-1],1,m,p,a[i].b);
    }

    solve(0,n,0,n);

    while(Q--){
        int x; scanf("%d",&x); 
        printf("%lld\n",ans[x]);
    }

    return 0;
}
```
