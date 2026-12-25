## $\texttt{P8394 [BalticOI 2022] Boarding Passes (Day2)}$

看到 $g$ 很小想到状压，令 $dp_i$ 表示状态是 $i$ 的期望最小值，有：

$$
dp_i=\min_{2^j\in i} dp_{\complement_{i}2^j}+f(j,\complement_{i}2^j)
$$

，$f(j,i)$ 表示将颜色为 $j$ 的所有人插进已经有颜色集合 $i$ 追加的最小期望。答案即是 $dp_{2^g-1}$。

显然 $f(j,i)$ 可以分成两部分，$j$ 自己内部贡献和受到到其它颜色的人造成的贡献。

考虑每一个人的策略，题目要求事先处理好。那么如果它是从左往右，考虑期望线性和上船顺序，那么自己人造成的贡献就是它左边的人数除以二。同时其它人造成的贡献就是固定的位置。

那么你可以发现，从左往右的人使用从左往右上船的策略期望是单增的；从右往左使用从右往左上船的策略的期望也是单增的。换而言之，我们要找到一个分段点，划分使用两种策略的人。

然后这个总期望是单峰的，可以三分。

具体的，记这种颜色 $x$ 有 $L$ 个人 $a_{x,k}$，分段点是 $d$，那么此时期望应该是：

$$
\frac{d\times (d-1)+(L-d)\times(L-d-1)}{4}
$$

$$
+ \sum_{2^j\in \complement_{i}2^x} (\sum_{1\le k\le d} g(j,a_{x,k})+\sum_{d<k\le L} g'(j,a_{x,k}))
$$

，$g(j,x)$ 表示颜色 $j$ 位置比 $x$ 前的个数，可以预处理前缀和处理。$g'(j,x)$ 是比 $x$ 后的，直接用个数减掉 $g(j,x)$ 就能算。

然后预处理每种颜色对每个位置的贡献再求前缀和是 $O(ng)$ 的。然后每个颜色在自己在的子集中会三分一次，也就是 $O(2^{g-1}g^2 \log_{\frac{3}{2}}n)$，听说好像能二分，或者用神秘技巧能三分复杂度变二分，但不管了，瓶颈在 dp 部分。

有个有意思的事情时，你发现整道题唯一的小数部分在对自己贡献时的除以二，所以小数部分如果有的话只会是 `0.5` 的，因此将全部贡献乘二，就不用理小数了。

### AC 代码

挺好码的。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
typedef long long ll;
const int N=1e5+50;
int g,n;
string s;
ll dp[1<<16];
vector<int> seat[20];
ll gx[20][N];
vector<int> in[1<<16];
inline ll cal(int d,int x,int c){
    int len=seat[x].size();
    ll res=(ll)(d*(d-1))/2+(ll)((len-d)*(len-d-1))/2;
    for(auto k:in[c]){
        ll len2=seat[k].size();
        if(d!=0) res+=4*gx[k][seat[x][d-1]];
        res+=2*(len2*(ll)(len-d))-2*gx[k][seat[x][len-1]];
    }
    return res;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>s;
    n=s.size();
    s=" "+s;
    for(int i=1;i<=n;i++){
        seat[s[i]-'A'+1].emplace_back(i);
        g=max(g,(int)s[i]-'A'+1);
    }
    for(int i=1;i<=g;i++){
        int cnt=0;
        for(int j=1;j<=n;j++){
            gx[i][j]=cnt;
            if(s[j]=='A'+i-1) cnt++;
        }
    }
    for(int i=1;i<=g;i++){
        for(int k=1;k<=g;k++){
            int las=0;
            for(auto j:seat[i]){
                gx[k][j]+=gx[k][las];
                las=j;
            }
        }
    }
    memset(dp,0x7f,sizeof dp);
    dp[0]=0;
    for(int zt=1;zt<(1<<g);zt++){
        for(int i=1;i<=g;i++){
            if((zt&(1<<i-1))==0 || seat[i].size()==0) continue;
            else in[zt].emplace_back(i);
        }
    }
    for(int zt=1;zt<(1<<g);zt++){
        bool flag=1;
        for(auto i:in[zt]){
            flag=0;
            int len=seat[i].size();
            int l=0,r=len;
            int C=zt^(1<<i-1);
            while(r-l>2){
                int mid1=(2*l+r)/3,mid2=(l+r*2)/3;
                ll x1=cal(mid1,i,C),x2=cal(mid2,i,C);
                if(x1>x2) l=mid1;
                else r=mid2;
            }
            dp[zt]=min(dp[zt],dp[C]+min(min(cal(l,i,C),cal(r,i,C)),cal(l+r>>1,i,C)));
        }
        if(flag) dp[zt]=0;
    }
    cout<<dp[(1<<g)-1]/2;
    if(dp[(1<<g)-1]&1) cout<<".5";
}
```
