同校大佬写的。

## 问题分析：

先对所有点求一次凸包，把这些点删除后再求一次凸包，那么只要最小化旧凸包上的一条边与新凸包上的一个点构成的三角形的面积集合，具体实现可以用双指针。

### 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
struct P{
	long long x, y;
	P operator+(P p) { return {x + p.x, y + p.y}; }
	P operator-(P p) { return {x - p.x, y - p.y}; }
	bool operator<(P p) const{
		if(x == p.x) return y < p.y;
		return x < p.x;
	}
	bool operator==(P p)const{
		return x == p.x && y == p.y;
	}
	long long dot(P p){ return x * p.x + y * p.y; }
};
long long cross(P p1, P p2, P p3){
	return (p2.x - p1.x) * (p3.y - p1.y) - (p3.x - p1.x) * (p2.y - p1.y);
}
vector<P> convexHull(vector<P> &ps){
	sort(ps.begin(),ps.end());
	ps.erase(unique(ps.begin(), ps.end()), ps.end());
	long long n = ps.size();
	if(n <= 1) return ps;
	vector<P> qs(n << 1);
	long long top = 0;
	for(long long i = 0; i < n; qs[top++] = ps[i++])
		while(top > 1 && cross(qs[top - 2], qs[top - 1], ps[i]) <= 0) top--;
	for(long long i = n - 2, t = top; i >= 0; qs[top++] = ps[i--])
		while(top > t && cross(qs[top - 2], qs[top - 1], ps[i]) < 0) top--;
	qs.resize(top - 1);
	return qs;
}
void f(){
	long long n;
	cin >> n;
	vector<P> a(n);
	for(long long i = 0; i < n; i++){
		cin >> a[i].x >> a[i].y;
	}
	map<P, long long> vis;
	auto h1 = convexHull(a);
	for(auto i : h1) vis[i] = 1;
	vector<P> b;
	for(auto i : a) if(!vis.contains(i)) b.push_back(i);
	auto h2 = convexHull(b);
	if(!h2.size()){
		cout << -1 << endl;
		return;
	}
	long long u = h1.size(), v = h2.size(), ans = 0;
	for(long long i = 2; i < u; i++){
		ans += cross(h1[0], h1[i - 1], h1[i]);
	}
	long long d = 9e18;
	if(h2.size() == 1){
		for(long long i = 0; i < n; i++){
			d = min(d, cross(h2[0], h1[i], h1[(i + 1) % u]));
		}
		cout << ans - d << endl;
		return;
	}
	for(long long i = 0, j = 0; i < u; i++){
		P nomral = {h1[i].y - h1[(i + 1) % u].y, h1[(i + 1) % u].x - h1[i].x};
		while(nomral.dot(h2[(j + 1) % v] - h2[j]) < 0) j = (j + 1) % v;
		while(nomral.dot(h2[(j + v - 1) % v] - h2[j]) < 0) j = (j + v - 1) % v;
		d = min(d, cross(h2[j], h1[i], h1[(i + 1) % u]));
	}
	cout << ans - d << endl;
}
int main(){
	long long t; 
    cin >> t;
	while(t--) f();
	return 0;
}
```
### 谢谢！！！
