# P16993 \[NWERC 2018] 倒霉下注 / Jinxed Betting 题解

### 问题

显然让倒霉的 Julia 一场都不赢是最坏的情况。

那么接下来就是分配人数，分配人到输的队伍和赢的队伍。和 Julia 一队即输的队伍。怎么分配可以让总体得分趋势上升最快，导致 Julia 保持领先的比赛场数最少。

### 分析

例如，目前分数最高的下注者数量为 $1$ 时，显然是这个人分配去输的队伍，其他人都分配去赢的队伍；当目前分数最高的下注者数量为 $2$ 时，让两个人都一个队伍，他们队伍就会输掉。即使剩下的人去赢的队伍，也不优，因为最高分不变；一个去输的队伍，剩下的去赢的队伍，将最高分人数对半分时最优。

### 思路

设目前分数最高的下注者数量为 $x$。因为 Julia 会选择其中多数人下注的队伍，所以 $\lfloor x+1 \rfloor$ 人一队，$\lfloor x \rfloor$ 人和剩下的人一队。

然后就会发现，进行 $\log_2 x + 1$ 轮后，最高分增加 $\log_2 x$，其余增加 $\log_2 x + 1$。设最高分与次高分的差值为 $y$，进行 $x \cdot (\log_2 x + 1)$ 轮后，次高分的序列与最高分的序列合并了！

一直进行以上操作直到最高分大于 Julia 的初始分为止。如果进行 $\log_2 x + 1$ 轮后，差一点，还需要的操作次数是 Julia 的初始分与最高值的差。

细节就不多赘述了，推导一下就很明了了。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e5+10;
ll n,p[N],b[N],c[N],cnt,ans,J,s,d,lg[N];
int main() {
	cin>>n;
	for(int i=1;i<=n;i++) cin>>p[i];
	J=p[1];
	sort(p+2,p+n+1,greater<ll>());
	for(int i=2;i<=n;i++) {
		if(i==2||p[i]!=p[i-1]) ++cnt,b[cnt]=0,c[cnt]=p[i];
		b[cnt]++;
	}
	for(int i=2;i<=n;i++) lg[i]=lg[i/2]+1;
	s=b[1],d=c[1];
	int t=1;
	while(d<=J) {
		ll x=0;
		if(t<cnt) x=c[t]-c[t+1];
		else {
			ans+=(J-d)/lg[s]*(lg[s]+1);
			d+=(J-d)/lg[s]*lg[s];
			ans+=J-d;
			d=J;
			break;
		}
		ll ss=(lg[s]+1)*x,z=lg[s]*x;
		if(d+z<=J) ans+=ss,d+=z,t++,s+=b[t];
		else {
			ans+=(J-d)/lg[s]*(lg[s]+1);
			d+=(J-d)/lg[s]*lg[s];
			ans+=J-d;
			d=J;
			break;
		}
	}
	cout<<ans;
	return 0;
}
```

### 时间复杂度

预处理 $O(n)$，排序 $O(n\log n)$，主循环每层至多处理一次，总 $O(n\log n)$。
