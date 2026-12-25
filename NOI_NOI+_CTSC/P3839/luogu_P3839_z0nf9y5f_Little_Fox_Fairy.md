首先，注意到除了棒棒糖，剩下的最多 $474$ 个。

那么你可以每次二分找到下一个非棒棒糖的位置，总操作次数 $474 \log {n}$，无法通过。

先给这个二分换成分治，如果端点相等就不递归，常数更小。

但问题主要是这个 $\log$ 太大了啊，于是你考虑分块，每 $B$ 个分一块，那么可以做到 $\frac{n}{B} + 474 \log B$ 次。

但这样最坏情况还是差一点，那么你直接把块的顺序随机打乱，期望情况下找到答案时只会处理 $237$ 个非棒棒糖格子，于是复杂度变为 $\frac{n}{B} + 237 \log B$ 可以通过。

代码仅供参考。

```cpp
#include<bits/stdc++.h>
#define pb push_back 
#define eb emplace_back
#define pii pair<int,int>
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
const int N=2e5+10;

int n,m;
pii p[N];
string s;
vector<int> e[N];
void ask(int i) {
	if (~p[i].first and ~p[i].second) return ;
	cout<<"? "<<i<<endl;
	cin>>p[i].first>>p[i].second;
	if (p[i].first==0 and p[i].second==0) {
		cout<<"! "<<i<<endl;
		exit(0);
	}
	return ;
}
void solve(int l,int r) {
	ask(l),ask(r);
	if (p[l]==p[r]) return ;
	if (r-l==1) return ;
	int mid=l+r>>1;
	solve(l,mid),solve(mid,r);
	return ;
}
random_device rd;
mt19937 rnd(20100610);
signed main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	const int B=4095;
	int maxx=0;
	rep(i,0,n-1) p[i]={-1,-1};
	vector<pii> vec;
	rep(l,0,n-1) {
		int r=min(n-1,l+B-1);
		if (r==n-1) vec.eb(l,r);
		else {
			ask(l),ask(r+1);
			if (p[l].first!=p[r+1].first) vec.eb(l,r);
		}
		l=r;
	}
	shuffle(vec.begin(),vec.end(),rnd);
	for (auto [l,r] : vec) solve(l,r);
	return (0-0);
} 
```
