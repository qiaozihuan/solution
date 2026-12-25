可癌随机化。

## 题意

给定一个长度为 $l$ 的字符串 $S_{real}$，该字符串是由一个长度不超过 $l_{max}$ 的字符串 $S_0$ 重复拼接而成，并在不超过 $n$ 个位置上进行了修改。

你需要找到一个字符串 $S_0$，使得由该串重复拼接而来的字符串 $S_{fin}$，在进行至多 $m$ 次修改后可以变成 $S_{real}$，求任意一种方案。

## 思路

我们充分发扬人类智慧，考虑随机化。

假设我们钦定了一个周期 $p$，那么对于 $S_{real}$ 中模 $p$ 同余的下标，它们越一致，这个周期 $p$ 就越优。

我们考虑枚举这个周期 $p$，对于每个 $p$，随机找出几百个同余下标对，判断是否相等，将不等的情况累加一下，最后保留不等情况最少的 $p$ 即可。

最后构造长度为 $p$ 的 $S_0$，我们只需要对于每一位，找出它在整个 $S_{real}$ 中模 $p$ 同余的位置中出现次数最多的字符，输出即可。

## Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int l,lm,n,m,p,ans,mn=1e18;
string s,res;
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>l>>lm>>n>>m>>s;
    for(int p=lm;p>0;p--){ // 枚举周期p
        int sum=0;
        for(int i=1;i<=100;i++){ // 找同余下标对
            int rem=rng()%p,cnt=(l-1-rem)/p+1;
            int x=p*(rng()%cnt)+rem,y=p*(rng()%cnt)+rem;
            sum+=(s[x]!=s[y]);
        }
        if(sum<mn){ // 保留最优
            mn=sum;
            ans=p;
        }
    }
    for(int i=0;i<ans;i++){ // 构造S0
        int cnt[26]={};
        for(int j=i;j<l;j+=ans) cnt[s[j]-'a']++; // 统计同余位置上的字符出现次数
        int mx=0;
        for(int j=0;j<26;j++) if(cnt[j]>cnt[mx]) mx=j; // 找到出现次数最多的字符
        res+=(char)(mx+'a');
    }
    cout<<ans<<"\n"<<res;
    return 0;
}
```
