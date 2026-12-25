考虑对 $a$ 差分，则区间加变成单点加，一个区间是合法的当且仅当除了左端点其他位置的差分值都不为 $0$。因此，设 $p_1,...,p_m$ 为 $0$ 的位置，则满足 $p_{i-1}\le l\le r<p_i$ 的区间 $[l,r]$ 是合法的（特别地，$p_0=1,p_{m+1}=n+1$）。

再进一步，设 $k_i=p_{i+1}-p_i$，则 $k_i$ 对于 $b_j(j\le p_i)$ 的贡献就是 $k_i-j+1$。对于每个 $k_i$，它相当于对 $[1,k_i]$ 加上了一个首项为 $k_i$，公差为 $-1$ 的等差数列。将 $k$ 去重并从小到大排列，则 $k_i$ 将 $b$ 分成了若干段等差数列。显然段数是 $\sqrt n$ 级别的，而 $p,k$ 可以用 set 维护，所以我们只需要快速处理出每一段的答案就可以了。

接下来就是最精妙的部分了：对于公差 $d\le\sqrt n$ 的部分，我们可以处理出来首项为 $i$ 的等差数列 $i,i-d,...$ 的异或和，查询差分一下。对于 $d>\sqrt n$ 的部分，可以发现 $b_i$ 最大是 $n$，因此只会有 $\sqrt n$ 个这样的项。

时空复杂度都是 $O(n\sqrt n)$，（认为 $n,q$ 同阶）如果 T 了可以适当缩小阈值或用 C++23 提交（但是数据也太水了点，阈值取 $2$ 都能过）。
:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,B=250;
int n,q,f[N][B],a[N],cnt[N];
set<int>pos;
set<int,greater<int>>seg;
void insert(int x){if(!cnt[x])seg.insert(x);cnt[x]++;}
void erase(int x){cnt[x]--;if(!cnt[x])seg.erase(x);}
void update(int x,int k){
    if(!a[x]){
        auto l=pos.lower_bound(x),r=l;
        l--,r++;
        int L=x-*l,R=*r-x;
        erase(L),erase(R),insert(L+R);
        pos.erase(x);
    }
    a[x]+=k;
    if(!a[x]){
        auto l=pos.lower_bound(x),r=l;
        l--;
        int L=x-*l,R=*r-x;
        insert(L),insert(R),erase(L+R);
        pos.insert(x);
    }
}
int id[N],tot;
int query(){
    int d=0,ans=0,s=0;
    tot=0;
    for(int i:seg) id[++tot]=i;
    id[tot+1]=0;
    int nw=1;
    for(int i:seg){
        d+=cnt[i];
        int num=i-id[++nw];
        if(d<B) ans^=f[s+d*num][d]^f[s][d];
        else for(int j=1;j<=num;j++) ans^=s+j*d;
        s+=d*num;
    }
    return ans;
}
void init(){
    cin>>n>>q;
    int lst=0;
    for(int i=1;i<=n;i++) cin>>a[i],a[i]-=lst,lst+=a[i];
    pos.insert(1);
    for(int i=1;i<=n+1;i++)
        if(!a[i])
            insert(i-*pos.rbegin()),pos.insert(i);
    for(int d=1;d<B;d++){
        for(int i=1;i<=d;i++) f[i][d]=i;
        for(int i=d+1;i<=n;i++) f[i][d]=i^f[i-d][d];
    }
}
void solve(){
    cout<<query()<<'\n';
    while(q--){
        int l,r,k;cin>>l>>r>>k;
        if(l!=1) update(l,k);
        if(r+1!=n+1) update(r+1,-k);
        cout<<query()<<'\n';
    }
}
signed main(){
    // freopen("1.in","r",stdin);
    // freopen("1.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    init();
    solve();
    return 0;
}/*
*/
```
:::
