[点击此处食用更佳。](https://www.luogu.com.cn/article/ic11crw0)

## 赛时经历：

赛时很快想到了贪心，但是过了一段时间之后才想到的正确贪心方法。

## 思路：

首先分析优惠券的作用，一张参数为 $c$ 的优惠券购买后，下一次购买的物品价格会变成 $\max(x-c,0)$，也就是相当于最多减免 $c$，实际的减免金额是 $\min(c,x)$。但购买这张优惠券本身需要花费 $b$。所以如果把这张优惠券用在价格为 $x$ 的物品上，带来的收益就是 $\min(c,x)-b$。只有这个收益为正时这张优惠券才值得买。

如果一张优惠券的 $c$ 小于等于 $b$，那么即使它作用于价格很高的物品，减免金额也不会超过 $c$，而成本至少是 $b$，净收益不可能为正。同时，购买它还有一次折扣机会，可能影响可能影响其他更优的券的匹配。因此可以证明，最优方案中一定不会购买 $c$ 小于等于 $b$ 的优惠券，所以我们只保留 $c$ 大于 $b$ 的优惠券。

对于保留下来的优惠券，假设已经选了 $k$ 张，它们会形成若干条链，每张券后面必须跟一个物品，这个物品可以是纪念品，也可以是另一张优惠券。因此所有被使用的券的价格 $b$ 也会成为后面券的作用目标。于是我们可以把纪念品的价格 $a_i$ 和这些被选中的优惠券的价格 $b_i$ 放到一起看，它们是所有可能被减免的价格。

为了最大化总减免，需要把这 $k$ 张优惠券按 $c$ 从小到大排序，同时把上面这些可能被减免的价格从大到小排序，取前 $k$ 个价格，一一对应。第 $t$ 张优惠券的减免金额是 $\min(c_t,price_t)$，因为价格越高，减免金额越接近 $c_t$，但不会超过 $c_t$，总减免减去购买这些券的成本，就是总节省。

具体做法是先算出所有纪念品的原价总和，然后筛选出所有 $c_i$ 大于 $b_i$ 的优惠券，记录他们的 $c$ 和 $b$。设这样的优惠券有 $k$ 张，将纪念品价格和这 $k$ 张优惠券的价格 $b_i$ 合并，从大到小排序，把这 $k$ 张优惠券按 $c$ 从小到大排序。依次枚举前 $k$ 个价格，累加 $\min(c_i,price_i)-b_i$ 作为总节省，最后用纪念品原价总和减去总节省就是答案。

## 复杂度分析：

总时间复杂度：$O((n+m) \log (n+m))$。

## Code：
```cpp
#include<bits/stdc++.h>
#define int long long
#define I_love_ch ios::sync_with_stdio(0)
#define China cin.tie(0)
#define France cout.tie(0)
#define ch_France return 0
using namespace std;
bool cmp(const pair<int,int>& a,const pair<int,int>& b){
	return a.first>b.first;
}
bool cmpp(int a,int b){
	return a>b;
}
int t,n,m,a[1000010],b[1000010],c[1000010];
signed main(){
	I_love_ch;
	China;
	France;
	cin>>t;
	while(t--){
		cin>>n>>m;
		int sum=0;
		for(int i=0;i<n;i++){
			cin>>a[i];
			sum+=a[i];
		}
		for(int i=0;i<m;i++){
			cin>>b[i];
		}
		for(int i=0;i<m;i++){
			cin>>c[i];
		}
		vector<pair<int,int> > v;
		for(int i=0;i<m;i++){
			if(c[i]>b[i]) v.push_back({c[i],b[i]});
		}
		int k=(int)v.size();
		if(k==0){
			cout<<sum<<"\n";
			continue;
		}
		sort(v.begin(),v.end(),cmp);
		vector<int> p;
		p.reserve(n+k);
		for(int i=0;i<n;i++){
			p.push_back(a[i]);
		}
		for(auto& it:v){
			p.push_back(it.second);
		}
		sort(p.begin(),p.end(),cmpp);
		int ans=0;
		for(int i=0;i<k;i++){
			ans+=min(v[i].first,p[i])-v[i].second;
		}
		cout<<sum-ans<<"\n";
	}
	ch_France;
}
```
