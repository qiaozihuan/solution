# Solution

考虑点集 $\mathcal P$ 表示所有选择向量的方式中，能得到的点构成的集合。

答案一定在 $\mathcal P$ 的凸包上。

而两个点集以 $\{(x_i+X_j,y_i+Y_j) | 1 \le i \le |\mathcal{P}_1|,1 \le j \le |\mathcal{P}_2|\}$ 合并，这就是闵可夫斯基和的形式。

求出对应的上凸壳和下凸壳，直接把所有边放一起排序即可。

代码可以写的简单一点：只需要处理上凸壳，因为把整个平面上下对称一下下凸壳就变成上凸壳了。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int n,ans;
vector<pair<int,int>> pt[MAXN];
struct Node {int x,y;}st[MAXN];
int tot;
void insert(int x,int y) {
	while(tot>=2&&(st[tot].x-st[tot-1].x)*(y-st[tot].y)>=(st[tot].y-st[tot-1].y)*(x-st[tot].x))	tot--;
	return st[++tot]={x,y},void();
}
void solve(void) {
	int sx=0,sy=0;
	vector<pair<int,int>> df;
	ffor(i,1,n) {
		tot=0;
		sort(pt[i].begin(),pt[i].end());
		for(auto pr:pt[i]) insert(pr.first,pr.second);
		sx+=st[1].x,sy+=st[1].y;
		ffor(j,2,tot) df.push_back({st[j].x-st[j-1].x,st[j].y-st[j-1].y});	
	}
	ans=max(ans,sx*sx+sy*sy);
	sort(df.begin(),df.end(),[](pair<int,int> A,pair<int,int> B) {return A.first*B.second-A.second*B.first<0;});
	for(auto pr:df) sx+=pr.first,sy+=pr.second,ans=max(ans,sx*sx+sy*sy);
	return ; 
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) {int m;cin>>m;ffor(j,1,m) {int u,v;cin>>u>>v,pt[i].push_back({u,v});}}
	solve();
	ffor(i,1,n) ffor(j,0,pt[i].size()-1) pt[i][j].second=-pt[i][j].second;
	solve();
	cout<<ans;
	return 0;
}
```
