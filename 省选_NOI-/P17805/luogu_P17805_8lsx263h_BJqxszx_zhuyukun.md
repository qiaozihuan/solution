考虑状压 DP。但是我们会发现，为了满足 $L$ 的限制的同时覆盖 $R$，需要 $O(4^n)$ 的状态定义，无法通过。

但是题目中有一个关键信息：若 $i>j$，则 $L_i,R_j$ 绝不相连。这意味着，如果我们钦定处理完了 $L_1,L_2,\dots,L_i$，那么 $R_1,R_2,\dots,R_i$ 一定都被覆盖了，无需状压，而 $L{i+1},L_{i+2},\dots,L_n$ 此时都没有被选择，也无需状压。这样我们用状态的低 $i$ 位表示 $L$ 的状态，高 $n-i$ 位表示 $R$ 的状态即可。

所以设 $dp_{i,s}$ 表示，对于前 $i$ 行，状态为 $s$ 的最小代价。因为度数 $D\leq 3$，所以直接暴力转移即可。这一步最多只有 $7$ 次操作。

时间复杂度：$O(Tn2^n)$。

Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll _,n,x,y,d,ans;
char ch;
ll adj[18],m[18],lim[18],dp[19][1<<18],pows[18][4];
void solve(){
    ans=1e18;
    memset(adj,0,sizeof(adj));
    memset(lim,0,sizeof(lim));
    memset(dp,0x3f,sizeof(dp));
    cin>>n;
    for(ll i=0;i<n;i++){
        for(ll j=0;j<n;j++){
            cin>>ch;
            if(ch=='1') adj[i]|=1<<j-i;
        }
    }
    for(ll i=0;i<n;i++){
        for(ll j=0;j<n;j++){
            cin>>ch;
            if(ch=='1') lim[i]|=1<<j;
        }
    }
    for(ll i=0;i<n;i++){
        cin>>m[i];
        pows[i][0]=1,pows[i][1]=m[i],pows[i][2]=m[i]*m[i],pows[i][3]=m[i]*m[i]*m[i];
    }
    dp[0][0]=0;
    for(ll i=0;i<n;i++){
        for(ll s=0;s<1<<n;s++){
            x=s&(1<<i)-1;//left
            y=s>>i;//right
            if(y&1) dp[i+1][(y>>1<<i+1)|x]=min(dp[i][s],dp[i+1][y>>1<<i+1|x]);
            if(x&lim[i]) continue;
            for(ll t=adj[i];t;t=t-1&adj[i]){
                if((y|t)&1^1) continue;
                d=__builtin_popcount(t);
                dp[i+1][(y|t)>>1<<i+1|x|1<<i]=min(dp[i][s]+pows[i][d],dp[i+1][(y|t)>>1<<i+1|x|1<<i]);
            }
        }
    }
    for(ll s=0;s<1<<n;s++) ans=min(dp[n][s],ans);
    if(ans>=1e9) cout<<"-1\n";
    else cout<<ans<<'\n';
    return;
}
int main(){
    cin>>_;
    while(_--) solve();
    return 0;
}
```
