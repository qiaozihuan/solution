### 题目大意
给定一个 $n \times n$ 的石子阵，每次只能将某一个格子内的一个石子移动到同一行或者同一列，求问让每一个格子中都含有一个石头的最小步数。

### 解题思路
非常考验思路的一道题，~~使我的心情越来越不愉悦~~，很明显的网络流，传递石子的过程就相当于是流量的传送，建边的思路非常好想，问题是优化内容。
#### part $1$
暴力网络流，对每一个点向四周建边，然后暴力跑最大流。

优化部分：可以发现，对于一个有石子的格子，把它转移到没有石子的格子，在同一行或者同一列需要花费 $1$ 的次数，否则是 $2$ 的次数，记 $zh$ 为没有石子的个数，$x$ 为花费为 $1$ 的次数，$y$ 为花费为 $2$ 的次数，$ans$ 为最终花费，有以下方程：

$$1\times x+2\times y=ans=2\times zh-1\times x$$

所以，我们只需要求出 $x$ 的值就可以推出最后的答案，那么我们可以看作将有石头的格子想同一行或者同一列中的没有石头的格子连边，再去跑最大流，就可以成功地 [TLE](https://www.luogu.com.cn/record/276000794) 了！
#### part $2$
让我们充分发扬类人智慧，先前超时的原因一定是因为~~建的边太多了~~，达到了 $n^3$ 的级别，所以我们要最小化地减少边的数量，我们可以发现，有连边的两个点一定是在同一行或者同一列上的，所以相当于这个格子先传给了这个**行**或者**列**，在传回到目标格子中，举一个简单的例子，有石头的格子相当于捐款者，其将石头给到了行和列，就像是国家，再由行和列来“精准扶贫”，给这一行和这一列所需要的没有石头的格子连边，就可以将边数压到 $n^2$ 的 [级别](https://www.luogu.com.cn/record/276048732) 了。

### 代码如下

有点压行，~~希望看得懂~~。
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,s,t,ans;
int cur[300005],dl[300005],pd[300005],dp[300005];
struct sbb {
	int a,b,rl;
};//个人变量名爱好
vector<sbb>bian;
vector<int>qu[300005];
void add(int a,int b,int c) {
	bian.push_back({a,b,c});
	bian.push_back({b,a,0});
	int sz=bian.size();
	qu[a].push_back(sz-2);
	qu[b].push_back(sz-1);
	return ;
}
int bfs() {
	for(int i=0; i<=t; i++)pd[i]=0,dp[i]=1e9,cur[i]=0;
	dl[0]=1,dl[1]=s,dp[s]=1;
	int f=0;
	while(f<dl[0]) {
		int wz=dl[++f];
		pd[wz]=0;
		for(auto i:qu[wz]) {
			int nwz=bian[i].b;
			if(dp[nwz]<=dp[wz]+1||bian[i].rl<=0)continue;
			dp[nwz]=dp[wz]+1;
			if(pd[nwz]==0)pd[nwz]=1,dl[++dl[0]]=nwz;
		}
	}
	return (dp[t]!=1e9);
}
int dfs(int wz,int mq) {
	if(wz==t)return mq;
	pd[wz]=1;
	int nans=0;
	for(int &I=cur[wz]; I<qu[wz].size(); I++) {
		int i=qu[wz][I];
		int nwz=bian[i].b;
		if(dp[nwz]!=dp[wz]+1||bian[i].rl<=0||pd[nwz]==1)continue;
		int z=dfs(nwz,min(mq,bian[i].rl));
		bian[i].rl-=z,bian[i^1].rl+=z,nans+=z,mq-=z;
		if(mq==0)break;
	}
	pd[wz]=0;
	return nans;
}
int dn() {
	ans=0;
	while(bfs()==1){
		int l=dfs(s,1e9);
		while(l!=0)ans+=l,l=dfs(s,1e9);
	}
	return ans;
}
int getwz(int i,int j) {
	return (i-1)*n+j;
}
int zh,a[505][505];
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	s=0,t=n*n+n*2+1;
	for(int i=1; i<=n; i++) {
		for(int j=1; j<=n; j++) {
			cin>>a[i][j];
			if(a[i][j]>1)add(s,getwz(i,j),a[i][j]-1),add(getwz(i,j),i+n*n,1e9),add(getwz(i,j),j+n*n+n,1e9);
			else if(a[i][j]==0)add(getwz(i,j),t,1),zh++,add(i+n*n,getwz(i,j),1e9),add(j+n*n+n,getwz(i,j),1e9); 
		}
	}
	cout<<zh*2-dn();
	return 0;
}
```
