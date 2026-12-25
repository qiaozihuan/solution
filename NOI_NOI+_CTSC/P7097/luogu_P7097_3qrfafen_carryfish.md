# 题意：

有两个大神，他们要玩游戏，游戏内容是双方可以攻击对方，同时双方有一个计数器，谁的计数器小就是谁的回合，但如果等于的话就是扶苏的回合。然后每个人行动后他的计数器会增加。道具可以提高伤害但也会增加计数器。扶苏的任务是最大化伤害差，扶咕咕的任务是最小化伤害差。

# 思路：

这道题思路感觉还是挺难的（特别点名唐诗作者搓了一个小时），然后很容易看出博弈论，一般来说博弈论有几种方法：dp，图论建模，和想出固定的最优行动方式。

显然这道题没法用第三种做，那就是第一种或第二种。第二种我不知道有没有，所以我用的第一种。

首先，我们发现，这些道具是个很碍眼的东西，所以我们要想办法把它处理掉。

显然，道具的作用就是增加 d 值并获得增伤，那么我们就用 $f_i$ 表示如果一回合内用的道具产生的总 d 值是 i 的话，我们可以得到的最大增伤。

像这种对抗博弈，我们要把两人的 dp 数组分开来。

设 $dp_{i,j}$ 表示第 $i$ 个回合 $d$ 值相差为 $j$ 时的最大伤害差，那么答案就应该是 $dp_{n,da-db}$。

这里我们既要区分两人，又要方便，那我们就把 $0 \sim 100$ 的 $j$ 值作为扶苏 $d$ 值低的时候低多少的值，那我们就把 $0 \sim 100$ 的 $j$ 值作为扶咕咕 $d$ 值低的时候低多少的值，但此时扶咕咕低的值是 $j-100$。

然后就是状态转移，到这一步应该比较容易了，对于扶苏，有 $dp_{i,j}=\max(dp_{i,j},dp_{dc,q}+f_{q-j} \times xa)$，对于扶咕咕，有 $dp_{i,j}=\min(dp_{i,j},dp_{dc,q}−f_{j-q} \times xb)$。

那么就开始写代码吧。

# AC code:
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e3+10,M=1e5+10,INF=0x3f3f3f3f3f3f3f3f;
int n,m,w,xa,xb,da,db;
int f[501],dp[N][501];
struct stu{
	int k,p;
}a[M];
signed main(){
	int T;cin>>T;
	cin>>n>>m>>w;
	for(int i=1;i<=m;++i){
		cin>>a[i].k;
	}
	for(int i=1;i<=m;++i){
		cin>>a[i].p;
	}
	cin>>xa>>xb>>da>>db;
	for(int i=0;i<=500;++i){
		f[i]=-INF/100;
	}
	f[w]=100000;
	xa/=100000;
	xb/=100000;
	for(int i=1;i<=m;++i){
		for(int j=200;j>=max(a[i].p,w);--j){
			if(f[j-a[i].p]!=-INF/100)f[j]=max(f[j],f[j-a[i].p]+a[i].k);
		}
	}
	for(int i=1;i<=n;++i){
		int dc=i-1;
		for(int j=0;j<=100;++j){
			dp[i][j]=-INF;
			for(int k=w;j+k<=200;++k){
				if(f[k]==-INF/100)continue;
				dp[i][j]=max(dp[i][j],dp[i-1][j+k]+f[k]*xa);
			}
		}
		for(int j=101;j<=200;++j){
			dp[i][j]=INF;
			for(int k=w;j-k>=0;++k){
				if(f[k]==-INF/100)continue;
				dp[i][j]=min(dp[i][j],dp[i-1][j-k]-f[k]*xb);
			}
		}
	}
	cout<<dp[n][da-db+100]<<endl;
	return 0;
}
```
