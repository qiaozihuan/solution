还是考虑 DP 求 LIS。

由于有一个字典序小的限制，因此考虑从后往前 dp。

同时要第 $k$ 小，因此想到记录方案数。

设 $f_i$ 表示以 $i$ 开始的 LIS 长度，$g_i$ 表示 LIS 的数量。转移是简单的，用一个值域线段树优化一下就可以了。

考虑求出 $g$ 之后怎么求出答案。先将所有点以 $f$ 为第一关键字从大到小、以编号为关键字从小到大排序，则对于当前的一个点 $lst$，他能被转移来的点在排序后的数组中就是一段区间。因此从前往后扫描这个区间。设当前的点为 $j$。若 $lst$ 不能从 $j$ 转移就不管，否则若 $k>g_j$，则 $j$ 会消耗 $k$，将 $k\gets k-g_j$ 之后继续遍历；否则第 $k$ 小就出自 $j$，将 $lst$ 更新之后退出循环继续求。

时间复杂度 $O(n\log n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+5;
int n,k,a[N],u[N],L,R;
vector<int>ans;
struct Node{
    int f,g;
    friend Node operator+(const Node a,const Node b){return a.f>b.f?a:a.f<b.f?b:Node{a.f,min(a.g+b.g,k)};}
}tr[N<<2],dp[N];
void update(int k,int L,int R,int l,int r,Node x){
    if(L>r||R<l) return ;
    if(l<=L&&R<=r){tr[k]=tr[k]+x;return ;}
    int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
    update(ls,L,mid,l,r,x),update(rs,mid+1,R,l,r,x);
}
Node query(int k,int L,int R,int p){
    if(L==R) return tr[k];
    int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
    return tr[k]+(p<=mid?query(ls,L,mid,p):query(rs,mid+1,R,p));
}
int f(int x){return lower_bound(u+1,u+n+1,x)-u;}
void uni(){
    for(int i=1;i<=n;i++) u[i]=a[i];
    sort(u+1,u+n+1);
}
void solve(){
    for(int i=n;i;i--){
        dp[i]=query(1,1,n,f(a[i]));
        dp[i].f++,dp[i].g=max(dp[i].g,1ll);
        update(1,1,n,f(a[i]-R+1),f(a[i]-L)-1,dp[i]);
    }
}
int p[N];
void Gans(){
    for(int i=1;i<=n;i++) p[i]=i;
    sort(p+1,p+n+1,[](int a,int b){return dp[a].f!=dp[b].f?dp[a].f>dp[b].f:a<b;});
    int nw,lst=0;
    for(int i=1;i<=n;i=nw){
        nw=i;
        while(dp[p[nw]].f==dp[p[i]].f) nw++;
        for(int j=i;j<nw;j++){
            if(lst&&(p[j]<lst||a[p[j]]<=L+a[lst]||a[p[j]]>=R+a[lst])) continue ;
            if(dp[p[j]].g>=k){
                ans.push_back(p[j]),lst=p[j];
                break ;
            }
            k-=dp[p[j]].g;
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>k>>L>>R;
    for(int i=1;i<=n;i++) cin>>a[i];
    uni(),solve(),Gans();
    cout<<ans.size()<<'\n';
    for(int i:ans) cout<<i<<' ';
    cout<<'\n';
    return 0;
}/*
*/
```
:::
