# 题目大意：
找到一个排列的最长的子序列，使得相邻两个数的大小满足给定条件最多。

# 做法：
首先，可以很显然的想出一个二维的动态规划，$dp_{i,j}$ 表示以第 $i$ 位结尾且选了 $j$ 个数，这样显然不能通过。考虑变成一维，先思考贪心，到第 $i$ 个位置，肯定是长度越长的越优，因为长度长的下一位可以选的位置是从 $i+1$ 到 $n$，但是长度短的要选到长度长的的长度就需要选几位，等到相同长度时，下一位可以选的就少了，所以肯定是不优的。有了这个贪心，动态规划转移的情况就只剩两种了。用两个树状数组维护大于和小于两种情况即可。

# 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=3e5+5;
int n,a[N],b[N],dp[N];
struct Tree{
	int tree[N];
	int lowbit(int x){
		return x&(-x);
	}
	void add(int x,int y){
		for(int i=x;i<=n;i+=lowbit(i)){
			tree[i]=max(tree[i],y);
		}
	}
	int query(int x){
		int res=0;
		for(int i=x;i>=1;i-=lowbit(i)){
			res=max(res,tree[i]);
		}
		return res;
	}
}t1,t2;
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	string s;
	cin>>s;
	for(int i=1;i<n;i++){
		if(s[i-1]=='U'){
			b[i]=-1;
		}else if(s[i-1]=='D'){
			b[i]=1;
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++){
		dp[i]=max(t1.query(a[i]-1),t2.query(n-a[i]))+1;
		int o=b[dp[i]];
		if(o==-1){
			t1.add(a[i],dp[i]);
		}else if(o==1){
			t2.add(n-a[i]+1,dp[i]);
		}
		ans=max(ans,dp[i]);
	}
	ans--;
	cout<<ans<<"\n";
	return 0;
}
```
