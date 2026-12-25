宝宝题。


设 $S$ 中 $0,1,?$ 的个数分别为 $a,b,c,$，满足 $a+b+c=n$。套路的，我们将题目拆成三个暴力再拼起来。

- $c \le \frac n 3$ 时，暴力枚举每个 $?$ 的填法，复杂度 $O(2^c)$。

- $b \le \frac n 3$ 时，套路的，把所有的 $1$ 替换为 $?$，这样只剩 $0$ 和 $?$;可用高维前缀和算出，但会算多。考虑容斥，减掉原来就是是 $1$ 的不合法贡献，复杂度 $O(2^b \times b)$。

- $a \le \frac n 3$ 时，同上。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define popc(x) __builtin_popcount(x)
const int L=21;
int n,Q,a[(1<<L)],ans,f[(1<<L)],g[(1<<L)];
char b[L];
signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>Q;
    for(int i=0;i<(1<<n);i++){
        char c;
        cin>>c;
        f[i]=g[i]=a[i]=c-'0';
    }
    for(int i=0;i<n;i++){
        for(int j=0;j<(1<<n);j++){
            if((j>>i)&1)f[j]+=f[j^(1<<i)];
        }
        for(int j=(1<<n)-1;j>=0;j--){
            if((j>>i)&1)g[j^(1<<i)]+=g[j];
        }
    }
    while(Q--){
        int s0=0,s1=0,s2=0,cnt0=0,cnt1=0,cnt2=0;
        for(int i=0;i<n;i++){
            cin>>b[i];
            if(b[i]=='?')++cnt2,s2|=(1<<(n-i-1));
            else if(b[i]=='1')++cnt1,s1|=(1<<(n-i-1));
            else ++cnt0,s0|=(1<<(n-i-1));
        }
        if(cnt2<=n/3){
            ans=a[s1];
            for(int j=s2;j;j=(j-1)&s2){
                ans+=a[j|s1];
            }
            cout<<ans<<'\n';
        }
        else if(cnt1<=n/3){
            ans=0;
            for(int j=s1;j;j=(j-1)&s1){
                ans+=(((cnt1-popc(j))&1)?-1:1)*f[j|s2];
            }
            ans+=((cnt1&1)?-1:1)*f[s2];
            cout<<ans<<"\n";
        }
        else{
            cnt0=0;
            ans=0;
            for(int j=s0;j;j=(j-1)&s0){
                ans+=(((cnt0-popc(j))&1)?-1:1)*g[j|s1];
            }
            ans+=((cnt0&1)?-1:1)*g[s1];
            cout<<ans<<"\n";
        }
    }
    return 0;
}
```
