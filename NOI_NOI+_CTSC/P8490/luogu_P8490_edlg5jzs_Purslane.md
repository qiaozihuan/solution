# Solution

~~小萌新竟然会 IOI 紫题，太感动了。 TAT~~

考虑最优结构调整。发现每一列的大坝要么填满，要么恰好在一条鲶鱼的下面。因此有用的状态很少。

假设第 $i$ 列大坝的高度为 $h_i$，我们发现 $h_{i-1} > h_i < h_{i+1}$ 的时候，第 $i$ 列的鲶鱼会被抓住两次。

不过你可以钦定每一列的鲶鱼只会被其左边或者右边的大坝抓住。容易发现最优解一定不会被你漏掉。

设 $dp_{i,j,0/1}$ 表示，第 $i$ 列大坝的高度为 $j$，且第 $i$ 列鲶鱼是否已经被抓住。

转移时枚举两列大坝的相对高度，使用前缀和优化即可。

总的复杂度为 $O((n+m) \log n)$。

这是萌新的第 $695$ 篇题解，喜欢的就点个赞吧。 /kel

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10;
int n,m;
vector<pair<int,int>> fish[MAXN];
vector<pair<int,ll>> dp[MAXN][2];
inline void trans(int i) {
	vector<int> lid,rid;
	vector<ll> lpre,rpre;
	
	ll tmp=0;
	for(auto pr:fish[i-1]) lid.push_back(pr.first),tmp+=pr.second,lpre.push_back(tmp);	
	tmp=0;
	for(auto pr:fish[i]) rid.push_back(pr.first),tmp+=pr.second,rpre.push_back(tmp);
	
	int pos=0;
	ll mx=-0x3f3f3f3f3f3f3f3f,Mx=mx;
	vector<int> kp=rid;
	
	ll sum=0; int tpos=0;
	for(auto pr:dp[i-1][1]) Mx=max(Mx,pr.second);
	for(auto id:kp) {
		while(pos<dp[i-1][0].size()&&dp[i-1][0][pos].first<=id-1) {
			while(tpos<lid.size()&&lid[tpos]<=dp[i-1][0][pos].first) sum=lpre[tpos],tpos++;
			mx=max(mx,dp[i-1][0][pos].second-sum);
			pos++;
		}
		while(tpos<lid.size()&&lid[tpos]<=id-1) sum=lpre[tpos],tpos++;
		dp[i][0].push_back({id-1,max(Mx,mx+sum)});
	}
	
	reverse(kp.begin(),kp.end());
	map<int,ll> mp;
	ffor(o,0,1) {
		mx=-0x3f3f3f3f3f3f3f3f,pos=0;
		pos=(int)dp[i-1][o].size()-1;
		ll sum=rpre[rpre.size()]-1;
		int tpos=rpre.size()-1;
		for(auto id:kp) {
			while(pos>=0&&dp[i-1][o][pos].first>=id-1) {
				while(tpos>=0&&rid[tpos]>dp[i-1][o][pos].first) {
					tpos--;
					if(tpos==-1) sum=0;
					else sum=rpre[tpos];
				}
				mx=max(mx,dp[i-1][o][pos].second+sum),pos--;
			}
			while(tpos>=0&&rid[tpos]>id-1) {
				tpos--;
				if(tpos==-1) sum=0;
				else sum=rpre[tpos];
			}
			mp[id-1]=max(mp[id-1],mx-sum);
			dp[i][1].push_back({id-1,mx-sum});
		}
	}
	for(auto pr:mp) dp[i][1].push_back(pr);
	return ;
}
ll max_weights(int N,int M,vector<int> x,vector<int> y,vector<int> w) {
	n=N,m=M;
	ffor(i,0,m-1) fish[x[i]+1].push_back({y[i]+1,w[i]});
	ffor(i,1,n) fish[i].push_back({n+1,0});
	dp[0][0].push_back({0,0});
	ffor(i,1,n) sort(fish[i].begin(),fish[i].end());
	ffor(i,1,n) trans(i);
	ll ans=0;
	for(auto pr:dp[n][0]) ans=max(ans,pr.second);
	for(auto pr:dp[n][1]) ans=max(ans,pr.second);
	return ans;
}
//int main(void) {
//	cout<<max_weights(5, 4, {0, 1, 4, 3}, {2, 1, 4, 3}, {5, 2, 1, 3});	
//}
```
