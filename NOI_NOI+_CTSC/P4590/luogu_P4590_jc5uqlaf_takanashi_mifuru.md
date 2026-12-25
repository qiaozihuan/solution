考虑 dp 套 dp。

首先考虑把他写成一个没有脑子的 dp，设 $dp_{i,j}$ 表示兑奖串的前 $i$ 个字符与小豆收集的奖章串的前 $j$ 个字符的 LCS 的长度。

这里我们假设兑奖串为 $A$，小豆的奖章串为 $B$。

转移方程也很明显 $dp_{i,j}=\max(dp_{i,j-1},dp_{i-1,j},dp_{i-1,j-1}+[A_i=B_j])$

然后我们考虑怎么求方案数，如果我们只需要这个的话那么我们可以尝试将第一维滚掉然后，然后你发现这个东西变得奇小无比，同时你发现他单调不降的同时，相比前面那个至多增加 $1$，然后你考虑我们把他的差分数组当作状态，然后现在就变成要求 $f_{i,S}$ 表示当前推到第 $i$ 位，然后 $dp$ 数组状态为 $S$ 时的匹配方案数。

你发现这个东西是很容易推的，因为我现在确定了前 $i-1$ 位之后只需要确定一下第 $i$ 位，然后你再遍历一遍状态就可以实时更新下一步的状态。

看上去很对，实际上出现了一个极大的问题就是我们没有保证他不出现 NOI 这个子串，那我们怎么处理让 NOI 这个子串不出现呢，你记第 $3$ 维表示目前末尾连续出现了 NOI 的第几个前缀，然后对着这个转移就行了。

时间复杂度忽略常数是 $O(nk2^k)$ 的，同时有一个强力剪枝，就是如果一个状态为 $0$ 就不更新，最后时间复杂度应该是 $O($ 能过 $)$ 这样子。

时间可以剪枝卡，空间不能，所以还要滚动数组维护一下 dp 数组。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,k;
int f[3][1<<15];
int dp[3][1<<15];
string T;
int LCS[20];
int ans[20];
int getState(char c,int S){
   for(int i=0;i<k;i++){
      LCS[i+1]=LCS[i]+((S>>i)&1);
   }
   int pre=0;
   for(int i=0;i<k;i++){
      int tmp=pre+(c==T[i]);
      pre=LCS[i+1];
      LCS[i+1]=max(LCS[i+1],max(tmp,LCS[i]));
   }
   int P=0;
   for(int i=k;i>=1;i--){
      P=P<<1;
      P=P|(LCS[i]-LCS[i-1]);
   }
   return P;
}
const int P=1000000007;
void del(int &x){
   if(x>P)x-=P;
}
void solve(int cnt,int S){
   if(!f[cnt][S])return;
   if(cnt==0){
      (dp[1][getState('N',S)]+=f[cnt][S])%=P;
      (dp[0][getState('O',S)]+=f[cnt][S])%=P;
      (dp[0][getState('I',S)]+=f[cnt][S])%=P;
   }
   else if(cnt==1){
      (dp[1][getState('N',S)]+=f[cnt][S])%=P;
      (dp[2][getState('O',S)]+=f[cnt][S])%=P;
      (dp[0][getState('I',S)]+=f[cnt][S])%=P;
   }
   else{
      (dp[1][getState('N',S)]+=f[cnt][S])%=P;
      (dp[0][getState('O',S)]+=f[cnt][S])%=P;
   }
}
signed main(){
   scanf("%lld%lld",&n,&k);
   cin>>T;
   dp[0][0]=1;
   for(int i=1;i<=n;i++){
      for(int cnt=0;cnt<3;cnt++){
         for(int S=0;S<(1<<k);S++){
            f[cnt][S]=dp[cnt][S];
            dp[cnt][S]=0;
         }
      }
      for(int cnt=0;cnt<3;cnt++){
         for(int S=0;S<(1<<k);S++){
            solve(cnt,S);
         }
      }
   }
   for(int cnt=0;cnt<3;cnt++){
      for(int S=0;S<(1<<k);S++){
         int len=0;
         int P=S;
         while(P){
            len+=(P&1);
            P>>=1;
         }
         ans[len]+=dp[cnt][S];
         del(ans[len]);
      }
   }
   for(int i=0;i<=k;i++){
      printf("%lld\n",ans[i]);
   }
   return 0;
}
```
