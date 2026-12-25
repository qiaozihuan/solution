首先考虑 $k=n-1$ 的情况。简单推一推式子可得：将答案之和能够拆成若干个单项式之和，则每个单项式都有且仅有一个底项的次数为 $2$。用这个性质去枚举，设次数为 $2$ 的底项是 $a_i$，则除了 $a_i$ 之外的 $a$ 的子集的乘积乘上 $a_i^2$ 必然会对答案做贡献。于是对于 $i$，它的贡献是

$$a_i^2\prod \limits _{j=1} ^ {i-1} (a_j+1) \prod \limits _{j=i+1} ^ {n} (a_j+1) $$

然后结合上一些什么前缀和后缀和就能乱斗了。

然后考虑 $k\neq n-1$ 的情况。

不难注意到此时若是对于每个长度为 $k$ 的子段按上面的方法去计算，那么就会算多。进一步观察发现 $[1,k],[2,k+1]$ 两段会多算 $[2,k]$，那么就需要减去 $[2,k]$，同理也要减去 $[3,k+1]$。这两段不会重吗？不会。可以想为 $[2,k]$ 减在 $[1,k]$ 上，减完后 $[1,k],[2,k+1]$ 就毫无联系了，那么 $[3,k+1]$ 自然也不会波及到 $[2,k]$。

设 $[x,y]$ 的答案为 $f(x,y)$，则答案为
$$\sum_{i=1}^{k-n-1}(f(i,k+i)-f(i+1,k+i-1))+f(k-n,n)$$

注意到**模数非质数**，于是不能用除法，算各种前缀后缀比较麻烦。注意到询问次数为 $O(n)$，考虑使用 $\log$ ds 进行维护。

比较直接的，设段 $[l,r]$ 存的就是 $f(l,r)$，那么考虑合并两段 $f(a,b),f(b+1,c)$。

还是考虑 $i$ 的贡献：对于 $i \in [a,b]$，$i$ 的贡献将会乘上 $mul(b+1,c)$；对于 $i \in (b,c]$，$i$ 的贡献会乘上 $mul(a,b)$。于是有：
$$f(a,c)=f(a,b)mul(b+1,c)+f(b+1,c)mul(a,b)$$

$mul$ 的 $\log$ 维护是简单的。使用符合条件的 ds 即可。复杂度 $O(n\log n)$。

由于线段树比较通用，不易出错，于是我就用了线段树。

```cpp
#include<bits/stdc++.h>
using namespace std;

int mod;

int a[1145140];
struct node{
    int l,r;
    long long ans,mul;
}tr[4*1145140];

void build(int p,int l,int r){
    tr[p].l=l;tr[p].r=r;
    if(l==r){
        tr[p].mul=(a[l]+1)%mod;
        tr[p].ans=(1ll*a[l]*a[l])%mod;
        return ;
    }
    int mid=(l+r)/2;
    build(p*2,l,mid);build(p*2+1,mid+1,r);
    tr[p].mul=tr[p*2].mul*tr[p*2+1].mul%mod;
    tr[p].ans=(tr[p*2].ans*tr[p*2+1].mul+tr[p*2+1].ans*tr[p*2].mul)%mod;
    // printf("%d~%d:mul:%lld,ans:%lld\n",l,r,tr[p].mul,tr[p].ans);
}

pair<long long,long long> query(int p,int l,int r){
    if(l>r)return make_pair(0,1);
    if(l<=tr[p].l&&tr[p].r<=r)return make_pair(tr[p].ans,tr[p].mul);
    int mid=(tr[p].l+tr[p].r)/2;
    if(l>mid)return query(p*2+1,l,r);
    else if(r<=mid)return query(p*2,l,r);
    else {
        auto lans=query(p*2,l,r),rans=query(p*2+1,l,r);
        return make_pair((lans.first*rans.second+lans.second*rans.first)%mod,lans.second*rans.second%mod);
    } 
}

int main(){
    int n,k;
    cin>>n>>k>>mod;
    for(int i=1;i<=n;i++)cin>>a[i];
    build(1,1,n);
    long long ans=0;
    for(int i=1;i<n-k;i++)ans=(ans+query(1,i,i+k).first-query(1,i+1,i+k).first+mod)%mod;
    ans+=query(1,n-k,n).first;ans%=mod;
    cout<<ans<<endl;

}
```
