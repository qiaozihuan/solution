常规 wqs 二分题。

首先先注意到第 $i$ 棵树左边的枝干只会被第 $i-1$ 棵树影响，右边同理。所以我们考虑处理固定第 $i$ 棵树时能够接住第 $i-1$ 或 $i+1$ 棵树上雪的数量，设为 $g_{i,0/1}$。

以 $g_{i,0}$ 的求法为例。考虑第 $i-1$ 棵树每条枝干的贡献，能够接住的一定是第 $i$ 棵树高度小于它的所有枝干（这里有个隐含条件是方向向左，但是无所谓）。只需要记录第 $i$ 棵合法枝干能往左延伸的最长距离，用双指针维护，本质上是一个简单求交问题。

处理完之后转折到动态规划是非常自然的，因为只有相邻的两棵树会产生贡献，天然满足无后效性和最优子结构。

状态考虑 $dp_{i,j,0/1}$ 表示顺序处理到第 $i$ 棵树，一共固定了 $j$ 棵树然后第 $i$ 棵树是否被固定能得到的最优状态。

考虑 wqs 基本思想：设定一个惩罚权值 $lim$。将 $j$ 这一维去掉做 $dp$，然后考虑惩罚权值 $lim$ 的效果：随着 $lim$ 的增大最优解中固定树的数量递减的（这个结论你可以通过打表观察或者证明）。

把 $j$ 压缩成 dp 结果的第二关键字，转移比较简单（普及组难度）：

- $dp_{i,0}= \max (dp_{i-1,0},dp_{i-1,1}+g_{i-1,1})$。

- $dp_{i,1} = \max (dp_{i-1,0}+g_{i,0},dp_{i-1,1})+sum_i - lim$。

这里 $sum_i$ 表示第 $i$ 棵树的所有枝干长度之和（应该都知道要取绝对值吧）。

直接做就是 $O(n \log n)$ 的，这里建议封装状态到结构体然后再定义点运算符。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ll __int128
const int N=1e5+5,inf=1e18;
struct Point{
	int h,l;
};
int n,K,a[N],sum,clen[N],g[N][2],col[N];
vector <Point> h[N];
bool cmp(Point x,Point y){
	return x.h<y.h;
}
struct State{
	int cnt,val;
	bool operator<(const State &x)const{
		if(x.val==val)return cnt>x.cnt;
		return val<x.val;
	}
	State operator+(const int &x)const{
		return (State){cnt,val+x};
	}
}dp[N][2];
bool check(int lim){
	dp[0][0]=(State){0,0};dp[0][1]=(State){inf,-inf};
	for(int i = 1;i <= n;i++){
		dp[i][0]=max(dp[i-1][0],dp[i-1][1]+g[i-1][1]);
		dp[i][1]=max(dp[i-1][0]+g[i][0]+col[i],dp[i-1][1]+col[i])+(-lim);dp[i][1].cnt++;
	}State ans=max(dp[n][0],dp[n][1]);
	return ans.cnt<=K;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n >> K;
	for(int i = 1;i <= n;i++)cin >> a[i];
	for(int i = 1;i <= n;i++)cin >> clen[i];
	for(int i = 1;i <= n;i++){
		for(int j = 1,x;j <= clen[i];j++)cin >> x,h[i].push_back((Point){x});
		for(int j = 1,x;j <= clen[i];j++)cin >> x,h[i][j-1].l=x,sum+=abs(x),col[i]+=abs(x);
		sort(h[i].begin(),h[i].end(),cmp);
	}
	for(int i = 1;i <= n;i++){
		if(i>1){//i-1落到i 
			int l = 0,minn = inf;
			for(int j = 0;j < h[i-1].size();j++){
				while(l<h[i].size()&&h[i][l].h<h[i-1][j].h)minn=min(minn,a[i]+h[i][l].l),l++;
				int l1 = minn,r1 = h[i-1][j].l+a[i-1];
				if(l1<=r1)g[i][0]+=r1-l1+1;
			}
		}
		if(i<n){
			int l = 0,maxn = -inf;
			for(int j = 0;j < h[i+1].size();j++){
				while(l<h[i].size()&&h[i][l].h<h[i+1][j].h)maxn=max(maxn,a[i]+h[i][l].l),l++;
				int r1 = maxn,l1 = h[i+1][j].l+a[i+1];
				if(l1<=r1)g[i][1]+=r1-l1+1;
			}
		}
	}
	int l = 0,r = 1e12,ansid = 0;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)){
			ansid=mid;
			r=mid-1;
		}else l=mid+1;
	}check(7);State ans=max(dp[n][0],dp[n][1]);
	cout << ansid << " " << ans.val << " " << ans.cnt  << "\n";
	cout << ans.val+K* ansid;
	return 0;
}
/*
复习wyt二分法ing 
*/
```
