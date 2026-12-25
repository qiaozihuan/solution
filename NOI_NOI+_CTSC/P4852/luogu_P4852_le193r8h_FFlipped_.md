# [P4852 yyf hates choukapai](https://www.luogu.com.cn/problem/P4852)

我一开始设计了一个状态 $dp[i][0/1/2]$：表示抽到第 $i$ 张卡，并且这一张卡的状态是：

0. 包含在前面某张卡的连抽中
1. 单抽
2. 连抽的第一张

但是发现这样子很难去限制不能连续单抽 $d$ 次的限制，并且如果你在 $i$ 连抽，那么后面的 $c-1$ 张牌都不用抽了，这一点也不知道怎么在转移中体现

---

发现其实$n$很小，我们是否可以将连抽了几次放进状态中呢？

我们试一试：

$dp[i][j]$ 表示抽到第 $i$ 张牌，并且这一张牌是第 $j$ 次连抽的开头的最大值

那这就是一个线性 dp 了，转移是 $dp[i][j]= \max (dp[u][j-1]+g(u+c,i-1)+a[i], u∈[i-c-d,i-c]$

- $u$ 是上一个连抽的位置
- $a[i]$ 是这次连抽的价值
- $g(u+c,i-1)$ 是区间 $[u+c,i-1]$ 这些卡牌单抽的价值
- 这个区间内单抽的价值其实就是一段和，我们用前缀和优化一下

至此，转移变成了：$dp[i][j]= \max (dp[u][j-1]+pre[i-1]-pre[u+c-1])+a[i], u∈[i-c-d,i-c]$

把 $pre[i-1]$ 提出来：

$$dp[i][j]= \max (dp[u][j-1]-pre[u+c-1])+a[i]+pre[i-1], u∈[i-c-d,i-c]$$

$u∈[i-c-d,i-c]$ 中：

- $u≤i-c$：因为上一次连抽的长度是 $c$，为了保证两次连抽不重复，所以最晚也得在 $i-c$ 要连抽了
- $u≥i-c-d$：为了保证从 $u$ 到 $i$ 中单抽的次数不能超过 $d$，所以最多的 $i-c-d$，不能再往前了

这样子就变成了一个滑动窗口

需要注意的是初始化，我们第一次连抽的卡牌不能大于 $d+1$，所以对于小于等于 $d+1$ 的 $i$，$dp[i][1]=pre[i]$

还有就是最后输出路径。我的方法比较笨，一个一个往前面找，看从前面哪一个位置转移过来取到最大值

就差不多这样了，附上代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
long long dp[200010][42],n,m,c,d,pre[200010],q[200010],t,h,tot,a[200010],cur,ans;
long long cnt,T[50];
void print(long long n,long long pos,long long target){
	if(n==0) return;
	for(int i=pos;i>=1;i--){
		if(dp[i][n]+pre[pos]-pre[i+c-1]==target){
			T[++cnt]=i;
			print(n-1,i-1,dp[i][n]-a[i]);
			break;
		}
	}
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>c>>d;
	tot=c*n+m;
	for(int i=1;i<=tot;i++){
		cin>>a[i];
		pre[i]=pre[i-1]+a[i];
		for(int j=0;j<=n;j++) dp[i][j]=-1e18;
		if(i<=d+1){
			dp[i][1]=pre[i];
		}
		
	}
	
	for(int j=2;j<=n;j++){
		h=1;
		t=0;
		for(int i=1;i<=tot;i++){
			while(h<=t&&q[h]<i-c-d) h++;
			cur=i-c;
			if(cur>0){
				while(h<=t&&dp[q[t]][j-1]-pre[q[t]+c-1]<=dp[cur][j-1]-pre[cur+c-1]) t--;
				q[++t]=cur;
			}
			
			if(h<=t) dp[i][j]=dp[q[h]][j-1]+pre[i-1]-pre[q[h]+c-1]+a[i];
		}
	}
	
	for(int i=tot-d-c+1;i<=tot-c+1;i++){
		ans=max(ans,dp[i][n]+pre[tot]-pre[i+c-1]);
	}
	cout<<ans<<endl;
	print(n,tot,ans);
	for(int i=cnt;i>=1;i--) cout<<T[i]<<" "; 
    return 0;
}
 ```
