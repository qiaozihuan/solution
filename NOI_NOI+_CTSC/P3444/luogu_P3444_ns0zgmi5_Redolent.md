首先一个合法方案一定是把一个方向（横向或纵向）的地耕完，于是我们可以钦定一个方向被用完。

假设横向的地耕完，我们贪心，模拟这个过程，发现不好处理的是左右走不了的时候上下用哪个。于是可以直接钦定上或下最终用了 $k$ 个，再贪心去求另一个方向用的最小次数少即可。两个方向分别做一遍即可得出答案。时间复杂度 $\mathcal O(nm)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N=2e3+3;
int k,n,m,a[N][N],b[N][N];
int calc(int n,int m){
    static int s1[N][N],s2[N][N];
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)s1[i][j]=s1[i][j-1]+b[i][j];
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)s2[i][j]=s2[i-1][j]+b[i][j];
    int ans=1e9;
    for(int i=1;i<=n+1;i++){
        int l=1,r=m,u=1,d=n,sum=0;
        while(l<=r){
            if(s2[d][l]-s2[u-1][l]<=k)l++,sum++;
            else if(s2[d][r]-s2[u-1][r]<=k)r--,sum++;
            else if(s1[u][r]-s1[u][l-1]<=k&&u<i&&u<=d)u++,sum++;
            else if(s1[d][r]-s1[d][l-1]<=k&&u<=d)d--,sum++;
            else{sum=1e9;break;}
        }ans=min(ans,sum);
    }return ans;
}
void solve(){
    cin>>k>>m>>n;
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)cin>>a[i][j];
    int ans=1e9;
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)b[i][j]=a[i][j];
    ans=min(ans,calc(n,m));
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)b[j][i]=a[i][j];
    ans=min(ans,calc(m,n));
    cout<<ans<<'\n';
}
signed main(){
    clock_t _st=clock();
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int t=1;
    while(t--)solve();
    clock_t _ed=clock();
    cerr<<(_ed-_st)*1.0/CLOCKS_PER_SEC<<'\n';
    return 0;
}
```
