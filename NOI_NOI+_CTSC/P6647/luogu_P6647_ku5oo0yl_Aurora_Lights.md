首先考虑朴素的 $dp$。设 $f_i$ 表示最后访问的是第 $i$ 个景点的最大评分，则在一天中有显然的转移：

$$f_i=\max_{j=i-k}^{i-1} (f_j+\max_{l=j+1}^i a_l)$$

需要转移 $T=\lceil\frac{n}{k}\rceil$ 轮，每轮复杂度 $O(nk)$，总时间复杂度 $O(n^2)$，需要优化。发现天数限制并不好处理，考虑把它**在转移式中体现出来**。一次转移相当于经历了一天的旅行，那么如果**给每次转移都减去无穷小的值**，那么就算每个 $a$ 的元素都产生了贡献也无法抵消损失，进而保证了每天访问尽量多的景点，从而保证了最少天数。最后 $f_n$ 加上 $T$ 个无穷大的值即为答案。

现在的转移式是：

$$f_i=\max_{j=i-k}^{i-1} (f_j+\max_{l=j+1}^i a_l)-\infty$$

瓶颈在于求出一段区间的最大值，并且要与对应的 $f$ 关联起来（就是维护括号里面的东西）。考虑新加入一个数 $a_i$ 带来的变化，会对它**左边所有最大值比它小的数**产生贡献。那么可以使用一个单调栈维护（从栈底到栈顶数值大小递减，不是下标），对于当前栈顶的下标 $st_{tp}$，如果满足 $a_i\ge a_{st_{tp}}$，那么会对 $j\in[st_{tp-1},st_tp-1]$ 的 $f_j$ 产生 $a_i- a_{st_{tp}}$ 的贡献。维护之后直接区间查询最大值即可。整个过程使用线段树维护。由于每个数都只会被一个比它大的数覆盖一次，因此总时间复杂度是 $O(n\log n)$。

```cpp
#include<iostream>
#include<cstdio>
#include<cmath>
#define inf 1000000000000
#define N 1000010
#define int long long
using namespace std;
int n,k,a[N],f[N],tt;
int st[N],tp;
struct T{
    int v,lzy;
}t[N*4];
void pushdown(int u){
    if(t[u].lzy){
        t[u<<1].v+=t[u].lzy;
        t[u<<1].lzy+=t[u].lzy;
        t[u<<1|1].v+=t[u].lzy;
        t[u<<1|1].lzy+=t[u].lzy;
        t[u].lzy=0;
    }
    return;
}
void pushup(int u){
    t[u].v=max(t[u<<1].v,t[u<<1|1].v);
    return;
}
void update(int u,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R){
        t[u].v+=v;
        t[u].lzy+=v;
        return;
    }
    pushdown(u);
    int mid=(l+r)>>1;
    if(L<=mid)update(u<<1,l,mid,L,R,v);
    if(R>mid)update(u<<1|1,mid+1,r,L,R,v);
    pushup(u);
    return;
}
int query(int u,int l,int r,int L,int R){
    if(L<=l&&r<=R)return t[u].v;
    pushdown(u);
    int mid=(l+r)>>1,mx=-inf*tt;
    if(L<=mid)mx=max(mx,query(u<<1,l,mid,L,R));
    if(R>mid)mx=max(mx,query(u<<1|1,mid+1,r,L,R));
    return mx;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n>>k;
    tt=ceil(n*1.0/k);
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1;i<=n;i++){
        while(tp&&a[i]>=a[st[tp]]){
            update(1,0,n,max(st[tp-1],0ll),max(st[tp]-1,0ll),a[i]-a[st[tp]]);
            tp--;
        }
        st[++tp]=i;
        update(1,0,n,i-1,i-1,a[i]);
        f[i]=query(1,0,n,max(i-k,0ll),i-1)-inf;
        update(1,0,n,i,i,f[i]);
        // cout<<f[i]<<endl;
    }
    cout<<f[n]+tt*inf;
    return 0;
}
```
