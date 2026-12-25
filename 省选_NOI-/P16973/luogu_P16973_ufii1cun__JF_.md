也是好起来了，做一下自己搬的题。

[Link](https://www.luogu.com.cn/problem/P16973)

先离散化。

首先我们考虑一种不优的划分方式，先从左到右，把相同的且尽可能长的数看做是一个段，譬如序列 $\{1,2,3,3,3,2,2,1,2\}$，看成 $\{1\},\{2\},\{3,3,3\},\{2,2\},\{1\},\{2\}$。

然后段的长度我们是不关心的。我们只关心段的数量，因为压缩了段以后，相邻段的大小关系是不变的。所以 $\{3,3,3\}$ 看成 $\{3\}$，会好处理一些。

然后我们思考怎么去优化这种方式（也就是尽可能的去合并段），因为要不降，所以我们对数值从小到大地看。假定枚举到 $x$，我们默认 $\le x-1$ 的数都已经处理好了。

- 对于 $1$ 而言，显然两个段都是 $\{1\}$。
- 对于 $2$ 而言，我们发现，**我们至多只能合并一次**，因为如果合并多次的话，比如两个 $\{1,2\}$ 必然就不合法了。

也就是在合法的情况下，$\{x\}$ 只能和一个 $\{x-1\}$ 合并，并且合并了以后当前的 $\{x\}$ 必然就不能是有序的序列末尾。（除非 $\{x\}$ 只有一个）

然后考虑 dp，设 $dp_i$ 表示以 $i$ 为末尾，（注意 $i$ 是位置，不是数值），$\le a_i$ 的数均排序完毕的最小划分段数。

答案显然是段数 $-1$，假设我们枚举的数值到 $j$。

显然对于一个位置，我们只有合并/不合并两种情况。

如果数值为 $j$ 只有一个，特殊处理。（合并不合并都是右端点）

- 如果不合并，$dp_i$ 就是 $j-1$ 数的 dp  最小值，加上 $\{j\}$ 的数量。
- 如果合并，需要满足 $a_{i-1}=j-1$（其他的如 $j-2$ 明显都不合法），找到所有能合并的地方的 dp 最小值。（因为如果 $i$ 合并了就不能当右端点了。所以要找其他位置代替。）

然后就做完了。感觉好绕。注意数值为 $1$ 要特殊预处理，因为 $0$ 这个段不存在。不然会很麻烦。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N =1e6+10;
#define int long long
#define DEBUG cout<<"when can get npy"<<endl;
struct node{
	int val,id;
}a[N];
int lst,n,c[N],d[N],tot,dp[N],maxx;
vector<int> G[N];
bool cmp(node a,node b){
	return a.val<b.val;
}
void init(){
	cin>>n;
	for(int i=1;i<=n;i++)	cin>>a[i].val,a[i].id=i;
	sort(a+1,a+n+1,cmp);
	for(int i=1;i<=n;i++){
		if(a[i].val!=a[i-1].val)	tot++;
		c[a[i].id]=tot;
	}
	for(int i=1;i<=n;i++){
		if(c[i]==c[i-1])	continue;
		d[++lst]=c[i]; 
		maxx=max(maxx,c[i]);
	}
//	for(int i=1;i<=lst;i++)	cout<<d[i]<<' ';
//	cout<<endl;
}
void Slove(){
	memset(dp,0x3f,sizeof(dp)); dp[0]=1;
	for(int i=1;i<=lst;i++)	G[d[i]].push_back(i);
	G[0].push_back(0);
	for(int i=0;i<G[1].size();i++)	dp[G[1][i]]=G[1].size();
	
	for(int i=2;i<=maxx;i++){
		if(G[i].size()==1){
			int id=G[i][0];
			if(d[id-1]==d[id]-1) dp[id]=min(dp[id],dp[id-1]);
			for(int j=0;j<G[i-1].size();j++)	dp[id]=min(dp[id],dp[G[i-1][j]]+1);
			continue;
		}
		
		
		// len =1 
		int minn=2e6+10,id=-1,len=G[i].size();
		for(int j=0;j<G[i-1].size();j++)	minn=min(minn,dp[G[i-1][j]]);
		for(int j=0;j<G[i].size();j++)	dp[G[i][j]]=min(dp[G[i][j]],minn+len);
		
		// no pin
		
		
		
		minn=2e6+10;
		for(int j=0;j<G[i].size();j++){
			int now=G[i][j];
			if(d[now-1]==d[now]-1&&minn>dp[now-1]){
				minn=dp[now-1],id=now;
			}		
		}
		
		
		for(int j=0;j<G[i].size();j++){
			
			if(id==-1)	continue;
			int now=G[i][j];
			if(now!=id)	dp[now]=min(dp[now],minn+len-1);
			else{
				int minn1=2e6+10;
				for(int k=0;k<G[i].size();k++){
					int now1=G[i][k];
					if(now!=now1&&d[now1-1]==d[now1]-1&&minn1>dp[now1-1])	minn1=dp[now1-1];		
				}
				if(minn1==2e6+10)	continue;
				dp[now]=min(dp[now],minn1+len-1);
			}
			
			
			
			
		} 
	}
	
	
//	for(int i=1;i<=lst;i++)	cout<<dp[i]<<' ';
//	cout<<endl;
	
	
	int ans=lst;
	for(int i=1;i<=lst;i++)	if(d[i]==maxx)	ans=min(ans,dp[i]);
	cout<<ans-1<<endl;
}
signed main(){
	init();
	Slove();
	return 0;
}

```
