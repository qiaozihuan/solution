# 一、前言

这是本蒟蒻第一次抢写 LG 月赛的题解。

本题作为 C 题确实有点难度，而且十分巧妙地用到了 SOS DP（又称高位前缀，子集 DP）难度大约为紫。

视频讲解有些快，本蒟蒻措手不及，故理解后写下本篇题解。

# 二、题意&暴力

题意说有一个数 $x$，希望它变为 $y$，每次可以**与、或** 一个数（操作有代价），问最小代价。

首先我们考虑完成 $k\le 14$ 的部分，容易发现我们可以把这个问题看做最短路，暴力建 $2n\times 2^{k}$ 条边（当然可以不用真建出来）跑 Dij，最坏时间复杂度 $\operatorname{O}(k\times 4^k)$，可以获得 $50$ 分。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define N (1<<16)
int n,k,x,y,a[N+10],b[N+10],c[N+10],d[N+10],dp[N+10],vis[N+10];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int t; cin>>t;
	while (t--){
		cin>>n>>k>>x>>y;
		for (int i=1; i<=n; i++){
			cin>>a[i];
		}
		for (int i=1; i<=n; i++){
			cin>>b[i];
		}
		for (int i=1; i<=n; i++){
			cin>>c[i];
		}
		for (int i=1; i<=n; i++){
			cin>>d[i];
		}
		k=(1<<k); 
		for (int i=0; i<=k; i++) dp[i]=(int)1e18,vis[i]=0;
		dp[x]=0;
		priority_queue <pair<int,int>,vector <pair<int,int>>,greater<pair<int,int>> > q; q.push({0,x});
		while (q.size()){
			int tmp=q.top().second; q.pop();
			if (vis[tmp]) continue; vis[tmp]=1;
			for (int i=1; i<=n; i++){
				if (dp[(tmp&a[i])]>dp[tmp]+c[i]){
					dp[(tmp&a[i])]=dp[tmp]+c[i];
					q.push({dp[(tmp&a[i])],(tmp&a[i])});
				}
				if (dp[(tmp|b[i])]>dp[tmp]+d[i]){
					dp[(tmp|b[i])]=dp[tmp]+d[i];
					q.push({dp[(tmp|b[i])],(tmp|b[i])});
				}
			}
		}
		cout<<(vis[y]?dp[y]:-1)<<"\n";
	}
} 
```

顺带说一句，如果你暴力 $30$，请检查你是否写成了大根堆。

# 三、正解

正解的话，我们观察到 $k\le 16$，这时我们需要优化，通过计算发现我们需要优化至 $\operatorname{O}(k\times 3^k)$，正好是子集枚举的时间复杂度，而且本题与貌似子集有关，所以考虑 SOS DP。

首先做初步转换，我们先把题目中 $a_i,b_i$ 拆位，如果 $a_i$ 的某位是 $0$，则代表无论哪个数与 $a_i$，这个位置一定是 $0$，否则不变。

$b_i$ 也同理，如果 $b_i$ 某个位置是 $1$，则无论那个数或 $b_i$，这个位置一定都是 $1$，否则不变。

那么我们把与、或转化为对于特定位置复制，我们渴望找到一种高效维护赋值的操作。

我们定义当前 $x$ 的每一位有已固定和未固定两种状态，已固定就是不能再赋值了，**而且已固定位置必须符合最终要求（与 $y$ 相等）**。

那么我们贪心地尽可能多的锁定位置，但是可能会出问题，因为可能你还需要改动锁定位置。

比如说 $x=1000,y=0111$，你可以让第 $1,3$ 个数变为 $0$，还可以让第 $2,3$ 和第 $3,4$ 个数变为 $1$，那么若你先让 $x$ 变为了 $1110$，则 $3$ 被固定了，那么实际上可以暂时让 $3$ 变回 $0$ 再变到 $1$。

那么我们可以定义开锁操作，把某个数从锁定变为未锁定，那么发现这个操作可以解决如上问题。

那么我们发现我们要对 $i$ 操作，一定是操作 $i$ 的补集的子集，而对 $i$ 开锁，一定是开 $i$ 的子集，所以均摊时间复杂度为 $\operatorname{O}(k\times 3^k)$。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define N (1<<16)+10
int a[N],b[N],c[N],d[N];
long long OR[N],AND[N],dp[N];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
	int t; cin>>t;
	while (t--){
		int n,k,x,y; cin>>n>>k>>x>>y;
		int L=(1<<k)-1;
		for (int i=0; i<=L; i++) OR[i]=AND[i]=(long long)1e10;
		for (int i=1; i<=n; i++) cin>>a[i];
		for (int i=1; i<=n; i++) cin>>b[i];
		for (int i=1; i<=n; i++) cin>>c[i];
		for (int i=1; i<=n; i++) cin>>d[i];
		for (int i=1; i<=n; i++){
			a[i]=(~a[i])&L;
			AND[a[i]]=min(AND[a[i]],1ll*c[i]);
			OR[b[i]]=min(OR[b[i]],1ll*d[i]);
		}
		for (int i=0; i<=L; i++){
			dp[i]=0;
			for (int j=0; j<k; j++){
				int a=((i&(1<<j))?1:0);
				int u=((x&(1<<j))?1:0);
				int v=((y&(1<<j))?1:0);
				if (a&&(u!=v)) dp[i]=(long long)1e10;
			}
		}
		for (int i=0; i<=L; i++){
			int I=(~i)&L;
			for (int j=I; ;j=((j-1)&I)){
				dp[i]=min(dp[i],dp[i+j]);
				if (!j) break;
			}
			for (int j=I; ;j=((j-1)&I)){
				int val=(j&(~y));
				dp[i+val]=min(dp[i+val],dp[i]+AND[j]);
				val=(j&y);
				dp[i+val]=min(dp[i+val],dp[i]+OR[j]); 
				if (!j) break;
			}
		}
		cout<<(dp[L]==(long long)1e10?-1:dp[L])<<"\n";
	}
} 
```
好像跑得还很快，目前是最优解榜前三。
