考虑钦定每个点选了哪辆公交车进行贡献。

由于保证公交车不快于火车，存在最优方案使得每辆公交车被某个区间中的点钦定。

令 $s$ 变为其前缀和，$v$ 变为其前缀最小值。对于一个区间 $[l,r]$，最优方案为选择 $[1,l]$ 中 $v$ 最小的点 $p$ 在 $s_l-s_p$ 时刻发车。

则 $[l,r]$ 的点钦定一辆公交车的代价为 $v_l\sum_{i=l}^r(s_i-s_l+t_l-t_i)$，根据上面的分析直接 dp 即可 $O(pn^2k)$。

注意到 $k>n$ 时答案为 $0$，$O(pn^3)$。注意到决策单调性（后面一部分钦定的 $v$ 变优，交叉优于包含），分治优化即可 $O(pn^2\log n)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
namespace c0dE1ng{
typedef long long ll;
constexpr ll llinf=3e18;
constexpr int N=1005;
inline void cmin(ll &x,ll y){x=x<y?x:y;}
int n,q;ll s[N],v[N],t[N],f[N][N],dp[N][N];
void cdq(int i,int l,int r,int l_,int r_){
    if(l>r)return ;int mid=l+r>>1,bp=l_;
    rep(p,l_,min(r_,mid))if(dp[i][mid]>dp[i-1][p-1]+f[p][mid])
    dp[i][mid]=dp[i-1][p-1]+f[p][mid],bp=p;
    cdq(i,l,mid-1,l_,bp),cdq(i,mid+1,r,bp,r_);
}
void slv(){
    rep(i,1,n)cin>>t[i];
    rep(l,1,n){f[l][l]=0;rep(r,l+1,n)f[l][r]=f[l][r-1]+v[l]*(s[r]-s[l]+t[l]-t[r]);}
    rep(i,0,n)rep(j,0,n)dp[i][j]=llinf;dp[0][0]=0;
    rep(i,1,n)cdq(i,1,n,1,n);
    cin>>q;rep(_,1,q){int k;cin>>k;cout<<(k>n?0:dp[k][n])<<' ';}cout<<'\n';
}
void main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n;rep(i,2,n)cin>>s[i],s[i]+=s[i-1];
    v[0]=llinf;rep(i,1,n)cin>>v[i],cmin(v[i],v[i-1]);
    int T;cin>>T;
    while(T--)slv();
}
}
int main(){
    auto _Tbe=TIME;
    c0dE1ng::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tbe<<'\n';
    return 0;
}
/*
g++ -O2 -std=c++14 -static "-Wl,--stack=1024000000" A.cpp -o A.exe & A.exe < A.in > A.out
*/
```
:::
