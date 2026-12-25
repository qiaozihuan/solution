## 思路

首先我们考虑把一个人的出门与进门拆成两部分。之后按时间来排序。这样相邻的两个时间就会有如下四种情况（设前面的人是 $a$ 后面的人是 $b$）。

- 第一种就是 $a$ 要出门，$b$ 也要出门。此时若想要这一段时间内门是关上的就需要满足 $a$ 的手上要有钥匙。

- 第二种就是 $a$ 要出门，$b$ 要进门。此时若想要这一段时间内门是关上的就需要满足 $a$ 和 $b$ 的手上都要有钥匙。

- 第三种就是 $a$ 要进门，$b$ 要出门。此时若想要这一段时间内门是关上的什么都不需满足，所以答案直接加上就行。

- 第四种就是 $a$ 要进门，$b$ 也要进门。此时若想要这一段时间内门是关上的就需要满足 $b$ 的手上要有钥匙。

我们将 $a$ 或 $b$ 点权加上第一、四种情况的时间，再从 $a$ 连向 $b$ 一条边，边权为第二种情况的时间。之后就得出了一个由若干条链组成的图。求选出 $k$ 个点的子图中最大的点权与边权和。

之后，我们考虑动态规划，设 $dp[i][j][0/1]$ 为当前在 $u$ 点选出 $j$ 个点是否选了 $u$ 点的最优方案。为了方便转移，我们把链接在一起（因为链尾与另一链首没有连边或者说边权为零）。再设 $last$ 为上一个点，$w[u]$ 为 $u$ 的点权，$e[u][v]$ 为边权，则得出转移方程。

$$dp[i][j][0]=\max(dp[last][j][0],dp[last][j][1])$$

$$dp[i][j][1]=\max(dp[last][j-1][0]+w[i],dp[last][j-1][1]+w[i]+e[last][i])$$

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2010;
int n,m,k,cnt,ans,w[N],e[N][N],d[N],idx,st[N],dp[N][N][2],nxt[N];
struct node{
	int s,t;
}p[N];
struct ke{
	int pos,op,id;
}key[2*N];
bool cmp(ke a,ke b){
	return a.pos<b.pos;
}
signed main(){
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++){
		cin>>p[i].s>>p[i].t;
		key[++cnt]={p[i].s,0,i};
		key[++cnt]={p[i].t,1,i};
	}
	sort(key+1,key+1+cnt,cmp);
	ans+=key[1].pos;
	ans+=m-key[cnt].pos;
	for(int i=1;i<cnt;i++){
		int j=i+1;
		int u=key[i].id,v=key[j].id;
		int dis=key[j].pos-key[i].pos;
		if(key[i].op==0&&key[j].op==1){
			if(u==v) w[u]+=dis;
			else e[u][v]=dis,d[v]++,nxt[u]=v;
		}
		if(key[i].op==0&&key[j].op==0){
			w[u]+=dis;
		}
		if(key[i].op==1&&key[j].op==0){
			ans+=dis;
		}
		if(key[i].op==1&&key[j].op==1){
			w[v]+=dis;
		}
	}
	for(int i=1;i<=n;i++){
		if(d[i]==0){
			st[++idx]=i;
		}
	}
	int last=0;
	dp[0][0][0]=ans;
	for(int i=1;i<=idx;i++){
		for(int now=st[i];now;now=nxt[now]){
			for(int j=0;j<=k;j++){
				dp[now][j][0]=max(dp[last][j][1],dp[last][j][0]);
				if(j) dp[now][j][1]=max(dp[last][j-1][1]+w[now]+e[last][now],dp[last][j-1][0]+w[now]);
			}
			last=now;
		}
	}
	cout<<max(dp[last][k][1],dp[last][k][0]);
	return 0;
}
```

~~原谅我不要脸的求一个赞~~
