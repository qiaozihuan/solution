离谱。

设 $f(l,r)$ 为 $a_l,\dots,a_r$ 平均数。易知 $f(1,n)$ 一定被包含。

找出操作 $i$ 次后 $f(l_{i,1},r_{i,1})\le mid$ 且最大的 $l_{i,1},r_{i,1}$ 及 $mid< f(l_{i,2},r_{i,2})$ 且最小的 $l_{i,2},r_{i,2}$。**则题目等价于：选定 $c_i\in\{f(l_{i,1},r_{i,1}),f(l_{i,2},r_{i,2})\}$，最小化 $\max c_i-\min c_i$。**

如何证明这一定能取到？设 $[p,q]=[l_{i,1},r_{i,1}+1]=[l_{i,2}-1,r_{i,2}]$，则 $[p+1,q-1]\in\{[l_{i+1,1},r_{i+1,1}],[l_{i+1,2},r_{i+1,2}]\}$。不妨设 $[p+1,q-1]=[l_{i+1,1},r_{i+1,1}]$，则 $[l_{i+1,2},r_{i+1,2}]=[p+2,q]$。

其余几种都是合法的，考虑 $[p,q-1]$ 移到 $[p+2,q]$ 的决策，注意到此时调整为 $[p+1,q-1]$ 一定不劣（$f(p+1,q-1)\in[f(p,q-1),f(1,n)]$），因此无需考虑。

同时不难发现其余决策一定不优于上述决策，证毕。

于是排序后扫 $\min c_i$ 并维护 $\max c_i$ 最小值即可，时间复杂度 $O(n\log n)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define repll(i,l,r) for(ll i=(l),qwp=(r);i<=qwp;i++)
#define perll(i,r,l) for(ll i=(r),qwp=(l);i>=qwp;i--)
#define pb push_back
#define ins insert
#define clr clear
#define ers(S,X) (S).erase((S).find((X)))
#define uset unordered_set
#define umap unordered_map
#define mset multiset
#define pct __builtin_popcountll
using namespace std;
namespace ax_by_c{
typedef unsigned long long ull;
typedef long long ll;
typedef long double db;
typedef pair<db,int> P;
constexpr db dbinf=2e9;
constexpr int N=2e5+5;
int n,cnt[N];
db a[N],ans=dbinf;
P b[N*2];
db f(int l,int r){return (a[r]-a[l-1])/(db)(r-l+1);}
void slv(int _csid,int _csi){
    scanf("%d",&n);
    rep(i,1,n)scanf("%Lf",&a[i]),a[i]+=a[i-1];
    int l=1,r=n;b[1]={f(l,r),1};
    rep(i,2,n){
        if(f(l+1,r)<=f(1,n))l++;else r--;
        b[i]={f(l,r),i};
    }
    l=1,r=n,b[n+1]={f(l,r),1};
    rep(i,2,n){
        if(f(1,n)<=f(l,r-1))r--;else l++;
        b[n+i]={f(l,r),i};
    }
    sort(b+1,b+n*2+1);
    int p=0,q=1;
    rep(i,1,n)while(!cnt[i])p++,cnt[b[p].second]++;
    ans=min(ans,b[p].first-b[q].first);
    while(p<n*2){
        p++,cnt[b[p].second]++;
        while(cnt[b[q].second]>1)cnt[b[q].second]--,q++;
        ans=min(ans,b[p].first-b[q].first);
    }
    printf("%.10Lf\n",ans);
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=-1;
	// scanf("%d",&csid);
	// scanf("%d",&T);
	// scanf("%d",&csid);
	rep(i,1,T)slv(csid,i);
}
}
int main(){string __name="";if(__name!="")freopen((__name+".in").c_str(),"r",stdin),freopen((__name+".out").c_str(),"w",stdout);ax_by_c::main();return 0;}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=200000000" A.cpp -o A.exe
A.exe
*/
```
:::
