## 做法

先考虑转成 01 序列，然后如何求解 01 序列需要排序几次？

我们研究序列中 $0$ 的位置。对位置为 $i$ 的数进行操作可以理解成将 $i$ 对 $k$ 进行取模，如果前面已经有模 $k$ 等于 $i\bmod k$ 的数了就令 $i$ 等于下一个模 $k$ 等于 $i\bmod k$ 的数。

先考虑一些特殊情况，例如序列中只有一个 $0$。设其下标为 $i$，那么这个 $0$ 会在 $k=i-1$ 时被放到开头，排序结束。如果有两个 $0$ 呢？设其为 $i,j$，且 $i<j$，假设两个 $0$ 都不在序列开头，那么在 $k=j-1$ 时会将 $a_j$ 放到开头，既然开头已经有数了，那么在 $k=i-1$ 时就不会进行操作。我们发现 $i$ 事实上在 $k=i-2$ 时被放到了第二个位置。

可以找到一些规律，从大到小依次考虑每个数，它会被放到当前没有数的最靠前的位置，且原本越靠前的数被操作的越晚。因此最后一次操作的就是会被操作的数中最小的。

举个例子，假设 $0$ 的位置在 $1,2,3,5,7,10,11$。那么 $11$ 在 $k=7$ 时被放到了 $4$，$10$ 在 $k=4$ 时被放到了 $6$，其它的数没有被操作。

因此假设序列中有 $\text{cnt}$ 个 $0$，发现会被操作的最小的数就是 $0$ 的位置序列当中，值 $> \text{cnt}$ 的最小的数，它被放到的位置就是值 $\leq \text{cnt}$ 的数中最大的没出现的数。因为是排列，所以 $\text{cnt}$ 就是转 01 序列时的阈值 $i$。

对应到原序列上，我们要找的就是对于每个 $i$，$i$ 前面下标最大的大于 $i$ 的数，以及 $i$ 后面下标最小的小于等于 $i$ 的数。扫描线之后树状数组求解即可，时间复杂度 $O(n\log n)$，树状数组常数非常小，最大点也不到 1s。这个也可以做到 $O(n)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define pii pair<ll,ll>
#define fi first
#define se second
#define i128 __int128
#define ALL(x) x.begin(),x.end()
#define popcount(x) __builtin_popcountll(x)
#ifdef LOCAL
#include "debug.h"
#else
#define debug(...) 42
#endif
using namespace std;
const int INF=1e9;
const int N=4000005;
const int MOD1=1e9+7,MOD2=998244353;
const int MOD=MOD1;
int n,a[N];
int b[N];
int pre[N],nxt[N];//pre:下标<=i的数中第一个>i的
struct BIT{
    int tr[N];
    inline int lowbit(int x){
        return x&(-x);
    }
    void modify(int x,int k){
        for(int i=x;i<=n;i+=lowbit(i)){
            tr[i]=max(tr[i],k);
        }
    }
    int query(int x){
        int res=0;
        for(int i=x;i;i-=lowbit(i)){
            res=max(res,tr[i]);
        }
        return res;
    }
}T;
struct BIT2{
    int tr[N];
    inline int lowbit(int x){
        return x&(-x);
    }
    void modify(int x,int k){
        for(int i=x;i<=n;i+=lowbit(i)){
            tr[i]=min(tr[i],k);
        }
    }
    int query(int x){
        int res=INF;
        for(int i=x;i;i-=lowbit(i)){
            res=min(res,tr[i]);
        }
        return res;
    }
}T2;
void solve_(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        T.tr[i]=0;
        T2.tr[i]=INF;
        pre[i]=nxt[i]=0;
    }
    for(int i=1;i<=n;i++){
        T.modify(n-a[i]+1,i);
        pre[i]=T.query(n-i);
    }
    for(int i=n;i>=1;i--){
        nxt[i]=T2.query(i);
        T2.modify(a[i],i);
    }
    int ans=0;
    for(int i=1;i<=n;i++){
        int t1=pre[i],t2=nxt[i];
        if(t1&&t2!=INF){
            ans=max(ans,n-(t2-t1));
        }
    }
    cout<<ans<<"\n";
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int testcase,multitest=1;
    if(multitest)cin>>testcase;
    else testcase=1;
    while(testcase--){
        solve_();
    }
    return 0;
}
```
