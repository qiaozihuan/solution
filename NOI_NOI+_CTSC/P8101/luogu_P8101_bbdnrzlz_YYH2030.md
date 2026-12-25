>题意：给你若干组整数向量，在每组向量中选择一个使所有向量的总和尽可能的远离远点

显然，我们发现取到最大值时一定是在所有可能的结果形成的凸包上，于是我们考虑对于每个组的向量建凸包再对所有组依次做闵可夫斯基和即可，复杂度 $\mathcal{O}(n\log n)$。

:::info[代码]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
namespace yyh{
	struct Point{
		int x,y;
		Point operator -(const Point &t)const{
			return {x-t.x,y-t.y};
		}
		Point operator +(const Point &t)const{
			return {x+t.x,y+t.y};
		}
		int operator *(const Point &t)const{
			return x*t.y-y*t.x;
		}
		bool operator <(const Point &t)const{
			if(x!=t.x)return x<t.x;
			return y<t.y;
		}
	};
	struct Convex_Hull{
		int cross(Point a,Point b,Point c){
			return (b-a)*(c-a);
		}
		vector<Point>build(vector<Point>a){
			int n=a.size();
			sort(a.begin(),a.end());
			vector<Point>h;
			for(int i=0;i<n;i++){
				while(h.size()>1&&cross(h[h.size()-2],h[h.size()-1],a[i])<=0)h.pop_back();
				h.push_back(a[i]);
			}
			int k=h.size();
			for(int i=n-2;i>=0;i--){
				while((int)h.size()>k&&cross(h[h.size()-2],h[h.size()-1],a[i])<=0)h.pop_back();
				h.push_back(a[i]);
			}
			if(n>1)h.pop_back();
			return h;
		}
		vector<Point>Minkowski(vector<Point>a,vector<Point>b){
			int n=a.size(),m=b.size();
			if(!n||!m)return {};
			a.push_back(a[0]);
			b.push_back(b[0]);
			vector<Point>tmp;
			tmp.push_back(a[0]+b[0]);
			int i=0,j=0;
			while(i<n||j<m){
				if(i==n){
					tmp.push_back(tmp.back()+b[j+1]-b[j]);
					j++;
				}
				else if(j==m){
					tmp.push_back(tmp.back()+a[i+1]-a[i]);
					i++;
				}
				else{
					Point va=a[i+1]-a[i];
					Point vb=b[j+1]-b[j];
					int cr=va*vb;
					if(cr>0){
						tmp.push_back(tmp.back()+va);
						i++;
					}
					else if(cr<0){
						tmp.push_back(tmp.back()+vb);
						j++;
					}
					else{
						tmp.push_back(tmp.back()+va+vb);
						i++;
						j++;
					}
				}
			}
			tmp.pop_back();
			return build(tmp);
		}
	};
	int q;
	signed main(){
		cin>>q;
		queue<vector<Point>>p;
		for(int t=1;t<=q;t++){
			int n;
			cin>>n;
			vector<Point>a;
			for(int i=1;i<=n;i++){
				int x,y;
				cin>>x>>y;
				a.push_back({x,y});
			}
			Convex_Hull ch;
			p.push(ch.build(a));
		}
		Convex_Hull ch;
		while(p.size()>1){
			auto a=p.front();p.pop();
			auto b=p.front();p.pop();
			p.push(ch.Minkowski(a,b));
		}
		vector<Point>b=p.front();
		int ans=0;
		for(Point t:b)
			ans=max(ans,t.x*t.x+t.y*t.y);
		cout<<ans<<endl;
		return 0;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	yyh::main();
	return 0;
}
```

:::
