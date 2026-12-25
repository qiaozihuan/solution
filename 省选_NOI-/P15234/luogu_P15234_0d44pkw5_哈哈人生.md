# 题外话
其实我赛场上以为这题是绿，因为切的人很多而且我的思路比较顺。

# 思路
很明显要 dp。考虑设 $dp_{i,0/1/2/3}$ 分别表示填满了前 $i-1$ 列，第 $i$ 列是上下都填了、还是上面没填、或是下面没填、抑或上下都没填的方案数。为什么设状态要考虑第 $i$ 列有空位的情况呢？因为可能填第 $i$ 列要使用砖块 B,C,D,E，有可能要和第 $i+1$ 列一起填。

先考虑暴力转移。直接枚举每一列。分类讨论这一列最初的状况（即一开始被小浣熊填成了什么样）：上下都填了、还是上面没填、或是下面没填、抑或上下都没填。之后在在每一种情况下分别对 $dp_{i,0/1/2/3}$ 进行转移。看似有 $16$ 个转移方程，实则推导一下发现没有那么多。

这样时间复杂度是 $O(n)$ 的，代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1e9+7;
int n,m,a[3][100005],dp[100005][4];//1表示空位在上 
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		a[x][y]=1;
	}
	dp[0][0]=1;
	for(int i=1;i<=n;i++){
		dp[i][0]+=dp[i-1][0];
		if(!a[1][i]&&!a[2][i]){
			dp[i][0]+=dp[i-1][1]+dp[i-1][2]+dp[i-1][3]*2;
			dp[i][1]+=dp[i-1][0]+dp[i-1][3];
			dp[i][2]+=dp[i-1][0]+dp[i-1][3];
			dp[i][3]+=dp[i-1][0];
		}
		else if(!a[1][i]){
			dp[i][0]+=dp[i-1][3];
			dp[i][1]+=dp[i-1][0];
		}
		else if(!a[2][i]){
			dp[i][0]+=dp[i-1][3];
			dp[i][2]+=dp[i-1][0];
		}
		dp[i][0]%=mod,dp[i][1]%=mod,dp[i][2]%=mod,dp[i][3]%=mod;
	}
	cout<<dp[n][0];
	return 0;
}
```

继续思考，观察到除了输入的 $m$ 个 $y_i$ 位置，其它地方都是第一种情况（上下全为空），这时的转移方程是固定的且至于前一列有关，考虑将 $y_i$ 排序，在 $y_i$ 和 $y_{i+1}$ 之间的列的更新使用矩阵加速，除此之外的位置还是暴力转移。

时间复杂度 $O(m\log n)$，代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1e9+7;
int n,m,y[200005],tot=0,a=1,b=0,c=0,d=0;
map<int,int> mp;
vector<int> v[200005];
struct A {
	int a[5][5];
} ans,base;
A operator *(A a,A b) {
	A c;
	for(int i=1; i<=4; i++) {
		for(int j=1; j<=4; j++) {
			c.a[i][j]=0;
		}
	}
	for(int i=1; i<=4; i++) {
		for(int j=1; j<=4; j++) {
			for(int k=1; k<=4; k++) {
				c.a[i][j]+=a.a[i][k]*b.a[k][j]%mod;
				c.a[i][j]%=mod;
			}
		}
	}
	return c;
}
void init() {
	memset(base.a,0,sizeof(base.a));
	memset(ans.a,0,sizeof(ans.a));
	base.a[1][1]=base.a[1][2]=base.a[1][3]=base.a[1][4]=1;
	base.a[2][1]=1;
	base.a[3][1]=1;
	base.a[4][1]=2,base.a[4][2]=base.a[4][3]=1;
	ans.a[1][1]=a,ans.a[1][2]=b,ans.a[1][3]=c,ans.a[1][4]=d;
}
void qpow(int x) {
	while(x>0) {
		if(x&1)ans=ans*base;
		base=base*base;
		x>>=1;
	}
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1; i<=m; i++) {
		int x;
		cin>>x>>y[i];
		if(!mp[y[i]])mp[y[i]]=++tot;
		v[mp[y[i]]].push_back(x);
	}
	sort(y+1,y+m+1);
	m=unique(y+1,y+m+1)-y-1;
	for(int i=1; i<=m; i++) {
		init();
		qpow(y[i]-y[i-1]-1);
		a=ans.a[1][1],b=ans.a[1][2],c=ans.a[1][3],d=ans.a[1][4];
		if(v[mp[y[i]]].size()==2)b=c=d=0;
		else if(v[mp[y[i]]][0]==2) {
			b=a;
			a+=d,a%=mod;
			c=d=0;
		} else {
			c=a;
			a+=d,a%=mod;
			b=d=0;
		} 
	}
	init();
	qpow(n-y[m]);
	a=ans.a[1][1],b=ans.a[1][2],c=ans.a[1][3],d=ans.a[1][4];
	cout<<a;
	return 0;
}
```
