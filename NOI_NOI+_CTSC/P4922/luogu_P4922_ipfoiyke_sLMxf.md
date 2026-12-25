题意自己看吧。

由于我只玩崩坏星穹铁道，所以以下燃烧 buff 称作 dot，暂停称作时停。
### hint
> 所有操作都有效吗？

不难发现，只有技能、大招、分支攻击有用。

> 闪避：造成 $70\%atk$ 的伤害，并使 boss 时间暂停 $5s$。

大招可以造成 $120\%atk$ 的伤害的同时暂停 $5s$，闪避没用。

> 爱酱的炸弹：使 boss 获得 $1$ 层 dot，并使 boss 愤怒，移速 $+50\%$。
>
> 律者之力，造成 $80\%atk$ 的伤害，使 boss 的移动速度 $+100\%$。

技能可以造成 $80\%atk$ 的伤害的同时，挂一层 dot，而且没有加速。

> 犹大的誓约：造成 $60\%atk$ 的伤害，如果 boss 有 dot 则减少 $1$ 层，使 boss 时间暂停 $4s$。

你发现大招时停 $5s$，且伤害有 $120\%atk$，而且不会消 dot。

> 奥托之光，造成 $10\%atk$ 的伤害，清除 boss 的 dot，使 boss 时停 $10s$。

看似时停 $10s$ 强度很高，但是时停后由于没有 dot 导致无法造成伤害，时停等同于没有时停。

所以被所有的技能完爆。

不妨定义 $dp_{i,j,k}$ 表示使用了 $i$ 次技能、$j$ 次分支、$k$ 次大招能够造成的最高伤害。方程显然，时间复杂度 $O(n^3)$。
### hint 2
> 三种操作是否存在顺序？

记 $f=0.1atk$，也就是每层 dot 的伤害。

假设前面使用了 $i$ 次技能、$j$ 次分支，不妨比较技能与大招释放先后的不同。

先放技能，
- 技能的伤害为 $i(j+1)f+8f$；
- 大招的伤害为 $(i+1)(j+1+5)f+12f$；
- 总伤害为 $[i(j+1)+(i+1)(j+6)+20]f$。

先放大招：
- 大招的伤害为 $i(j+1+5)f+12f$；
- 技能的伤害为 $i(j+1)f+8f$；
- 总伤害为 $[i(j+1)+i(j+6)+20]f$。

显然先放技能更优。因为先放大招后放大招对技能伤害无关，但是先放技能可以为大招增伤。

同理，先放分支。
### Solution
设 $dp_{i,j}$ 表示放了 $i$ 次技能、$j$ 次分支可造成的最大伤害。

可以从 $dp_{i-1,j}$ 和 $dp_{i,j-1}$ 两处转移。转移方程见代码。

对于每一对 $i,j$，求出此后每次释放大招的伤害（记作 $dps$）。如果 $dp_{i,j}\ge hp$，则在 $i+j$ 的位置即可击败；否则，计算其剩余的血量 $hp-dp_{i,j}$，看需要多久才能消灭。

时空复杂度 $O(n^2)$。注意到 $dp_i$ 只和 $dp_{i-1}$ 有关，滚动数组即可。
### Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e4+5;
int dp[2][N];
signed main()
{
	int n,hp,atk,mxatk=0,pos;
	cin>>n>>hp>>atk;pos=n+1;
	int f=atk/10, // 燃烧
		a=f*8,    // 技能 
		e=f*7;    // 分支攻击 
	for(int I=0;I<=n;I++)
		for(int j=0;I+j<=n;j++)
		{
			int i=I&1,la=i^1;
			if(I) dp[i][j]=max(dp[i][j],dp[la][j]+a+f*(j+1)*(I-1));
			if(j) dp[i][j]=max(dp[i][j],dp[i][j-1]+e+f*j*I);
			int t=n-I-j,dps=f*I*(j+6)+12*f,q=t*dps; // 大招 
			mxatk=max(mxatk,dp[i][j]+q);
			if(dp[i][j]>=hp) pos=min(pos,I+j);
			else if(dp[i][j]+q>=hp) pos=min(pos,I+j+(hp-dp[i][j]+dps-1)/dps);
		}
	if(mxatk>=hp) cout<<pos<<"\nTech Otakus Save The World!";
	else cout<<mxatk<<"\nMiHoYo Was Destroyed!";
	return 0;
}
```
