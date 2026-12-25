容易想到 dp 状态：$dp_{i,0/1}$ 表示以 $i$ 为结尾，对应的字符为 U/D，选数的最大个数。

初始状态为 $dp_{i,0/1}=1$。

转移状态时，$dp_{i,0}$ 必须从满足 $a_j<a_i$ 且字符串的第 $dp_{j,0/1}$ 位为 U 的 $dp_{j,0/1}$ 转移过来。同理，$dp_{i,1}$ 必须从满足 $a_j>a_i$ 且字符串的第 $dp_{j,0/1}$ 位为 D 的 $dp_{j,0/1}$ 转移过来。

$$dp_{i,0}\leftarrow dp_{j,0/1}+1$$

$$dp_{i,1}\leftarrow dp_{j,0/1}+1$$

这样时间复杂度为 $O(n^2)$，需进行优化。

建两个树状数组，分别存对应的字符为 U 的 $dp$ 数组值在值域上的前缀 $\max$，和对应的字符为 D 的 $dp$ 数组值在值域上的后缀 $\max$。时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define lc(p) ((p)*2)
#define rc(p) ((p)*2+1)
#define mkpr make_pair
#define fir first
#define sec second
using namespace std;
inline LL read() {
	LL x=0;
	bool t=0;
	char ch=getchar();
	while(ch<'0'||ch>'9')t|=(ch=='-'),ch=getchar();
	while(ch>='0'&&ch<='9')x=x*10+(ch^48),ch=getchar();
	return t?-x:x;
}
const int N=300005;
int n,a[N],dp[N][2];
string s;
int ans;
int lowbit(int x) {
	return x&-x;
}
int tr[2][N];
void modify(int id,int x,int v) {
	while(x<=n) {
		tr[id][x]=max(tr[id][x],v);
		x+=lowbit(x);
	}
}
int query(int id,int x) {
	int res=0;
	while(x>0) {
		res=max(res,tr[id][x]);
		x-=lowbit(x);
	}
	return res;
}
int main() {
	cin>>n;
	for(int i=1; i<=n; i++) {
		cin>>a[i];
		dp[i][0]=dp[i][1]=1;
	}
	cin>>s;
	for(int i=1; i<=n; i++) {
		if(s[0]=='U') {
			modify(0,a[i],1);
		} else {
			modify(1,n-a[i]+1,1);
		}
	}
	for(int i=1; i<=n; i++) {
		dp[i][0]=query(0,a[i]-1)+1;
		if(s[dp[i][0]-1]=='U')modify(0,a[i],dp[i][0]);
		if(s[dp[i][0]-1]=='D')modify(1,n-a[i]+1,dp[i][0]);

		dp[i][1]=query(1,n-a[i])+1;
		if(s[dp[i][1]-1]=='U')modify(0,a[i],dp[i][1]);
		if(s[dp[i][1]-1]=='D')modify(1,n-a[i]+1,dp[i][1]);
		ans=max(ans,max(dp[i][0],dp[i][1]));
	}
	cout<<ans-1;
	return 0;
}
```
