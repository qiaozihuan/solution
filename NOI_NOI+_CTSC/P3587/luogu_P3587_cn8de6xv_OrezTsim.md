~~太久没用过异或哈希导致忘记这玩意了是什么鬼。~~

判断一种颜色的珠子在一个区间中全部出现可以使用异或哈希。

即对于一类出现 $c$ 次的珠子，将前 $c-1$ 个珠子随机赋为 $v_1,v_2,\cdots,v_{c-1}$，最后一个珠子赋为 $\text{xor}_{i=1}^{c-1}v_i$。

那么判定一个区间合法的条件就是这个区间异或和为 $0$。

知道这个之后，就可以对于异或前缀和开桶直接计算。

注意如果划分环的方式为 $[1,i],[i+1,n]$ 就会导致重复计算方案。

但是开桶的时候不额外加进去一个 $0$ 表示空前缀，所以没事。

---

设最后有 $p$ 种不同的前缀异或和，每种和的个数为 $c_i$，则第一问答案为 $\sum\limits_{i=1}^p \dfrac{c_i(c_i-1)}{2}$。

第二问答案对于每一种前缀异或和单独二分，查询最接近 $\dfrac{n}{2}$ 的长度即可。

```cpp
#include<bits/stdc++.h>
using ll=long long;
using ull=unsigned long long;
using namespace std;

mt19937_64 rng(time(NULL));
const int N=1e6+10; ll res;
int n,k,to,len,ser=1e9,a[N],id[N]; ull val[N],buc[N];
vector<int>vec[N],pre[N];

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>k,to=n>>1;
    for(int i=1;i<=n;++i) cin>>a[i],vec[a[i]].push_back(i);
    for(int i=1;i<=k;++i) {
        int siz=vec[i].size();
        if(siz==1) continue; ull all=0;
        for(int j=0;j<siz-1;++j) all^=(val[vec[i][j]]=rng());
        val[vec[i].back()]=all;
    }
    for(int i=1;i<=n;++i) val[i]^=val[i-1],buc[i]=val[i];
    sort(buc+1,buc+1+n),len=unique(buc+1,buc+1+n)-buc-1;
    for(int i=1;i<=n;++i) {
        id[i]=lower_bound(buc+1,buc+1+len,val[i])-buc;
        pre[id[i]].emplace_back(i);
    }
    for(int i=1;i<=len;++i) res+=1ll*pre[i].size()*(pre[i].size()-1)/2;
    for(int i=1;i<=len;++i) {
        int siz=pre[i].size();
        if(siz==1) continue;
        for(int j=0;j<siz-1;++j) {
            int pos=pre[i][j],l=j+1,r=siz-1,ret=siz;
            while(l<=r) {
                int mid=(l+r)>>1;
                if(pre[i][mid]-pos>=to) ret=mid,r=mid-1;
                else l=mid+1;
            }
            if(ret<siz) ser=min(ser,abs(n-2*(pre[i][ret]-pos)));
            if(--ret>j) ser=min(ser,abs(n-2*(pre[i][ret]-pos)));
        }
    }
    return cout<<res<<' '<<ser,0;
}
```
