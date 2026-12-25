令 $x_1,x_n$ 分别表示最左和最右的小球位置，$s,g$ 表示起点和终点，分类讨论以下情况：
- $x_1\le s\le g \le x_n$
- $x_1\le s \le x_n \le g$
- $s \le x_1\le g\le x_n$
- $s\le x_1\le x_n\le g$

其中 $s,g$ 可以互换位置，分析最优策略可得：**距离 $g$ 远的球一定先选**。

但我们发现题目输入的格式好像比较难处理，所以将其按照位置排序，存储每个有球的点的位置 $pos$ 和球的个数 $val$，有球的点数 $cnt$，则上述策略可表述为：**未选的球一定是一个连续区间**。

我们考虑用 $dp$ 数组来刻画状态，设 $dp_{l,r,0/1}$ 表示未选球区间为 $[l,r]$ 且当前处于 $0/1$ 位置，$0$ 表示在 $l$，$1$ 表示在 $r$，但是开始位置对于统计答案非常关键，所以我们在加一维 $0/1$ 表示是从 $pos_1$ 开始还是 $pos_cnt$ 开始。

转移比较朴素，枚举左右端点是从哪里走来的即可，令 $wei$ 表示当前状态的速度，转移如下:
$$
dp_{0,l,r,0}\leftarrow dp_{0,l-1,r,0}+wei \times (pos_l-pos_{l-1})~\textcircled{1}\\
dp_{0,l,r,0}\leftarrow dp_{0,l,r+1,1}+wei \times (pos_{r+1}-pos_l)~\textcircled{2}\\
dp_{0,l,r,1}\leftarrow dp_{0,l-1,r,0}+wei \times (pos_r-pos_{l-1})~\textcircled{3}\\
dp_{0,l,r,1}\leftarrow dp_{0,l,r+1,1}+wei \times (pos_{r+1}-pos_r)~\textcircled{4}\\
$$
转移方式为取 $\min$，$dp_{1}$ 的转移完全相同。

解释一下：
1. 从 $l-1$ 走到 $l$
2. 从 $r+1$ 走到 $l$
3. 从 $r$ 走到 $l-1$
4. 从 $r+1$ 走到 $r$

但是这个状态+转移的时间复杂度是 $O(cnt^2)$ 的，由 $t$ 的范围可知 $cnt$ 超过 $1000$ 一定无解，这里别的题解都解释过了，不再详细证明。

$dp$ 数组求出来了，如何统计答案呢？

我们先求出 $g$ 两边的有球点 $p1,p2$，最后取的球一定是他们之中的一个，但无法确定，所以我们枚最早取的有球点和最后取的点，$4$ 种可能，详见代码。

```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
#define int long long
using namespace std;
const int N=5e5+5,C=1005;
int n,l,t[N],cnt,q;
int sum[C],dp[2][C][C][2];
struct ball{
	int val; 
	int pos;
}a[C];
int min(int a,int b,int c,int d){return min(a,min(b,min(c,d)));}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>l;
	for(int i=1;i<=n;i++)	cin>>t[i];
	sort(t+1,t+n+1);
	t[0]=-1;
	for(int i=1;i<=n;i++){
		if(t[i]!=t[i-1])	a[++cnt]={1,t[i]};
		else	a[cnt].val++;
	}
	for(int i=1;i<=cnt;i++)	sum[i]=sum[i-1]+a[i].val;
	cin>>q; 
	if(cnt>=1000){
		while(q--)	cout<<"No\n";
		return 0;
	}
	memset(dp,0x3f,sizeof(dp));
	dp[0][1][cnt][0]=dp[1][1][cnt][1]=0;
  //初始状态，由定义知
	for(int len=cnt-1;len>=1;len--){
		for(int l=1,r=l+len-1;r<=cnt;l++,r++){
			int wei=n-(sum[r]-sum[l-1])+1;
			dp[0][l][r][0]=min(dp[0][l-1][r][0]+wei*(a[l].pos-a[l-1].pos),dp[0][l][r+1][1]+wei*(a[r+1].pos-a[l].pos));
			dp[0][l][r][1]=min(dp[0][l-1][r][0]+wei*(a[r].pos-a[l-1].pos),dp[0][l][r+1][1]+wei*(a[r+1].pos-a[r].pos));
			dp[1][l][r][0]=min(dp[1][l-1][r][0]+wei*(a[l].pos-a[l-1].pos),dp[1][l][r+1][1]+wei*(a[r+1].pos-a[l].pos));
			dp[1][l][r][1]=min(dp[1][l-1][r][0]+wei*(a[r].pos-a[l-1].pos),dp[1][l][r+1][1]+wei*(a[r+1].pos-a[r].pos));
		}
	}
	a[cnt+1].pos=l;
	while(q--){
		int s,g,lim,p1,p2,ans=1e18;
		cin>>s>>g>>lim;
		for(int i=0;i<=cnt;i++){
			if(a[i].pos<=g&&g<=a[i+1].pos){
				p1=i,p2=i+1;
				break;
			}
		}
        //四个式子都分为3部分
        //第一部分：从s跑到最早有球点
        //第二部分：取球
        //第三部分：从最后有球点跑到g
		ans=min(abs(s-a[1].pos)+dp[0][p1][p1][0]+abs(g-a[p1].pos)*(n+1),
				abs(s-a[cnt].pos)+dp[1][p1][p1][0]+abs(g-a[p1].pos)*(n+1),
				abs(s-a[1].pos)+dp[0][p2][p2][0]+abs(g-a[p2].pos)*(n+1),
				abs(s-a[cnt].pos)+dp[1][p2][p2][0]+abs(g-a[p2].pos)*(n+1));
		if(ans+n<=lim)	cout<<"Yes\n";
		else	cout<<"No\n";
	}
	return 0;
}
```
