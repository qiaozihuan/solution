题意很清晰了，无需转化。  
称题面中的“你”为 Tobor。

## 思路

首先，看到这个“每 $K$ 秒走一单位”就觉得很奇怪，于是可以让 Tobor 和 Robots 的速度同时乘以 $K$，于是 Tobor 的速度为每秒 $K$ 单位，而 Robots 的速度为每秒 $1$ 单位，最后答案要乘以 $K$。

然后发现 $R$ 很小，于是我们考虑状压。  
由于第一个机器人已经固定，所有机器人的位置均已固定，我们可以逆时针给机器人标号。  
令 $dp_{S,i}$ 表示 Tobor 已经制作了 $S$ 的 Robots，现在在第 $i$ 个激活点，所需的最小时间。  
因为我们可以站着等，最小时间可以顶替掉所有其他时间，所以是对的。时间复杂度为 $O(2^RRN^2)$。

发现这个状态数就全错了。于是考虑发动人类智慧将其压的更小。  
令 $dp_{S,i}$ 表示 Tobor 已经制作了 $S$ 的 Robots，上一个被制作的为第 $i$ 个 Robot，所需的最小时间。  
由于 Tobor 永远跑得过 Robots，所以在最小时间后，Tobor 可以跟着第 $i$ 个 Robot 跑，从而顶替掉其他时间。所以是对的。

考虑如何转移。Tobor 的行为就是先与那个需要被制作的 Robot 碰头然后一直跟着他跑。  
于是发现碰头只有两种情况，即相遇和追及，特别的，$K=1$，此时不可能追及只能相遇。  
处理出碰头的最小时间，这步是 $O(1)$ 的，然后找到下一个激活点即可，这是 $O(\log n)$ 的。  
总时间复杂度为 $O(2^RR^2\log N)$。预计 80pts，但是实际上常数小可以 90pts 吧。

考虑怎样把转移搞成 $O(1)$ 的。预处理。  
发现转移本质上就是 Tobor 从某个激活点出发然后激活某一个 Robot 的过程。而由于那个激活点已经有 Robot 了，其他 Robots 的位置也确定。  
说明只有 $O(NR)$ 的状态数，不必再优化，预处理时间复杂度为 $O(NR\log N)$，DP 优化为 $O(2^RR^2)$。

时间复杂度为 $O(N\log N+NR\log N+2^RR^2)$。  
我的实现太烂了，$O(N\log N+NR\log N+2^RR(R+\log N)$ 的，也能过。

## code

```cpp line-numbers
#include <bits/stdc++.h>
#define ll int
#define db double
// #define mod 1000000007
#define pii pair<ll,ll>
#define vec vector<ll>
using namespace std;

//ll max(ll a,ll b){return (a<b?b:a);}
//ll min(ll a,ll b){return (a>b?b:a);}

// ll ksm(ll a,ll d){
//     if(d==0)return 1;
//     if(d==1)return a;
//     return ksm(a*a%mod,d/2)*((d&1)?a:1)%mod;
// }
ll l,r,n,k,a[100005],dp[1048580][21],ano[100005][21],t1,ans;
vec zy[1048580];
ll x,qaq,awa,dis;
int main() {
    // freopen("robots.in","r",stdin);
    // freopen("robots.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>l>>r>>n>>k;
    for(int i=1;i<=n;i++){
        cin>>a[i];
    }
    sort(a,a+1+n);
    for(int i=0;i<(1<<r);i++){
        for(int j=0,dis;j<r;j++){
            dp[i][j]=2e9+10;        
        }
    }
    dp[1][0]=0;
    for(int i=0;i<(1<<r);i++){
        for(int j=0;j<r;j++){
            if(((i>>j)&1)==0){
                zy[i].push_back(j);
            }
        }
    }
    for(int i=0;i<=n;i++){
        awa=a[i];
        for(int j=0;j<r;j++){
            qaq=(awa+l/r*j);
            x=((awa-qaq+l)%l+k)/(k+1);
            if(k!=1){
                x=min(x,((qaq-awa+l)%l+k-2)/(k-1));
            }
            dis=(qaq+x)%l;
            t1=lower_bound(a,a+1+n,dis)-a;
            if(t1==n+1){
                t1=1;
            }
            ano[i][j]=x+(a[t1]-dis+l)%l;
            // cout<<ano[i][j]<<' ';
        }
        // cout<<'\n';
    }
    for(int i=1;i<(1<<r);i+=2){
        for(int j=0;j<r;j++){
            if(dp[i][j]>2e9)continue;
            awa=(dp[i][j]+l/r*j);
            t1=lower_bound(a,a+1+n,awa)-a;
            if(t1==n+1){
                t1=1;
            }
            for(ll v:zy[i]){
                dp[i|(1<<v)][v]=min(dp[i|(1<<v)][v],(ll)(dp[i][j]+ano[t1][(v+r-j)%r]));
            }
        }
    }
    ans=2e9;
    for(int j=0;j<r;j++){
        ans=min(ans,dp[(1<<r)-1][j]);
    }
    cout<<1ll*ans*k;
    return 0;
}
```
## 题外话
这题被放在 NOIP 模拟赛 T3，是委屈了这题还是委屈了 T3 的位置，我不知道。  
考场上跳过了第一步，直接猛到了 80pts 那一部分，结果使用了 `double` 再加上考场上思维混乱被 WA 成 56pts 了。
