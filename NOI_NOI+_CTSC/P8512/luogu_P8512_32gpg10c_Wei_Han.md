好题。

容易将问题转化为二维数点，横轴为时间，纵轴为序列，每个询问即二维平面上的矩形和。

那我们横着扫一遍时间维，即给定的所有操作，然后维护全局历史和，区间覆盖就好了，查询时差分一下版本即可。区间覆盖可以颜色段均摊，ODT 可以简单维护，然后每次覆盖只需要令开一个 BIT 维护每个时间的全局和即可，复杂度 $O(n\log^2 n)$。

```cpp
const ll N=1e6+5,M=2e4+5;
ll n,m,q,ans[N];
struct node
{
	ll l,r,k,id;
	inline bool operator <(const node a)const
	{
		return r<a.r;
	}
}b[N],a[N];
set<node> st;
struct BIT
{
	ll bit[N];
	inline void upd(ll i,ll k){if(!i) return;for(;i<=n;i+=lowbit(i)) bit[i]+=k;}
	inline ll ask(ll i){if(!i) return 0;ll ans=0;for(;i;i-=lowbit(i)) ans+=bit[i];return ans;}
}bt;
inline void spilt(set<node>::IT it,ll x)
{
	ll l=it->l,r=it->r,k=it->k,id=it->id;
	if(x<l||x>=r) return;
	st.erase(it),st.insert({l,x,k,id}),st.insert({x+1,r,k,id});
}
inline void Insert(ll l,ll r,ll k,ll i)
{
	set<node>::IT it1= st.lower_bound({0,l-1,0,0});spilt(it1,l-1);
	set<node>::IT it2= st.lower_bound({0,r,0,0});spilt(it2,r);
	it1=st.lower_bound({0,l,0,0});
	it2=st.lower_bound({0,r+1,0,0});
	for(set<node>::IT it=it1;it!=it2;)
	{
		set<node>::IT j=it;it++;
		bt.upd(j->id,-((j->r)-(j->l)+1)*(j->k));
		st.erase(j);
	}
	bt.upd(i,(r-l+1)*k);
	st.insert({l,r,k,i});
}
signed main(){
	read(n,m,q);
	fo(1,i,n) read(b[i].l,b[i].r,b[i].k);
	fo(1,i,q) read(a[i].l,a[i].r),a[i].id=i;
	sort(a+1,a+1+q,[&](node x,node y){return x.r<y.r;});
	st.insert({1,m,0,0});
	fo(1,i,q)
	{
		fo(a[i-1].r+1,j,a[i].r) Insert(b[j].l,b[j].r,b[j].k,j);
		ans[a[i].id]=bt.ask(a[i].r)-bt.ask(a[i].l-1);
	}
	fo(1,i,q) wr(ans[i]),pr;
	return 0;
}
```
