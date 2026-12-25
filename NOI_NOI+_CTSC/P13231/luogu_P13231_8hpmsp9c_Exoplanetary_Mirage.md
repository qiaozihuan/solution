宝宝题，感觉没紫。~~感觉难点在得到绝对值后的确定正负部分。~~

感觉这个出现次数限制很强啊，那么考虑能观察到什么。

注意到 $0$ 是可选可不选的，不会影响子集和，所以 $0$ 的个数为 $\min(\log\operatorname{lowbit}(F_i))$。

注意到现在 $E_i$ 最小的对应的 $F_i$ 为 $1$，即所有负数的和，设最小的 $E_i$ 为 $x$，次小的 $E_i$ 为 $y$，那么绝对值最小的数为 $y-x$，因为 $y$ 绝对是 $x$ 去掉一个负数或加上一个正数的结果。

去掉这个数，考虑得到剩下的数构成的 $E,F$，我们不太好确定这个数是正的还是负的，但是，注意到我们得到数的方式为两个数的相对大小，而得到新的 $E,F$ 的方式类似回退背包，正的和负的得到的新的 $E,F$ 的区别只在于 $E$ 的大小平移了一段，所以我们不妨钦定他是正的，这样我们就得到了所有数的绝对值，设得到的数组为 $a$。

然后呢，注意到我们现在就等价于选若干个数满足和为原 $E$ 中的最小值（设为 $-l$），且字典序最小，于是从大到小贪心，每次如果 $a_i\le l$ 且 $l-a_i$ 可以通过前面若干个数凑出来，那么就让 $a_i$ 取负。否则取正。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lowbit(x) x&-x
#define pii pair<int,int>

const int N=1e4+5;
int n;
pii p[N];
unordered_map<int,int> mp;
set<int> dp[N];
void solve(int testcase){
	cin>>n;
	for(int i=1;i<=n;i++) cin>>p[i].first;
	int rr=LLONG_MAX;
	for(int i=1;i<=n;i++){
		cin>>p[i].second;
		rr=min(rr,lowbit(p[i].second));
	}
	int c0=__lg(rr);
	for(int i=1;i<=n;i++) p[i].second/=rr;
	sort(p+1,p+n+1);
	vector<pii> vec;vector<int> wp;
	for(int i=1;i<=n;i++) vec.push_back(p[i]);
	while(vec.size()>1){
		mp.clear();
		sort(vec.begin(),vec.end());
		for(int i=0;i<vec.size();i++) mp[vec[i].first]=i;
		int w=vec[1].first-vec[0].first;
		wp.push_back(w);
		for(int i=0;i<vec.size();i++){
			if(vec[i].second) vec[mp[vec[i].first+w]].second-=vec[i].second;
		}
		vector<pii> vc;
		for(int i=0;i<vec.size();i++) if(vec[i].second) vc.push_back(vec[i]);
		vec=vc;
	}
	sort(wp.begin(),wp.end());
	int cc=-p[1].first;
	dp[0].clear();
	dp[0].insert(0);
	for(int i=0;i<wp.size();i++){
		dp[i+1]=dp[i];
		for(int j:dp[i]) dp[i+1].insert(j+wp[i]);
	}
	vector<int> res;
	for(int i=(int)wp.size()-1;i>=0;i--){
		if(cc-wp[i]>=0&&dp[i].find(cc-wp[i])!=dp[i].end()) cc-=wp[i],res.push_back(-wp[i]);
		else res.push_back(wp[i]);
	}
	while(c0--) res.push_back(0);
	sort(res.begin(),res.end());
	cout<<"Case #"<<testcase<<": ";
	for(int i:res) cout<<i<<' ';cout<<endl;
}

signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	int T;cin>>T;for(int i=1;i<=T;i++) solve(i);
	return 0;
}
```
