## P1752:

发现直接贪心得到最终答案很麻烦，但是答案具有可二分性，考虑二分答案。

有以下策略：

* 尽量让每个人都能吃到菜

* 尽量在满足限制的情况下使得全局更优

* 优先处理有限制的人群


所以将菜以美味度从大到小排序，挑剔的人同理，然后双指针将菜加入一个价格的大根堆中操作即可。

剩下的菜也用同样的策略处理给穷人，最后保证菜能吃光就行。

要注意数据的大小！

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e4+5,M=2e5+5;
#define pii pair<int,int>
#define fi first
#define se second
#define ll long long
int n,m,p,q;
pii a[M];
int b[N],c[N];
struct node{
	int x,y;
	bool operator<(const node &p) const{
		if(y==p.y) return x>p.x;
		return y<p.y;
	}
};
priority_queue<node> Q;
vector<pii> ans;
bool check(int x){
	ans.clear();
	int j=1;
	for(int i=1;i<=p;i++){
		while(a[j].fi>=b[i]&&j<=m){
			Q.push({a[j].fi,a[j].se});
			j++;
		}
		for(int k=1;k<=x&&!Q.empty();k++){
			Q.pop();
		}
	}
	while(!Q.empty()){
		ans.push_back(make_pair(Q.top().x,Q.top().y));
		Q.pop();
	}
	for(int i=j;i<=m;i++) ans.push_back(a[i]);
	sort(ans.begin(),ans.end(),[](pii x,pii y){
		if(x.se==y.se) return x.fi<y.fi;
		return x.se<y.se;
	});
	int cnt=0;
	for(int i=1;i<=q;i++){
		for(int k=1;k<=x&&cnt<(int)ans.size()&&ans[cnt].se<=c[i];k++,cnt++);
	}
	return ((ll)(n-p-q)*x>=(int)ans.size()-cnt?1:0);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>p>>q;
	for(int i=1;i<=m;i++) cin>>a[i].fi>>a[i].se;
	sort(a+1,a+m+1,[](pii x,pii y){
		return x>y;
	});
	for(int i=1;i<=p;i++) cin>>b[i];
	sort(b+1,b+p+1,[](int x,int y){
		return x>y;
	});
	for(int i=1;i<=q;i++) cin>>c[i];
	sort(c+1,c+q+1);
	int l=1,r=m,ans=-1;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid) ) ans=mid,r=mid-1;
		else l=mid+1;
	}
	cout<<ans<<"\n";
}
```
