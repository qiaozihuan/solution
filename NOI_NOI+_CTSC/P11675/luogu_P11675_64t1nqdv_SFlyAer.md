考虑路线的样式。发现我们一定是沿着 $x$ 轴走一点，斜着横跨，然后沿着 $y$ 轴走一点。并且，我们横跨以及横跨结束的坐标一定是 $X,Y,x_i,y_i$ 这些坐标。那么 $\mathcal{O}(n^2)$ 就很简单了，枚举横跨起点和时间，可以 $\mathcal{O}(1)$ 算出横跨终点。 

每一个“不能进入”的区域是由两条直线夹着的。例如进入下图黄色区域是不优的。

![image](https://cdn.luogu.com.cn/upload/image_hosting/cd9nzk17.png?x-oss-process=image/resize,m_lfit,h_1700,w_2250)

这些黄色禁止进入区域构成连通块。那么我们如果可以快速维护连通块的合并（以及对于答案的影响就可以了）。具体的：

- 每一个连通块可以用 $min_x,max_x,min_y,max_y$ 表示。

- 答案和连通块可以用 multiset 维护。

- 相交的判断：不是 $max_{xa}\le min_{xb}$ 并且 $max_{ya}\le min_{yb}$
即可（$a$ 在 $b$ 左边）。

- 对于一个横跨起点的结束点最佳：如果我们可以直接到达 $[y_{mn},y_{mx}]$ 之间的点，那么 $Y<y_{mn}$ 则 $y_{mn}$ 最优，$Y>y_{mx}$ 则 $y_{mx}$ 最优，否则 $Y$ 就可以直接到，$Y$ 最优。其实和暴力一样。

- 两个连通块的并合并 $min_x,max_x,min_y,max_y$ 就可以了。

- 初始加入 $(0,0),(\infty,\infty)$ 两条线可以避免边界判断。

时间复杂度 $\mathcal{O}(n\log n)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;

const int N = 3e5+5;

int Sqrt(ll a,ll b){
	ll c=a*a+b*b,y=sqrtl(c);
	while (y*y<=c) y++;
	while (y*y>c) y--;
	return y;
}

int n,T,X,Y;
vector<pair<int,int> > g[N];
multiset<ll> sns;

#define F first
#define S second
#define pi pair<int,int>
#define ppi pair<pi,pi>

set<ppi> cn; 

bool ist(ppi a,ppi b){
	if (a.F.S<=b.F.F && a.S.S<=b.S.F) return 0;
	return 1;
}

int bst(int l,int r,int x){
	return (x<l)?l:(x>r?r:x);
}

void Add(ppi l,ppi r,int f){
	pi xr={l.F.S,r.F.F};
	pi yr={l.S.S,r.S.F};
	ll cx=bst(xr.F,xr.S,X),cy=bst(yr.F,yr.S,Y);
	ll ans=abs(X-cx)+abs(Y-cy)+Sqrt(cx,cy);
	if (f==1) sns.insert(ans);
	else sns.erase(sns.find(ans));
}

void add(ppi x,int f){
	auto it=cn.lower_bound(x);
	if (it!=cn.begin()){
		Add(*prev(it),*it,f);
	}
	if (next(it)!=cn.end()){
		Add(*it,*next(it),f);
	}
	if (it!=cn.begin() && next(it)!=cn.end()){
		Add(*prev(it),*next(it),-f);
	}
}

void uni(ppi &a,ppi b){
	a.F.F=min(a.F.F,b.F.F);
	a.F.S=max(a.F.S,b.F.S);
	a.S.F=min(a.S.F,b.S.F);
	a.S.S=max(a.S.S,b.S.S);
}

void ins(int x,int y){
	ppi p={{x,x},{y,y}};
	while (1){
		auto it=cn.lower_bound(p);
		if (it!=cn.end() && ist(p,*it)){
			add(*it,-1),uni(p,*it);
			cn.erase(it);
			continue;
		}
		if (it!=cn.begin() && ist(*prev(it),p)){
			auto _it=prev(it);
			add(*_it,-1),uni(p,*_it);
			cn.erase(_it);
			continue;
		}
		break;
	}
	cn.insert(p);
	auto it=cn.lower_bound(p);
	add(*it,1);
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);

	cin>>n>>T>>X>>Y;
	ins(0,0);
	ins(1e9,1e9);
	for (int i=1; i<=n; i++){
		int s,x,y;
		cin>>s>>x>>y;
		g[s].push_back({x,y});
	}
	for (int i=0; i<T; i++){
		for (auto u : g[i]){
			ins(u.first,u.second);
		}
		cout<<(*sns.begin())<<"\n";
	}
	return 0;
}
```
