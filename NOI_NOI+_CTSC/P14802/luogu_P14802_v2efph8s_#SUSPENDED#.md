## 题意
给定 $n$ 个互不相同且无三点共线的点，你需要从中选出若干个点（可以全选），并按某种顺序连接成一个‌面积严格大于 $0$ 的凹多边形‌。目标是找出所有可能凹多边形中‌面积最大‌的那个，并输出其‌面积的两倍‌。如果无法形成凹多边形，则输出 `-1`。

希望做到 $O(n\log n)$。
## 思路
通常对于一个点集，我们可以求出它的凸包‌，凸包本身是点集中能围成**面积最大**的凸多边形。

要得到一个凹多边形，我们必须破坏凸包的凸性。我们可以只选用**凸包内部的一个点**去替换凸包上的一个已被选用的点，从而制造一个**向内凹的三角形**，形成一个凹包。

如果这样来做，为使面积最大，我们希望向内凹的区域面积最小。

这一步可以用旋转卡壳来做，用双指针来进一步维护，最后时间复杂度为 $O(n\log n)$，详细做法见代码。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
int sgn(ll x){return x==0?0:x>0?1:-1;} //判断叉积方向
struct point{  //点类
	ll x,y,id;  //编号
	point(ll x,ll y,int id):x(x),y(y),id(id){}
  //向量运算
	point operator-(point b){return point(x-b.x,y-b.y,0);}
	ll operator*(point b){return x*b.y-y*b.x;}
  //排序与判断相等
	bool operator<(point b){return sgn(x-b.x)<0||(sgn(x-b.x)==0&&sgn(y-b.y)<0);}
	bool operator==(point b){return id==b.id;}	
};
typedef vector<point> vp; //点向量类
//算凸包面积
int convex_hull(vp &p,int n,vp &w){
	vp t=p;
	if(n<=2) {w=p;return n;}
	int tw=unique(t.begin(),t.begin()+n)-t.begin();
	sort(t.begin(),t.begin()+tw);
	w.clear();
	int v=0;
	for(int i=0;i<tw;i++){
		while(v>1&&sgn((w[v-1]-w[v-2])*(t[i]-w[v-2]))<=0) v--,w.pop_back();
		w.push_back(t[i]);
		v++;
	}
	int tp=v;
	for(int i=tw-1;i>=0;i--){
		while(v>tp&&sgn((w[v-1]-w[v-2])*(t[i]-w[v-2]))<=0) v--,w.pop_back();
		w.push_back(t[i]);
		v++;
	}
	if(tw>1) v--;
	return v;
}
  //算多边形面积两倍
ll area(vp &a){
	ll ins=0;
	for(int i=0;i<a.size();i++) ins+=a[i]*a[(i+1)%a.size()];
	return abs(ins);
}
void solve(){
	vp p;
	int n;
	cin>>n;
	for(int i=1,x,y;i<=n;i++) cin>>x>>y,p.push_back({x,y,i-1}); //读入点
	vector<point> w; //存整体凸包
	int t=convex_hull(p,n,w); //凸包点数
	vp pt;  //存凸包内部点
	vector<int> vis(n+1,0);  //为1表示i点在凸包上
	for(int i=0;i<t;i++) vis[w[i].id]=1; //标记下在凸包上的点
	for(int i=0;i<n;i++) if(!vis[i]) pt.push_back(p[i]); //收集下凸包内部点
	if(pt.size()==0){  //没内部点，无解
		cout<<-1<<'\n';
		return;
	}
  //存内部点集凸包与内部凸包点集数
	vector<point> wt;
	int tt=convex_hull(pt,pt.size(),wt);
	int now=0;
	ll dit=LLONG_MAX; //最小切除三角形面积的两倍
  //双指针维护旋转卡壳
	for(int i=0;i<t;i++){
		while(1){
			ll l=(w[(i+1)%t]-w[i])*(wt[now]-w[i]);
			ll r=(w[(i+1)%t]-w[i])*(wt[(now+1)%tt]-w[i]);
			dit=min({dit,l,r});
			if(r>=l) break;
			now=(now+1)%tt;	
		}
    //计算的是三顶点构成的三角形面积
		dit=min(dit,abs((w[i]-wt[now])*(w[(i+1)%t]-wt[now])));
	}
  //最大凹包面积的两倍 等于 凸包面积的两倍 减去 最小三角形面积的两倍
	cout<<area(w)-dit<<'\n';
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
  //多测
	int ins;
	cin>>ins;
	while(ins--) solve();
	return 0;
}
```
时间复杂度做到了 $O(n\log n)$，恭喜你拿下铜牌题！
