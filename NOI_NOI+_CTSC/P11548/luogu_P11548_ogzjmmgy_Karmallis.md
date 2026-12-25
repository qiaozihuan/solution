一篇思路略微不同的题解。  

 # 思路  

  一个矩形可看作由两条相互平行且发出点之连线与其垂直的向量构成，因此，枚举向量时可以以向量本身作为关键字开桶（此处是哈希表），存储能连出该向量的点的集合；之后在遍历这些桶的时候再以这些点与该向量的点积（对应投影坐标）作为关键字开桶，存储在相应的投影坐标上离该向量最远/最近的点（在叉积意义下）。最后得出的矩形面积就是每个投影坐标上的最远最近点的连线与该向量的叉积的绝对值。

  # AC Code

  ```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int N=2e3+9;
struct custom_hash{
	unsigned long long operator() (pair<int,int> x) const{
		return hash<int>{}(x.first)^hash<int>{}(x.second);
	}
};
unordered_map<pair<int,int>,vector<pair<int,int>>,custom_hash> mp;
pair<int,int> p[N];
int n,ans;

int dot(pair<int,int> v1,pair<int,int> v2){
	return v1.first*v2.first+v1.second*v2.second;
}

int cross(pair<int,int> v1,pair<int,int> v2){
	return v1.first*v2.second-v2.first*v1.second;
}

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>p[i].first>>p[i].second;
	sort(p+1,p+1+n);
	for(int i=1;i<n;i++){
		for(int j=i+1;j<=n;j++) mp[make_pair(p[j].first-p[i].first,p[j].second-p[i].second)].push_back(p[i]);
	}
	for(auto& at:mp){
		auto& key=at.first;
		auto& val=at.second;
		unordered_map<int,pair<pair<int,int>,pair<int,int>>> dt_mp;
		for(auto& pt:val){
			if(dt_mp.find(dot(key,pt))==dt_mp.end()) dt_mp[dot(key,pt)]=make_pair(pt,pt);
			else{
				if(cross(pt,key)<cross(dt_mp[dot(key,pt)].first,key)) dt_mp[dot(key,pt)].first=pt;
				if(cross(pt,key)>cross(dt_mp[dot(key,pt)].second,key)) dt_mp[dot(key,pt)].second=pt;
			}
		}
		for(auto& pt:dt_mp){
			auto& lp=pt.second.first;
			auto& rp=pt.second.second;
			if(lp==rp) continue;
			ans=max(ans,abs(cross(make_pair(rp.first-lp.first,rp.second-lp.second),key)));
		}
	}
	cout<<ans;
	return 0;
}
```
  # 时间复杂度分析
  $O(n^2)$ （因为不用排序）  
    
  ~但是由于我的哈希技术太乐色，实测跑得比用map还慢...~ 不知道有没有dalao可以优化一下orz
