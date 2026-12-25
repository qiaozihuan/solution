# 思路

假 Bessie 的起点为 $(x_0,y_0)$，思考哪些草地上的牧草能被 Bessie 得到。假设她一直朝一个方向走，那么往上可以到达 $(x_0,y_0+k)$，往下可以到达 $(x_0,y_0-k)$，往左可以到达 $(x_0-k,y_0)$，往右可以到达 $(x_0+k,y_0)$。将这四个点连起来，得到了一个菱形，可以证明，在这个菱形内的所有草地上的牧草均能被 Bessie 得到。

那么现在问题就被转化为：给定 $n$ 个菱形，每个菱形有一个权值，现选一个点，最大化覆盖这个点的所有菱形的权值和。

欸，如果我们把菱形转化为矩形，那这不就变成 [P1502 窗口的星星](https://www.luogu.com.cn/problem/P1502)了吗？

思考如何转化。我们可以将所有菱形的顶点绕原点逆时针旋转 $45^\circ$，这里我们要用二维旋转公式：
$$\begin{cases}x'=x\cos\theta-y\sin\theta\\y'=x\sin\theta+y\cos\theta\end{cases}$$
令 $\theta=45^\circ$，则 $sin\theta=\cos\theta=\frac{1}{\sqrt{2}}$，带回原式，得：
$$\begin{cases}x'=\frac{x}{\sqrt{2}}-\frac{y}{\sqrt{2}}\\y'=\frac{x}{\sqrt{2}}+\frac{y}{\sqrt{2}}\end{cases}$$
因为我们不用算面积，所以我们可以将坐标统一扩大 $\sqrt{2}$ 倍，因此最终坐标变换为：
$$\begin{cases}x'=x-y\\y'=x+y\end{cases}$$

然后使用扫描线解决问题即可。

# 代码

::::success[AC]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e5+10;

struct Rect{
	ll xs,ys,xe,ye,g;
}r[N];

struct Event{
	ll x;
	int ys,ye;
	ll g;
}e[N*2];

int n;
ll k;

vector<ll> a;
ll ans;

struct SegTree{
	#define l(o) info[o].l
	#define r(o) info[o].r
	#define mid(o) ((l(o)+r(o))/2)
	#define ls (o*2)
	#define rs (o*2+1)
	
	struct Tag{
		ll add;
		
		Tag& operator <<(const Tag& tg){
			add+=tg.add;
			return *this;
		}
		
		friend bool operator ==(const Tag& x,const Tag& y){
			return x.add==y.add;
		}
		
	}tag[N*8];
	const Tag empty_tag={0};
	
	struct Info{
		int l,r;
		ll max_val;
		
		Info& operator <<(const Tag& tg){
			max_val+=tg.add;
			return *this;
		}
		
		friend Info operator +(const Info& x,const Info& y){
			Info res;
			res.l=x.l; res.r=y.r;
			res.max_val=max(x.max_val,y.max_val);
			return res;
		}
		
	}info[N*8];
	
	void MakeLeaf(int o,int id){
		info[o].l=info[o].r=id;
		info[o].max_val=0;
	}
	
	void Apply(int o,const Tag& tg){
		info[o]<<tg;
		tag[o]<<tg;
	}
	
	void PushDown(int o){
		if(tag[o]==empty_tag) return;
		Apply(ls,tag[o]);
		Apply(rs,tag[o]);
		tag[o]=empty_tag;
	}
	
	void PushUp(int o){
		info[o]=info[ls]+info[rs];
	}
	
	void Build(int o,int l,int r){
		tag[o]=empty_tag;
		if(l==r){
			MakeLeaf(o,l);
			return;
		}
		int mid=(l+r)/2;
		Build(ls,l,mid);
		Build(rs,mid+1,r);
		PushUp(o);
	}
	
	void Update(int o,int l,int r,const Tag& tg){
		if(l<=l(o)&&r(o)<=r){
			Apply(o,tg);
			return;
		}
		PushDown(o);
		if(l<=mid(o)) Update(ls,l,r,tg);
		if(mid(o)<r) Update(rs,l,r,tg);
		PushUp(o);
	}
	
	Info Query(int o,int l,int r){
		if(l<=l(o)&&r(o)<=r) return info[o];
		PushDown(o);
		if(r<=mid(o)) return Query(ls,l,r);
		if(mid(o)<l) return Query(rs,l,r);
		return Query(ls,l,r)+Query(rs,l,r);
	}
	
	#undef l
	#undef r
	#undef mid
	#undef ls
	#undef rs
}seg_tree;

int Discrete(){
	sort(a.begin(),a.end());
	a.erase(unique(a.begin(),a.end()),a.end());
	return a.size(); 
}

int GetRnk(ll x){
	return lower_bound(a.begin(),a.end(),x)-a.begin();
}

bool Cmp(const Event& x,const Event& y){
	return x.x<y.x;
}

void Solve(){
	for(int i=1;i<=n;++i){
		a.push_back(r[i].ys);
		a.push_back(r[i].ye);
	}
	int al=Discrete(),el=0;
	for(int i=1;i<=n;++i){
		int ys=GetRnk(r[i].ys),ye=GetRnk(r[i].ye);
		e[++el]={r[i].xs,ys,ye,r[i].g}; e[++el]={r[i].xe+1,ys,ye,-r[i].g};
	}
	sort(e+1,e+el+1,Cmp);
	seg_tree.Build(1,0,al-1);
	for(int i=1;i<=el;){
		ll x=e[i].x;
		while(i<=el&&e[i].x==x){
			seg_tree.Update(1,e[i].ys,e[i].ye,{e[i].g});
			++i;
		}
		ans=max(ans,seg_tree.Query(1,0,al-1).max_val);
	}
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	
	cin>>n>>k;
	for(int i=1;i<=n;++i){
		ll x,y; cin>>r[i].g>>x>>y;
		ll u=x+y,v=x-y;
		r[i].xs=u-k; r[i].ys=v-k; r[i].xe=u+k; r[i].ye=v+k;
	}
	
	Solve();
	
	cout<<ans<<"\n";
	
	return 0;
}

```

::::
