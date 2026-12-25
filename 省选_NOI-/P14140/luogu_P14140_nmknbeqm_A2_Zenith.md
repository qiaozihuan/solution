写一发题解。

令 $c(i,x)$ 为 $\sum\limits_{j=1}^i[a_j<a_i]$，那 $[l,r]$ 的答案等于 $\sum\limits_{i=l}^r[c(i-1,i)-c(l-1,i) < k]$。

$c(i-1,i)$ 只和 $i$ 有关，设其为 $t_i$。可以树状数组求出。

好，接下来我们注意到一个事情，即：$t_i-c(l-1,i)$ 关于 $l$ 单调不增。所以对于每个 $i$，可以求出一个 $L_i$，使得在询问 $[l,r]$ 时若有 $L_i \le l \le i \le r$ 则 $i$ 会对这个询问产生贡献。这是经典的二维数点。

$L_i$ 应满足什么条件呢？推一下柿子：

$t_i-c(l-1,i) < k \Rightarrow t_i-k < c(l-1,i)$

问题出在那个 $c(l-1,i)$ 上。我们发现，可以开一个下标上的 BIT，按照值从小到大插入。比方说我们现在要插入**值** $x$，其位置在 $pos_x$，那这时所有 $<x$ 的值都已经被插入到 BIT 里面，我们可以直接二分来求出 $L_{pos_i}$。就做完了。$(n \log^2 n)$，瓶颈在树状数组+二分，可能可以用一些高妙的方法大力优化到一只 $\log$，但前者加个快读就可以过了。

```cpp
#include<bits/stdc++.h>
#define endl '\n'
// #define int long long
#define lb(x) ((x)&(-(x)))
using namespace std;
const int N=1e6+7;
int n,k,q;
int a[N],c[N],L[N],pos[N];
int t[N];
inline void Add(int x,int dt){
    for(int i=x;i<=n;i+=lb(i))t[i]+=dt;
}inline int Qry(int x){int Ans=0;
    for(int i=x;i;i-=lb(i))Ans+=t[i];
    return Ans;
}
struct OP{int l,i;};
vector<OP> v[N];
int Ans[N];
signed main(){ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    #ifndef ONLINE_JUDGE
    freopen("1.in","r",stdin);
    freopen("1.out","w",stdout);
    #endif
    cin>>n>>k>>q;
    for(int i=1;i<=n;i++){
        cin>>a[i];pos[a[i]]=i;c[i]=Qry(a[i]);Add(a[i],1);
    }memset(t,0,sizeof(t));
    for(int x=1;x<=n;x++){
        int i=pos[x];
        int l=1,r=i;
        while(l<r){
            int mid=l+r>>1;
            if(c[i]-k<Qry(mid-1))r=mid;
            else l=mid+1;
        }L[i]=l;Add(i,1);
    }memset(t,0,sizeof(t));
    for(int i=1;i<=q;i++){
        int l,r;cin>>l>>r;
        v[r].push_back((OP){l,i});
    }
    for(int r=1;r<=n;r++){
        Add(L[r],1);
        Add(r+1,-1);
        for(auto o:v[r])Ans[o.i]=Qry(o.l);
    }for(int i=1;i<=q;i++)cout<<Ans[i]<<endl;cout.flush();
    return 0;
}
```
