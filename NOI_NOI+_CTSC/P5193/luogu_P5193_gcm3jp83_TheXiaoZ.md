[题目点此](https://www.luogu.com.cn/problem/P5193)

### 题意

给定平面上 $n$ 个点，如果两个点的曼哈顿距离 $\le r$，则算作一个联通块，问平面上有多少个连通块。

### 30 pts 做法

对于每一个点，暴力枚举其他点，如果满足条件，连边，这个过程用并查集维护即可，复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int f[100010];
struct circle{
	double x,y;
}p[100010];
double r;
int n;
double dis(int a,int b){
	return fabs(p[a].x-p[b].x)+fabs(p[a].y-p[b].y);
}
int find(int k){
	if(f[k]==k) return k;
	else return f[k]=find(f[k]);
}
void merge(int a,int b){
	int u=find(a),v=find(b);
	f[u]=v;
}
bool check(int a,int b){
	int u=find(a),v=find(b);
	return u==v;
}
int ans=0;
int main(){
	cin>>n>>r;
	for(int i=1;i<=n;i++){
		cin>>p[i].x>>p[i].y;
		f[i]=i;
	}
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			if(!check(i,j)&&dis(i,j)<=r){
				merge(i,j);
			}
		}
	}
	for(int i=1;i<=n;i++) ans+=(f[i]==i);
	cout<<ans<<endl;
	return 0;
}
```


### 正解

如图所示，曼哈顿距离 $\le r$ 的点画出来后是一个菱形。

![](https://cdn.luogu.com.cn/upload/image_hosting/03yjftdo.png)

由于菱形比较难维护，我们考虑将坐标系旋转，即转成**切比雪夫坐标**，在切比雪夫坐标中，两个点的距离就是 $\max \{ |x_1 -x_2| , |y_1 -y_2|\}$，所以曼哈顿坐标中的 $(x,y)$ 在切比雪夫坐标中即为 $(x+y,x-y)$。

接下来，对于前 $i$ 个点，则可能连边的 $x$ 坐标即为 $[x_i-r,x_i]$ ，我们考虑使用滑动窗口来维护，然后将窗口中的点按 $y$ 坐标排序，然后二分查找到能与第 $i$ 个点连边的点，由于能连边的点也构成一个连通块，所以我们只需连其中一个即可，复杂度 $ O ( n \log n )$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int f[100010];
struct circle{
	double x,y;
	bool operator<(const circle& tp) const{
		if(x==tp.x) return y<tp.y;
		else return x<tp.x;
	}
}p[100010];
double r;
int n;
double dis(int a,int b){
	return fabs(p[a].x-p[b].x)+fabs(p[a].y-p[b].y);
}
int find(int k){
	if(f[k]==k) return k;
	else return f[k]=find(f[k]);
}
void merge(int a,int b){
	int u=find(a),v=find(b);
	if(u!=v) f[u]=v;
}
bool check(int a,int b){
	int u=find(a),v=find(b);
	return u==v;
}
int ans=0;
deque<int> q;
set<pair<double,int>> s;
int main(){
	cin>>n>>r;
	for(int i=1;i<=n;i++){
		cin>>p[i].x>>p[i].y;
		double t=p[i].x;
		p[i].x=t+p[i].y;
		p[i].y=t-p[i].y;
		f[i]=i;
	}
	sort(p+1,p+n+1);
	s.insert({p[1].y,1});
	q.push_back(1);
	for(int i=2;i<=n;i++){
		while(!q.empty()&&p[q.front()].x<p[i].x-r){
			s.erase({p[q.front()].y,q.front()});
			q.pop_front();
		}
		auto ite=s.lower_bound({p[i].y,i});
		if(ite!=s.end()){
			if(p[i].y+r>=ite->first) merge(i,ite->second);
		}
		if(ite!=s.begin()){
			ite--;
			if(p[i].y-r<=ite->first) merge(i,ite->second);
		}
		q.push_back(i);
		s.insert({p[i].y,i});
	}
	for(int i=1;i<=n;i++) ans+=(f[i]==i);
	cout<<ans<<endl;
	return 0;
}
```
