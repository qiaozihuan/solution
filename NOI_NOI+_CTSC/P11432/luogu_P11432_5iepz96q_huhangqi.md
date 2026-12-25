直接处理并不方便，尝试找一些性质。

首先，我们需要关闭的是一段区间，而无论我们从这个区间左边右边还是中间开始处理，都是在左端点或者右端点结束。

由于关灯不需要时间，那么可以将这些区间简化为只存在左右端点的灯。

那么这样我们只需要处理这些端点的灯就可以了。

继续观察可以发现，只要两个端点的灯还亮着，那么我们只需要在关闭这两个灯时，把中间亮着的灯都关了就好了，所以我们只需要管目前剩余的左右两端的灯。

那么我们就容易想到设置状态 $dp_{l,r,0/1}$ 分别表示最左端的灯的位置和最右端的灯的位置以及自己目前在哪一端。

转移只需要选择去关掉左边还是关掉右边即可。

转移过后还需要看看想关掉的灯是否可以关了，如果不行，那么需要等待到这个时间，直接和关灯时间取较大值即可完成。

具体转移直接看代码即可。

但是这样空间不够，空间不够的 dp 题目最常见的就是滚动数组优化。

这道题目明显可以使用滚动数组优化，直接优化即可。

剩下的内容就是朴素区间 dp 了。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,cnt,dp[2][10005][2],ans;
struct P{
	int x,t;
}a[10005];
bool cmp(P a,P b){
	return a.x<b.x;
}
signed main(){
	cin>>n;
	for(int i=1,l,r,t;i<=n;i++){
		cin>>l>>r>>t;
		a[++cnt]={l,t},a[++cnt]={r,t};
	}
	sort(a+1,a+cnt+1,cmp);
	memset(dp,0x3f,sizeof(dp));
	ans=8e18;
	dp[0][1][0]=max(a[1].x,a[1].t);
	dp[0][1][1]=max(a[cnt].x,a[cnt].t);
	for(int len=cnt-1,id=0;len>=1;len--){
		id^=1;
		memset(dp[id],0x3f,sizeof(dp[id]));
		for(int l=1;l+len-1<=cnt;l++){
			int r=l+len-1;
			if(l>1){
				dp[id][l][0]=min(dp[id][l][0],dp[id^1][l-1][0]+a[l].x-a[l-1].x);
				dp[id][l][1]=min(dp[id][l][1],dp[id^1][l-1][0]+a[r].x-a[l-1].x);
			}
			if(r<cnt){
				dp[id][l][0]=min(dp[id][l][0],dp[id^1][l][1]+a[r+1].x-a[l].x);
				dp[id][l][1]=min(dp[id][l][1],dp[id^1][l][1]+a[r+1].x-a[r].x);
			}
			dp[id][l][0]=max(dp[id][l][0],a[l].t);
			dp[id][l][1]=max(dp[id][l][1],a[r].t);
			if(len==1)ans=min(ans,min(dp[id][l][0],dp[id][l][0]));
		}
	}
	cout<<ans;
	return 0;
}
``````
