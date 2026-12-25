[题目传送门](https://www.luogu.com.cn/problem/P4922)

#### 思路

乍一看 $8$ 种攻击方式，其实就三个有用。

- 闪避不如大招。
- 爱酱的炸弹不如技能。
- 犹大的誓约被大招全方面碾压。
- 奥托之光伤害低，把燃烧状态清除了，但攻击完之后女武神会后退一格，等 $10$ 秒跟没等一样。
- 律者之力不如技能。

然后发现，大招是给一个伤害然后让敌人暂停 $5$ 秒，且会吃燃烧伤害，所以先技能在大招肯定是比先大招在技能伤害高的，分支攻击同理，因为它会让之后 boss 走一个格子都慢一秒，而先用大招就利用不了这个 buff 了，由于无法判断是先放技能最优还是先放分支攻击最优，所以可以直接枚举，然后大招留到最后放，就可以通过该题目了。

**code**

```cpp
#include<bits/stdc++.h>
using namespace std;
unsigned long long n,ans2 = 30000;
unsigned long long a,b,l1,l2,l3,l4,dp[2][30010],ans1;
int main()
{
	scanf("%llu%llu%llu",&n,&a,&b);
	l1 = b / 10 * 8,l2 = b / 10 * 12,l3 = b / 10 * 7;//技能，大招，分支攻击
	for(int i = 0;i <= n;i++)//分支攻击
		for(int j = 0;j + i <= n;j++)//技能
		{
			l4 = l2 + j * (6 + i) * (b / 10);//当前大招伤害
			if(i) dp[i & 1][j] = max(dp[i & 1][j],dp[!(i & 1)][j] + l3 + (b / 10) * i * j);
			if(j) dp[i & 1][j] = max(dp[i & 1][j],dp[i & 1][j - 1] + l1 + (b / 10) * (i + 1) * (j - 1));
			ans1 = max(ans1,dp[i & 1][j] + l4 * (n - i - j));
			if(dp[i & 1][j] >= a) ans2 = min(ans2,1llu * i + j);//能够击杀boss 
			else if(dp[i & 1][j] + l4 * (n - i - j) >= a) ans2 = min(ans2,i + j + (a - dp[i & 1][j] + l4 - 1) / l4);//能够通过放大招击杀boss 
		}
	if(ans2 <= n) printf("%llu\nTech Otakus Save The World!",ans2);
	else printf("%llu\nMiHoYo Was Destroyed!",ans1);
    return 0;
}
```
