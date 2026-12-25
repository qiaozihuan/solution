# [P3464](https://www.luogu.com.cn/problem/P3464)     
首先随便高精搞一下转成 $4$ 进制，接下来考虑每一位上如何加减。第 $i$ 位上有两种选择，第一种是从 $0$ 加到当前位的值 $a_i$，第二种是第 $i+1$ 位多加一个 $1$，然后当前位从 $4$ 减到 $a_i$，于是有一个 dp，令 $f_i$ 表示前 $i$ 位，第 $i$ 位从 $0$ 往上加，所需的最小次数，$g_i$ 表示前 $i$ 位，第 $i$ 位从 $4$ 往下减，所需的最小次数。则有转移：    

$$f_i=\min(f_{i-1}+a_i,g_{i-1}+a_i+1)$$
$$g_i=\min(f_{i-1}+4-a_i,g_{i-1}+3-a_i)$$    

最后的答案就是 $\min(f_{len},1+g_{len})$，转移的时候顺便记一下方案数就好了。     

另外提一嘴，ABC231E 和这题几乎一样。    

代码：     

```cpp
#include<bits/stdc++.h>
#define int long long
#define MOD 1000000000
using namespace std;
string s;
int len,a[500003],dp[500003][2],dp2[500003][2],ans,ans2;
signed main(){
	cin>>s;
	for(int i=0;i<s.length();i++){
		for(int j=1;j<=len;j++)a[j]*=10;
		a[1]+=s[i]-'0';
		for(int j=1;j<=3000;j++){
			if(a[j]!=0)len=j;
			a[j+1]+=a[j]/4;
			a[j]%=4;
		}
	}
	dp[1][0]=a[1];
	dp[1][1]=1;
	dp2[1][0]=4-a[1];
	dp2[1][1]=1;
	for(int i=2;i<=len;i++){
		dp[i][0]=min(dp[i-1][0]+a[i],dp2[i-1][0]+a[i]+1);
		if(dp[i][0]==dp[i-1][0]+a[i])dp[i][1]=(dp[i][1]+dp[i-1][1])%MOD;
		if(dp[i][0]==dp2[i-1][0]+a[i]+1)dp[i][1]=(dp[i][1]+dp2[i-1][1])%MOD;
		dp2[i][0]=min(dp[i-1][0]+4-a[i],dp2[i-1][0]+3-a[i]);
		if(dp2[i][0]==dp[i-1][0]+4-a[i])dp2[i][1]=(dp2[i][1]+dp[i-1][1])%MOD;
		if(dp2[i][0]==dp2[i-1][0]+3-a[i])dp2[i][1]=(dp2[i][1]+dp2[i-1][1])%MOD;
	}
	ans=min(dp[len][0],dp2[len][0]+1);
	if(ans==dp[len][0])ans2=(ans2+dp[len][1])%MOD;
	if(ans==dp2[len][0]+1)ans2=(ans2+dp2[len][1])%MOD;
	cout<<ans2;
	return 0;
}
```
