$O(n \log n)$ 的 dp 做法。

考虑二分一个答案 $mid$，然后从前往后考虑所有洒水器，我们希望这个考虑顺序构成了对问题的划分，也就是一个前缀的洒水器负责一个前缀的花盆。

考虑什么时候我们的这个希望可以成立，不难发现当一个洒水器向左边洒水时，如果这个洒水器代表的前缀没有覆盖一个前缀花盆，后面的洒水器也不可能弥补这个洒水器没有覆盖的前面的花盆，故此时覆盖的花盆必然是一个前缀。还有一种情形就是当出现连续两个洒水器向右，紧接着下一个洒水器向左时，第一个向右的洒水器实际上没有发挥任何意义，因此如果我们认为操作是使得一个洒水器向左，使得一个洒水器向右，与使得一个洒水器向右并使得紧接着下一个洒水器向左，将一个前缀的洒水器划分为若干个操作后可以保证覆盖的花盆是一个前缀才有意义，因此可以用 $dp_i$ 记录下这个前缀最长的情形，转移过程可以暴力扩展 dp 值，复杂度是 $O(\sum dp_i - dp_{i-1} + \sum dp_i - dp_{i-2})$，由于 $dp_n$ 至多为 $m$，所以复杂度是 $O((n+m) \log V)$。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 1e5+114;
int dp[maxn];
int s[maxn],f[maxn],n,m;
int lst[maxn];
bool check(int K){
    dp[0]=0;
    for(int i=1;i<=n;i++){
        //向前倒
        int mx=0;
        int u=dp[i-1];
        while(u<m&&f[u+1]>=s[i]-K&&f[u+1]<=s[i]) u++;
        mx=max(mx,u);
        if(mx==u) lst[i]=1;
        //向后倒
        u=dp[i-1];
        while(u<m&&f[u+1]>=s[i]&&f[u+1]<=s[i]+K) u++;
        mx=max(mx,u);
        if(mx==u) lst[i]=2;
        u=dp[i-1];
        if(i>=2&&s[i-1]+K>=s[i]-K){
            u=dp[i-2];
            while(u<m&&f[u+1]>=s[i]-K&&f[u+1]<=s[i-1]+K) u++;
            mx=max(mx,u);
            if(mx==u) lst[i]=3;
        }
        dp[i]=mx;
    }
    return dp[n]==m;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>s[i];
    for(int i=1;i<=m;i++) cin>>f[i];
    int l=-1,r=1e9+114;
    while(l+1<r){
        int mid=(l+r)>>1;
        if(check(mid)==true) r=mid;
        else l=mid;
    }
    if(r==1e9+114){
        cout<<"-1\n";
        return 0;
    }else{
        cout<<r<<"\n";
        check(r);
        vector<char> ans;
        int u=n;
        while(u!=0){
            if(lst[u]==1){
                ans.push_back('L');
                u--;
            }else if(lst[u]==2){
                ans.push_back('R');
                u--;
            }else{
                ans.push_back('L');
                ans.push_back('R');
                u-=2;
            }
        }
        reverse(ans.begin(),ans.end());
        for(char x:ans) cout<<x;
    }
    return 0;
}
```
