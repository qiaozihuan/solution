一个想法是考虑拼上上一个版本的做法，每张纸条复杂度是 $O(n)$。

我们考虑把操作次数多的这条这么干。对于操作次数少的纸条，我们维护连续段，容易看出连续段个数不超过分界线次数，每次操作跑归并排序即可，总复杂度是操作数的平方。

我们不妨设这个操作次数的阈值是 $B$，我们复杂度为 $O(\frac{nm}{B}+Bm)$，做到 $O(m\sqrt n)$，

不过其实我赛时写完第一部分交上去发现直接过了，下面是我赛时的代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
int ans=1;
int a[5000009];
int l=1,r;
int n,m;
int an[1000009];
map<int,int> mp;
vector<pair<pair<int,int>,int> > s[1000009];
void did1(int t){
	for(int i=1;i<=n;i++){
		a[i]=1;
	}
	l=1,r=n;
	ans=1;
	bool fl;
	fl=0;
	for(int o=0;o<s[t].size();o++){
		int p,mid;
		p=s[t][o].first.first;
		mid=s[t][o].first.second;
		if(!fl)
		mid=l+mid-1;
		else
		mid=r-mid;
		fl=0;
		if(mid-l+1<=r-mid){
			for(int i=l;i<=mid;i++){
				a[2*mid-i+1]+=a[i];
				ans=max(ans,a[2*mid-i+1]);
			}
			if(p==2){
				fl^=1;
			}
			l=mid+1;
		}else{
			for(int i=mid+1;i<=r;i++){
				a[2*mid-i+1]+=a[i];
				ans=max(ans,a[2*mid-i+1]);
			}
			if(p==1){
				fl^=1;
			}
			r=mid;
		}
		an[s[t][o].second]=ans;
	}
}
signed main(){
    std::ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>m;
	int inn;
	inn=0;
	for(int i=1;i<=m;i++){
		int t,p,mid;
		cin>>t>>p>>mid;
		if(!mp[t]){
			mp[t]=++inn;
		}
		t=mp[t];
		s[t].push_back({{p,mid},i});
	}
	for(int i=1;i<=inn;i++){
		did1(i);
	}
	for(int i=1;i<=m;i++){
		cout<<an[i]<<"\n";
	}
	return 0;
}
```
