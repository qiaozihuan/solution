### 思路

我们把一个集装箱的放置和取走的时间看作一段区间。

显然，当且仅当两个集装箱的区间存在交集，就一定不能放在一起。

我们把这种关系看做边，把集装箱看作点，建出图。由于只有两个栈，所以可以依靠二分图染色判断合法性。

合法时，一个联通块内的某个点一旦确定放置的位置，整个连通块都被确定了。设联通块个数为 $cnt$，则答案为 $2^{cnt}$。

---
### 优化建图

如果直接建图就是 $O(n^2)$ 的。

我们由于只用判断联通块个数和是否合法，故采用带权并查集（边权代表是否和父亲点颜色一致）。

我们按右端点从大到小排序后。依次枚举建图，如果**遍历过的区间的左端点**被包含在本次区间内，就说明该区间和本区间有交集。所以我们合并时就可以把遍历过的区间视作一个点。把这些点合并即可。

依次建图会合并有很多在**同一联通块内**且**相对颜色一致**的点。时间复杂度就花在了这。

那如何处理呢？

可以把这些点拿一个代表点出来，之后用这个代表点合并。

由于我们每次操作都会合并一个区间的点，我们就可以将该区间的点都合并为一整个区间。下次合并时，把有交集的区间拿出来，只和他们的代表元素合并即可。

我们可以利用**颜色块均摊**（也称**珂朵莉树**）来维护。

**注意**：我们使用珂朵莉树合并时，需要判断该区间是否有元素，无元素时不能合并（我是用了 set 来判断，即代码里的 `hav`）。

使用**颜色块均摊**，时间复杂度为 $O(n\log n)$。

:::success[code]
```
//#pragma GCC optimize(1,2,3,"Ofast","inline")
#include<bits/stdc++.h>
#define fi first
#define se second
#define pi pair<int,int>
#define lg(x) (31-__builtin_clz(x))
typedef long long ll;
using namespace std;
const int N=2e6+100;
const int mod=1e9+7;
int n;
pi a[N];
struct inter{
	int l,r,id;
	bool operator<(const inter &X)const{
		if(l==X.l) return r<X.r;
		return l<X.l;
	}
};
set<int> hav;
set<inter> st;
int f[N];
bool w[N];
int col[N];
bool vis[N];
bool ok=true;
bool live(int l,int r){
	return hav.lower_bound(l)!=hav.upper_bound(r);
}
ll qmi(ll x,ll y){
	ll res=1;
	while(y){
		if(y&1) res=res*x%mod;
		x=x*x%mod; y>>=1;
	}
	return res;
}
int find(int x){
	if(x==f[x]) return x;
	find(f[x]);
	w[x]^=w[f[x]];
	f[x]=f[f[x]];
	return f[x];
}
void merge(int u,int v){
	int x=find(u),y=find(v);
	if(x^y){
		w[x]=w[u]^w[v]^1;
		f[x]=y;
	}else ok&=((w[u]^w[v]));
}
auto split(int x){
	auto it=st.lower_bound({x,0,0});
	if(it->l==x) return it;
	it--;
	int l=it->l,r=it->r,id=it->id;
	st.erase(it);
	st.insert({l,x-1,id});
	return st.insert({x,r,id}).fi;
}
void insert(int x,int id){
	auto R=split(x+1),L=split(x);
	st.erase(L,R);
	st.insert({x,x,id});
}
void update(int l,int r,int x){
	auto R=split(r+1),L=split(l);
	int per=0;
	for(auto it=L;it!=R;it++){
		if(!live(it->l,it->r)) continue;
		merge(x,it->id);
		per=it->id;
	}
	if(per){
		st.erase(L,R);
		st.insert({l,r,per});
	}
	insert(l,x);
	hav.insert(l);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i].fi>>a[i].se;
	sort(a+1,a+1+n,[](pi x,pi y){
		return x.se>y.se;
	});
	for(int i=1;i<=n;i++) f[i]=i;
	st.insert({1,n,0});
	for(int i=1;i<=n;i++)
		update(a[i].fi,a[i].se,i);
	if(!ok) return cout<<0,0;
	int cnt=0;
	for(int i=1;i<=n;i++) if(find(i)==i) cnt++;
	cout<<qmi(2,cnt);
	return 0;
}
```
:::
