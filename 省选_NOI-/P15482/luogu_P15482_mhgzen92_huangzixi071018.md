# 题目大意：

只能抓一条水平线段上及其下方的宝石且不能包含全部的宝石，问最多能抓取多少个宝石。

# 做法：

首先，考虑扫描线，从下往上扫。不能包含全部的宝石就是至少有一种宝石没有被包含，我们可以维护不包含每种颜色的连续段和每个连续段包含了多少个宝石。不包含每种颜色的连续段维护的话，很简单，遇到这种颜色就把一个区间分成两段即可。包含多少个宝石，可以使用树状数组维护区间和来做，就可以通过了。

# 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2e5+5;
int n,k,tree[N],len,b[N];
set<int>p[N];
struct node{
	int x,y,c;
}a[N];
bool cmp(node x,node y){
	if(x.y==y.y){
		return x.x<y.x;
	}
	return x.y<y.y;
}
int lowbit(int x){
	return x&(-x);
}
void add(int x,int y){
	for(int i=x;i<=len;i+=lowbit(i)){
		tree[i]+=y;
	}
}
int query(int x){
	int res=0;
	for(int i=x;i>=1;i-=lowbit(i)){
		res+=tree[i];
	}
	return res;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int t;
	cin>>t;
	while(t--){
		cin>>n>>k;
		for(int i=1;i<=n;i++){
			cin>>a[i].x>>a[i].y>>a[i].c;
			b[i]=a[i].x;
		}
		sort(b+1,b+1+n);
		len=unique(b+1,b+1+n)-b-1;
		for(int i=1;i<=n;i++){
			a[i].x=lower_bound(b+1,b+1+len,a[i].x)-b;
		}
		sort(a+1,a+1+n,cmp);
		for(int i=1;i<=k;i++){
			p[i].insert(0);
			p[i].insert(len+1);
		}
		int ans=0;
		for(int i=1;i<=n;i++){
			int j=i;
			while(j<=n&&a[j].y==a[i].y){
				auto h=p[a[j].c].lower_bound(a[j].x);
				int r=(*h);
				h--;
				int l=(*h);
				r--;
				l++;
				ans=max(ans,query(r)-query(l-1));
				p[a[j].c].insert(a[j].x);
				j++;
			}
			j--;
			for(int k=i;k<=j;k++){
				add(a[k].x,1);
			}
			i=j;
		}
		for(int i=1;i<=k;i++){
			int l=0;
			for(int r:p[i]){
				ans=max(ans,query(r-1)-query(l));
				l=r;
			}
			p[i].clear();
		}
		for(int i=0;i<=len;i++){
			tree[i]=0;
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```
