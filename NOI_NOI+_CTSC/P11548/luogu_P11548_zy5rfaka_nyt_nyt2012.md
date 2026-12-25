真是水紫……但这个[双倍经验](/problem/P3217)可不水，比较卡常。

我们先需要知道不重合的两线段长度相等中点重合即可以这两条线段为对角线作矩形。我们就可以枚举任意两点的连线，就中点坐标和线段长度为键，各线段两端点的坐标为值键个 `map`，对于每一组线断暴力枚举两线计算面积，取最大值，已经可以通过此题。

但这显然还不够优美。

由于我们不需要访问有序，只需全部访问到即可，所以可以使用 `unordered map` 替代 `map`。

但这显然还不够优美。

考虑矩形面积的计算，我们知道三角形已知知两边及其夹角是可以确定一个三角形，其实面积也是可以直接算的，公式为 $S_{\Delta ABC}=a\times b\times\frac{\sin C}{2}$，由于矩形由四个面积相等的三角形构成，所以 $S_{\text{矩}ABCD}=AC\times BD\times\frac{\sin\angle AOB}{2}$，其中 $O$ 为矩形 $ABCD$ 对角线 $AC,BD$ 的交点。在同一组线内，矩形对角线长度已经确定，为了最大化矩形面积，只用最大化 $\sin\angle AOB$。大家都知道，$\angle AOB$ 越接近 $90^\circ$，$\sin\angle AOB$ 越大。所以对于一组内的线线段，我们记录每一条线段与 $X$ 轴的夹角，从小到大排序，之后再枚举每条线段，二分出夹角与之最接近 $90^\circ$ 的记录答案即可。

时间复杂度为 $O(n^2\log n)$，但实际上远远跑不满。你们可能会认为这个方法比其他方法复杂，时间复杂度也一样，为什么还要用这种方法呢？其实可以想象，赛场上的你基本是证不出来矩形个数是 $n^{2.5}$ 量级的。但本题解用到的都是高中课内知识，时间复杂度不依赖矩形个数，是赛场切题的不二之选。
::::success[代码]
```cpp
#include<bits/stdc++.h>
#define int long long 
#define double long double
using namespace std;
const double pi=acos(-1.0);
const double PI=pi/2.0;
const int maxn=1605;
pair<int,int>d[maxn];
struct MAP{
	int x,y,len;
	inline bool operator==(const MAP& a)const{
		return x==a.x&&y==a.y&&len==a.len;
	}
};
struct Hash{
	inline size_t operator()(const MAP& a)const{
		size_t h1=hash<int>()(a.x);
		size_t h2=hash<int>()(a.y);
		size_t h3=hash<int>()(a.len);
		return h1^(h2<<1)^(h3<<2);
	}
};
unordered_map<MAP,vector<double>,Hash>mp;
double ans=0.0;
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	int n;cin>>n;
	for(int i=1;i<=n;i++){
		cin>>d[i].first>>d[i].second;
	}
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			int x=d[i].first,y=d[i].second;
			int xx=d[j].first,yy=d[j].second;
			int dx=x-xx,dy=y-yy;
			double anss;
			if(dx==0)anss=PI;
			else{
				anss=atanl((double)dy/dx);
				if(anss<0)anss+=pi;
			}
			mp[{x+xx,y+yy,dx*dx+dy*dy}].push_back(anss);
		}
	}
	for(auto& vv:mp){
		auto& v=vv.second;
		int sz=v.size(),len=vv.first.len;
		if(sz<2)continue;
		sort(v.begin(),v.end());
		for(int i=0;i<sz;i++){
			double a=v[i],b;
			b=a<PI?a+PI:a-PI;
			auto id=lower_bound(v.begin(),v.end(),b);
			if(!(id==v.begin())){
				ans=max(ans,fabs(len*sinl(a-*prev(id))/2.0));
			}
			if(!(id==v.end())){
				ans=max(ans,fabs(len*sinl(*id-a)/2.0));
			}
		}
	}
	cout<<(int)round(ans);
	return 0;
} 
```
::::
