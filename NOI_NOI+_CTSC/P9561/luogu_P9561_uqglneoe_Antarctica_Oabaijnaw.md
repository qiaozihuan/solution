一直在想按右端点排序怎么做，结果思考 5h 无果。然后改成左端点排序 1h 过了。

空悲切。

先把所有端点离散化到 $O(n)$ 级别，设去重后的端点数为 $m$。考虑把所有线段按左端点排序。定义 $cnt_{col,p}$ 表示此时的合法方案中，已经选择的线段覆盖到的最右端点为 $p$，覆盖 $p$ 的线段颜色为 $col$ 的方案数。显然不可能有不同色的线段覆盖 $p$。

考虑转移。当转移到线段 $i$ 时，首先可以只选 $i$，$cnt_{c_i,r_i}$ 加 1。对于先前方案，如果最右端点颜色与线段不同，则必须不交，$p<l_i$，将 $\sum_{p=1}^{l_i-1}cnt_{c_i\oplus 1,p}$ 累加到 $cnt_{c_i,r_i}$；若相同，当 $p\le r_i$ 时最右端点在 $r_i$，将 $\sum_{p=1}^{r_i}cnt_{c_i,p}$ 累加到 $cnt_{c_i,r_i}$。当 $p>r_i$ 时，由于此前线段的 $l_j\le l_i$，所以线段 $i$ 一定和覆盖最右端点的线段有交，可加可不加，则对任意 $p>r_i$，$cnt_{c_i,p}$ 乘 2。

单点加，区间乘，区间求和，显然是线段树。

答案即为 $(\sum_{col=0}^1\sum_{p=1}^mcnt_{col,p}) +1$，因为不选也算。

等等，你们怎么全在按右端点排序？

看来是我的脑回路太清奇了。

Code:

```cpp
#include<bits/stdc++.h>
#define int  long long
#define ls (id<<1)
#define rs (id<<1|1)
using namespace std;
const int mod=998244353;
int T,n;
struct lines{
    int l,r,c;
    bool operator<(const lines &o)const{
        if(l==o.l)return r>o.r;
        return l<o.l;
    }
}a[200005];
int m;
struct segment{
    int l,r,sum,tag;
}t[2][1000005];
void build(int op,int id,int l,int r){
    t[op][id].l=l,t[op][id].r=r,t[op][id].sum=0,t[op][id].tag=1;
    if(l==r)return;
    int mid=(l+r)/2;
    build(op,ls,l,mid);
    build(op,rs,mid+1,r);
}
void pushdown(int op,int id){
    if(t[op][id].tag!=1){
        t[op][ls].tag*=t[op][id].tag,t[op][ls].tag%=mod;
        t[op][ls].sum*=t[op][id].tag%mod,t[op][ls].sum%=mod;
        t[op][rs].tag*=t[op][id].tag,t[op][rs].tag%=mod;
        t[op][rs].sum*=t[op][id].tag%mod,t[op][rs].sum%=mod;
        t[op][id].tag=1;
    }
}
void modify(int op,int id,int l,int r,int k){
    if(t[op][id].l>r||t[op][id].r<l||l>r)return;
    if(t[op][id].l>=l&&t[op][id].r<=r){
        t[op][id].sum*=k,t[op][id].sum%=mod;
        t[op][id].tag*=k,t[op][id].tag%=mod;
        return;
    }
    pushdown(op,id);
    modify(op,ls,l,r,k);
    modify(op,rs,l,r,k);
    t[op][id].sum=(t[op][ls].sum+t[op][rs].sum)%mod;
}
void update(int op,int id,int x,int k){
    if(t[op][id].l>x||t[op][id].r<x)return;
    if(t[op][id].l==t[op][id].r){
        t[op][id].sum+=k,t[op][id].sum%=mod;
        return;
    }
    pushdown(op,id);
    update(op,ls,x,k);
    update(op,rs,x,k);
    t[op][id].sum=(t[op][ls].sum+t[op][rs].sum)%mod;
}
int query(int op,int id,int l,int r){
    if(t[op][id].l>r||t[op][id].r<l||l>r)return 0;
    if(t[op][id].l>=l&&t[op][id].r<=r)return t[op][id].sum;
    pushdown(op,id);
    return (query(op,ls,l,r)+query(op,rs,l,r))%mod;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>T;
    while(T--){
        cin>>n;
        vector<int>ln;
        for(int i=1;i<=n;i++)cin>>a[i].l>>a[i].r>>a[i].c,ln.push_back(a[i].l),ln.push_back(a[i].r);
        sort(ln.begin(),ln.end());
        ln.erase(unique(ln.begin(),ln.end()),ln.end());
        m=ln.size();
        for(int i=1;i<=n;i++){
            a[i].l=lower_bound(ln.begin(),ln.end(),a[i].l)-ln.begin()+1;
            a[i].r=lower_bound(ln.begin(),ln.end(),a[i].r)-ln.begin()+1;
        }
        sort(a+1,a+1+n);
        build(0,1,1,m);
        build(1,1,1,m);
        for(int i=1;i<=n;i++){
            int res1=(query(a[i].c,1,1,a[i].r)+query(a[i].c^1,1,1,a[i].l-1))%mod;
            update(a[i].c,1,a[i].r,res1+1);
            modify(a[i].c,1,a[i].r+1,m,2);
        }
        cout<<(t[0][1].sum+t[1][1].sum+1)%mod<<"\n";
    }
}
```
