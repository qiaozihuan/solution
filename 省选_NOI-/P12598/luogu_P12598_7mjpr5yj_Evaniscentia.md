[题目传送门](https://www.luogu.com.cn/problem/P12598)。


## 思路

考虑离线用莫队维护区间每个数 $x$ 的出现次数 $cnt_x$ 和出现次数为 $i$ 的数有 $typ_i$ 种。

- 对于出现次数 $\ge \sqrt n$ 的数，其种类数不会超过 $\sqrt n$，不妨记录这些数，查询时直接查询这些数的贡献即可。

- 对于出现次数 $\le \sqrt n$ 的数，询问时直接枚举出现次数 $i$，然后记录最大的 $i\times typ_i$。

时间复杂度 $\mathcal O(n\sqrt q+q\sqrt n)$。事实上就是根号分治和莫队的融合。



```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn=3e5+6,N=2e5;
struct ques{
    int l,r,id;
}q[Maxn];

int n,Q,sq;
int a[Maxn];
int ans[Maxn];

int cnt[Maxn],typ[Maxn];
vector<int>lst;

inline void add(int x){
    typ[cnt[a[x]]]--;
    cnt[a[x]]++;
    typ[cnt[a[x]]]++;
}
inline void del(int x){
    typ[cnt[a[x]]]--;
    cnt[a[x]]--;
    typ[cnt[a[x]]]++;
}

int main(){
    scanf("%d%d",&n,&Q); sq=sqrt(n);
    for(int i=1;i<=n;i++) scanf("%d",&a[i]),cnt[a[i]]++;
    for(int i=1;i<=N;i++) if(cnt[i]>sq) lst.emplace_back(i);

    for(int i=1;i<=n;i++) cnt[a[i]]=0;

    for(int i=1;i<=Q;i++){
        scanf("%d%d",&q[i].l,&q[i].r);
        q[i].id=i;
    }
    sort(q+1,q+Q+1,[](ques x,ques y){
        return x.l/sq==y.l/sq?x.r<y.r:x.l<y.l;
    });

    int l=1,r=0;
    for(int i=1;i<=Q;i++){
        while(r<q[i].r) add(++r);
        while(r>q[i].r) del(r--);
        while(l>q[i].l) add(--l);
        while(l<q[i].l) del(l++);

        ll ret=0;
        for(int i=1;i<=sq;i++) ret=max(ret,1ll*i*typ[i]);
        for(auto i:lst) ret=max(ret,1ll*cnt[i]*typ[cnt[i]]);
        ans[q[i].id]=ret;
    }
    for(int i=1;i<=Q;i++) printf("%d\n",ans[i]);

    return 0;
}
```
