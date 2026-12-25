# Solution

首先转为切比雪夫距离，这样两点距离为 $\max\{|x_i-x_j|,|y_i-y_j|\}$。

考虑二分答案，判定有多少对距离小于等于 $mid$，也就相当于两维的距离差都小于等于 $mid$。

直接按照第一维排序，用双指针维护当前 $x$ 合法的数，然后暴力加入 $y$ 合法的数。如果你发现超过了 $k$ 个就停止。

于是你判定一次就是 $O(n \log n)$ 量级的。

二分答案，变为 $O(n \log^2 n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2.5e5+10;
struct Node {int x,y;}t[MAXN];
int n,k,cnt;
vector<int> ans;
multiset<pair<int,int>> st;
int check(int len) {
	ans.clear(),st.clear();
	int pos=1; cnt=0;
	ffor(i,1,n) {
		if(i-1) st.insert({t[i-1].y,i-1});
		while(t[i].x-t[pos].x>len) st.erase({t[pos].y,pos}),pos++;
		auto it=st.lower_bound({t[i].y-len,0});
		while(it!=st.end()&&it->first<=t[i].y+len) {
			cnt++,ans.push_back(max(abs(t[i].y-it->first),abs(t[i].x-t[it->second].x))),it++;
			if(cnt>k) return 0;
		}
	}
	return 1;
}
void bfind(int l,int r) {
	int aans=0;
	while(l<=r) {
		int mid=l+r>>1;
		if(check(mid)) aans=mid,l=mid+1;
		else r=mid-1;
	}
	check(aans);
	ffor(i,1,k-cnt) ans.push_back(aans+1);
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>k;
	ffor(i,1,n) {int x,y; cin>>x>>y,t[i]={x+y,x-y};}
	sort(t+1,t+n+1,[](Node A,Node B) {
		if(A.x!=B.x) return A.x<B.x;
		return A.y<B.y;	
	});
	bfind(1,4000000000);
	sort(ans.begin(),ans.end());
	for(auto v:ans) cout<<v<<'\n';
	return 0;
}
```
