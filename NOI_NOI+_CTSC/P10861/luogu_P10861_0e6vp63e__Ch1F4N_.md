首先存在一个显然的 $O(n^2 k)$ 做法，不妨 $dp_{i,j}$ 表示考虑 $[1,i]$ 划分为 $j$ 段的最小代价，转移就是 $dp_{i,j} = \max(dp_{k,j-1}+w(k+1,i))$，其中 $w(i,j)$ 表示 $[i,j]$ 内异或和为 $d$ 的区间数，由于这是一个矩形内合法点对的形式，满足四边形不等式，故 $dp$ 数组存在决策单调性，考虑分治优化，转移过程用类似莫队的双指针维护 $w$ 的值即可做到 $O(n \times k \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int inf = 1e18;
const int maxn = (1<<20);
int n,k;
int a[maxn];
int pre[maxn];
int Lcnt[maxn],Rcnt[maxn];
int lt,rt;
int w;
int d;
int dp[maxn],g[maxn];
void solve(int l,int r,int L,int R){
    if(l>r) return ;
    int mid=(l+r)>>1;
    int p=L;
    int minv=inf;
    while(lt>L){
        lt--;
        Lcnt[pre[lt-1]]++;
        Rcnt[pre[lt]]++;        
        w+=Rcnt[pre[lt-1]^d];
    }
    while(rt<mid){
        rt++;
        Rcnt[pre[rt]]++;
        Lcnt[pre[rt-1]]++;        
        w+=Lcnt[pre[rt]^d];
    }
    while(lt<L){
        w-=Rcnt[pre[lt-1]^d];
        Lcnt[pre[lt-1]]--;
        Rcnt[pre[lt]]--;
        lt++;
    }    
    while(rt>mid){
        w-=Lcnt[pre[rt]^d];
        Rcnt[pre[rt]]--;
        Lcnt[pre[rt-1]]--;
        rt--;
    }
    for(int i=L;i<=min(mid,R);i++){
        while(lt<i){
            w-=Rcnt[pre[lt-1]^d];
            Lcnt[pre[lt-1]]--;
            Rcnt[pre[lt]]--;
            lt++;
        }
        if(dp[i-1]+w<minv){
            minv=dp[i-1]+w;
            p=i;
        }
    }
    g[mid]=minv;
    solve(l,mid-1,L,p);
    solve(mid+1,r,p,R);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>k>>d;
    for(int i=1;i<=n;i++) cin>>a[i],pre[i]=pre[i-1]^a[i];
    for(int i=1;i<=n;i++) dp[i]=inf;
    for(int i=1;i<=k;i++){
        memset(Lcnt,0,sizeof(Lcnt));
        memset(Rcnt,0,sizeof(Rcnt));
        w=0;
        lt=1,rt=0;
        solve(1,n,1,n);
        for(int j=1;j<=n;j++) dp[j]=g[j]; 
    }
    cout<<dp[n]<<'\n';
    return 0;
}
```
