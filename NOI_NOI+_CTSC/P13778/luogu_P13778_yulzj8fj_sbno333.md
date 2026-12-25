本做法为神秘乱搞。

我们考虑把所有数丢到桶里，每一次相当于一根指针来回跳动和消除桶里元素，指针每次上升（做出来题）或者下降（没做出来）。

我们的目标是前者，后者不需要可以构造，考虑二分答案，然后计算我们有多少次下降机会。

接着我们发现一个桶里没数了，指针在下面就上不去了。

初始先把上面的办了。

然后我们手玩样例发现其实每次要先减到底下，然后连续向上完成题目。

我们考虑就是分为若干段，每一次到段底，升到段顶，可以贪心分尽量长的段，也就是按桶内元素出现次数，分段，接着两个段要么不交，要么包含。

对拍发现上升过程中，有时只是顺手扶持包含的一个段，而不是无情上升，此时添加的代价为这一段长度。

然后按照右端点排序，每一次插入的段如果没有相交过就计算当前位置移动到底部的花费，然后指针到段顶，然后贡献，否则花费是段长。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl "\n"
#define pii pair<int,int>
int js[1000009];
int n,k;
int a[1000009];
vector<pii> s[1000009];
pii b[1000009];
int inn;
int nn;
bool vis[1000009];
int zz[1000009];
bool check(int x){
	memset(vis,0,sizeof(vis));
	memset(zz,0,sizeof(zz));
	int c;
	c=k;
	int ans;
	ans=0;
	int g;
	g=x;
	x=nn-x;
	
	for(int i=1;i<=inn;i++){
		if(vis[b[i].first])
			x-=b[i].first-b[i].second+1;
			else
			x-=c-b[i].second;
		for(int j=b[i].second;j<=b[i].first;j++){
			vis[j]=1;
			if(!zz[j])
			zz[j]=b[i].first+1;
		}
		
			ans+=b[i].first-b[i].second+1;
			c=zz[b[i].first];
		if(x<0){
			ans=max(ans+x,ans-b[i].first+b[i].second-1);
			break;
		}
		
	}
	return ans>=g;
}
bool cmp(pii x,pii y){
	return x.first!=y.first?x.first>y.first:x.second<y.second;
}
void _main(){
	memset(js,0,sizeof(js));
	cin>>n>>k;
	nn=n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		js[a[i]]++;
	}
	sort(a+1,a+1+n);
	a[0]=-1;
	int z;
	z=k;
	while(js[z]){
		++z;
	}
	
	while(a[n]>z){
		js[a[n]]--;
		n--;
	}
	for(int i=0;i<=1000000;i++){
		s[i].clear();
	}
	for(int i=0;i<=1000000;i++){
		for(int j=1;j<=js[i];j++){
			if(s[j].size()==0){
				s[j].push_back({i,i});
			}else{
				if(s[j][s[j].size()-1].first+1==i){
					s[j][s[j].size()-1].first++;
				}else{
					s[j].push_back({i,i});
				}
			}
		}
	}
	inn=0;
	for(int i=1;i<=1000000;i++){
		for(auto j:s[i]){
			b[++inn]=j;
		}
	}
	sort(b+1,b+1+inn,cmp);
	int l,r;
	l=0,r=n;
	while(l<r){
		int mid;
		mid=l+r+1;
		mid>>=1;
		if(check(mid)){
			l=mid;
		}else{
			r=mid-1;
		}
	}
	cout<<l<<endl;
}
signed main(){
	//std::ios::sync_with_stdio(0);
	//cin.tie(0);
	//cout.tie(0);
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```
