# 思路一

我们发现，如果要让两个人共赢，需要先完成他们清单中的非重叠部分，再完成他们清单中的重叠部分。因此，我们可以将他们清单中的非重叠部分做为另一个人的清单。这样，只要完成了他们清单中的非重叠部分，就会让另一个人获胜。

依据这个思路，我们可以构建出 $3$ 个人仅使用 $18$ 个怪兽巢穴的方案，以及其它各种方案。接着可以使用动态规划来解决。然而，这也需要我们自行去找方案，效率十分的低。所以，为了更加优雅地解决这道题，我们有了思路二。

# 思路二

在上一个思路中找出几个方案后，我们不难发现，若我们只使用 $m$ 个怪兽洞穴 $(m>12)$，那么我们选择全部的 $\binom{m}{m-12}$ 个不同的清单就是满足条件的。

> 证明非常简单，由于清单互不相同，任意两份清单的非重叠部分大小至少为 $2$，因此共赢需要在其中进入至少 $14$ 个洞穴。但在任意 $12$ 个洞穴中，总存在某个清单被完全包含，也就无法共赢。

注意到这样的方案限制了我们只能在 $N\ge\binom{m}{m-12}$ 时使用，连样例都过不去，所以我们可以把每个清单 $d$ 等分，每一等份都作为一个整体（要求 $d \mid 12$ 且 $d \mid m$），同样可以依据上面的思路得到 $\binom{m/d}{(m-12)/d}$ 个满足条件的清单。

最后，我们看作背包问题，记录一下当前状态是怎么转移过来的就解决了。

AC代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int dp[55];
int s[55],t[55],g[55]; //储存状态转移信息，分别是每份大小、份数、和得到的清单个数
int n,dep;
int a[13];
void dfs(int id,int m/*份数*/,int d/*每份大小*/,int top/*使用的洞穴数量*/,int last){ //本题最难部分：输出清单
	if(id>m){
		for(int i=1;i<=m;i++){
			for(int j=0;j<d;j++){
				cout<<dep+a[i]*d-d+j<<" "; //dep用于保证每一次都使用的是新的怪兽洞穴
			}
		}cout<<"\n";
		return;
	}for(int i=last+1;i<=top;i++){
		a[id]=i;
		dfs(id+1,m,d,top,i);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	memset(dp,0x3f,sizeof dp);
	dp[0]=0;
	cin>>n;
	for(int i=1;i<=n;i++){
		dp[i]=dp[i-1]+12;
		s[i]=12;
		t[i]=1;
		g[i]=1;
	}
	for(int i=1;i<=6;i++){
		if(12%i)continue;
		int d=12/i;
		int sum=1;
		for(int j=d+1;sum*j/(j-d)<=n;j++){
			sum=sum*j/(j-d);
			for(int l=sum;l<=n;l++){
				if(dp[l-sum]+j*i<dp[l]){
					s[l]=i;
					t[l]=j;
					g[l]=sum;
					dp[l]=dp[l-sum]+j*i;
				}
			}
		}
	}int i=n;
	while(i!=0){
		dfs(1,12/s[i],s[i],t[i],0);
		dep+=t[i]*s[i];
		i-=g[i];
	}return 0;
}
```
