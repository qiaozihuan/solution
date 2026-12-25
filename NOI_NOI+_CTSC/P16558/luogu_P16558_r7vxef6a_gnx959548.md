直接对每个询问暴力处理是 $O(nq)$ 的，显然会TLE，由于 $n$ 较小，且询问的时间有序，所以可以预处理出合法的时间段，每次询问快速处理即可。

考虑对每对行人处理它们什么时候合法，但这样做很难，因为其它行人有可能在它们之间，因此反过来考虑不合法的情况，而每一个合法的间隙都有一个左端点和右端点，因此考虑枚举每个行人或者 $x=0$ 的不动点作为左端点，求出这个左端点能构成合法间隙的时间段，然后再枚举右端点处理出其在左端点右边且不合法的时间段，将其与能构成合法间隙的时间段取交集就是所求的不合法时间段，将不合法的时间段取并集，最终合并得到的时间的集合的补集就是该左端点合法的时间，然后将合法的时间段取并集就是最终的合法时间，由于 $n$ 个左端点各有 $n$ 个右端点，因此这样合法时间集合的区间个数是 $n^2$ 级别的。

最终代码的复杂度为 $O(n^2\log n+q)$，其中 $\log n$ 是处理并集时排序得到的，细节可能较多。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,C,L;
struct car{
	int x,v;
	int l,r;
};
constexpr int inf=1000000000;
void getlr(car&x){
	if (x.v>0)x.l=(-x.x+x.v-1-C)/x.v,x.r=(L-x.x-C)/x.v;
	else if (x.v<0)x.l=(L-x.x+x.v-1-C)/x.v,x.r=(-x.x-C)/x.v;
	else x.l=-1,x.r=inf+1;
	x.l=max(-1ll,x.l),x.r=min(inf+1,x.r);
}
int fd(int x,int y){
	if (x>=0)return x/y;
	return -((-x+y-1)/y);
}
int cd(int x,int y){
	if (x>=0)return (x+y-1)/y;
	return -((-x)/y);
}
pair<int,int> kong={1,0};
pair<int,int> solve1(int x,int v,int l,int r){
	if (v==0){
		if (l<=x&&x<=r)return {0,inf};
		return kong;
	}
	if (v<0)return solve1(-x,-v,-r,-l);
	int l2=cd(l-x,v),r2=fd(r-x,v);
	l2=max(l2,0ll),r2=min(r2,inf);
	if (l2<=r2)return {l2,r2};
	return kong;
}
void getl(car&x){
	pair<int,int> y=solve1(x.x,x.v,0,L-C);
	x.l=y.first,x.r=y.second;
}
pair<int,int> gets(car x,car y){
	if (C==1)return kong;
	swap(x,y);
	return solve1(x.x-y.x,x.v-y.v,1,C-1); 
}
pair<int,int> its(pair<int,int> x,pair<int,int> y){
	int l=max(x.first,y.first),r=min(x.second,y.second);
	if (l>r)return kong;
	return {l,r};
}
car a[1005];
vector<car> vec;
void solve(){
	cin>>n>>C>>L;
	vec.push_back({0,0,0,inf});
	for (int i=1;i<=n;i++){
		cin>>a[i].x>>a[i].v;
		getl(a[i]);
		vec.push_back(a[i]);
	}
	vector<pair<int,int> >safe;
	for (auto&i:vec){
		if (i.l>i.r)continue;
		vector<pair<int,int> > blks;
		for (auto&j:vec){
			if (j.v==0)continue;
			pair<int,int> x=its({i.l,i.r},gets(i,j));
			if (x!=kong)blks.push_back(x);
		}
		sort(blks.begin(),blks.end());
		int nxt=i.l;
		for (auto&j:blks){
			int l=j.first,r=j.second;
			if (l>nxt){
				safe.push_back({nxt,l-1});
			}
			nxt=max(nxt,r+1);
		}
		if (nxt<=i.r)safe.push_back({nxt,i.r});
	}
	sort(safe.begin(),safe.end());
	vector<pair<int,int> >merge;
	for (auto&i:safe){
		int l=i.first,r=i.second;
		if (merge.empty()||l>merge.back().second+1)merge.push_back({l,r});
		else merge.back().second=max(r,merge.back().second);
	}
	int idx=0;
	int q;cin>>q;while(q--){
		int t;cin>>t;
		while(idx<merge.size()&&merge[idx].second<t)idx++;
		if (idx<merge.size()&&merge[idx].first<=t&&t<=merge[idx].second)cout<<"Y\n";
		else cout<<"N\n";
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(nullptr),cout.tie(nullptr);
	solve();
	return 0;
}
```
