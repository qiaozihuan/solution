## 前言
有趣的部分贪心，适合从部分分入手。
## 思路
1. 暴力 dp

    显然可以设 $dp_{j}$ 为跑 $j$ 圈的最小代价，枚举车轮 $i$ 有转移:
    $$
      dp_{j} = \min(dp_{j},dp_{k}+(k\ne 0)\times t+a_{i}\times (j-k)+b_{i}\times sum_{j-k-1})
    $$
    其中 $sum_{i} = \sum_{j=0}^{i} j^{2}$。
    
    时间复杂度 $O(nm^{2})$，能过 Subtask 1,2。
1. 特殊性质 $t=0$

   此时换胎没有代价，对于同一个轮胎圈数小时的代价一定比圈数大时的代价小，所以可以直接用堆贪心维护。

   时间复杂度 $O(m\log{n})$，能过 Subtask 3。
1. 正解

   发现在 $t>0$ 时不能贪心的原因是因为第一圈的代价要加上一个换胎的 $t$ 代价，这样的话无法保证第二圈的代价比第一圈大。直接用堆维护，可能会优先选择第二圈而没有算上换胎的代价，导致答案偏小。

   考虑分开计算，找到一个 $s$ 使得
   $$
    a_{i}+t \le a_{i}+b_{i}\times (s-1)^{2}
   $$
   即第 $s$ 圈的代价大于等于第 $1$ 圈的代价。这样我们就可以对 $s$ 及 $s$ 以后的圈重新用堆贪心，至于 $s$ 之前的圈可以用 dp 维护。

   当 $s=\sqrt t+1$ 时，因为 $b_{i}\ge 1$，上述条件显然成立。故可以对于每一个轮胎前 $\sqrt t$ 圈 dp，$\sqrt t+1$ 圈开始贪心，最后合并即可。时间复杂度 $O(n^{2}t+m\log{n})$。

1. 细节

   可能有的疑惑：对于一个轮胎可能合并时它对 dp 的贡献并不没有跑满 $1$ 到 $\sqrt t$ 圈，但对贪心部分的答案又有贡献（即跑了 $1$ 到 $p (p<\sqrt t)$ 和 $\sqrt t+1$ 到 $q(q\ge\sqrt t+1)$）。

   但仔细想想发现错解显然不优，所以无需考虑。
## 代码
```
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
using namespace std;
const int INF=5e18+1;
int n,m,t;
struct node{
    int a,b,c;
}a[505];
int sum[25];
int dp[200005];
priority_queue<pii,vector<pii>,greater<pii>>Q;
int res[200005];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>t;
    int _t=(int)ceil(sqrt(t));
    for(int i=1;i<=n;i++)
        cin>>a[i].a>>a[i].b,a[i].c=_t;
    for(int i=1;i<=_t;i++)
        sum[i]=sum[i-1]+i*i;
    //对前根号t圈dp
    for(int i=1;i<=m;i++)
        dp[i]=INF;
    for(int i=1;i<=n;i++)
        for(int j=min(_t*i,m);j>=0;j--)
            for(int k=max(0ll,j-_t);k<=j;k++){
                dp[j]=min(dp[j],dp[k]+(k!=j&&k!=0)*t+a[i].a*(j-k)+a[i].b*sum[j-k-1]);
            }
    //从根号t+1圈开始贪心
    for(int i=1;i<=n;i++)
        Q.push({a[i].a+a[i].b*a[i].c*a[i].c,i}),a[i].c++;
    for(int i=1;i<=m;i++){
        res[i]=res[i-1]+Q.top().first;
        int x=Q.top().second;
        Q.pop();
        Q.push({a[x].a+a[x].b*a[x].c*a[x].c,x}),a[x].c++;
    }
    //合并
    int ans=INF;
    for(int i=0;i<=min(n*_t,m);i++)
        ans=min(ans,dp[i]+res[m-i]);
    cout<<ans<<"\n";
    return 0;
}
