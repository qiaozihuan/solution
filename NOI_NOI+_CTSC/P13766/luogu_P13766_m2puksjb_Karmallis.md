注意到我们每求完一次区间带权中位数之后就会把整个区间推平，所以这个操作变得没有什么含金量。

具体地来说，我们考虑使用 ODT + 树状数组维护：

- 对于操作 `1`，在树状数组上执行区间加并且在 ODT 上 `split` 出一个新的颜色段。

- 对于操作 `2`，直接暴力遍历并删除颜色段并使用排序 `vector` 求出答案。

由于所有操作新增的颜色段都是 $O(1)$ 量级的，而我们平均对每个颜色段进行操作的复杂度是 $O(\log n)$，因此总时间复杂度应当是 $O((n+q)\log n)$，空间线性。

::::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;using ll=long long;using ull=unsigned long long;using uint=unsigned int;mt19937_64 rnd(time(0));
#define lowbit(x) ((x)&-(x))

template<int N> struct fenwick_tree{
	ll a[N];
	fenwick_tree(){
		memset(a,0,sizeof(a));
	}
	void add(int l,int r,ll k){
		for(l=l;l<N;l+=lowbit(l)) a[l]+=k;
		for(r++;r<N;r+=lowbit(r)) a[r]-=k;
	}
	ll operator[] (int x) const{
		ll res=0;
		for(;x;x-=lowbit(x)) res+=a[x];
		return res;
	}
};

constexpr int N=3e5+9,inf=0x3f3f3f3f;
ll n,m,a[N],b[N];
map<int,int> tr={{-inf,inf}}; //[l,r]
fenwick_tree<N> ftr;

void split(int x){
	auto it=prev(tr.upper_bound(x));
	if(it->first==x) return;
	tr[x]=it->second,it->second=x-1;
}

void add(int l,int r,ll k){
	split(l),split(r+1);
	ftr.add(l,r,k);
}

ll assign(int l,int r){
	static vector<pair<ll,ll>> al; //[val,weight]
	al.clear();
	split(l),split(r+1);
	for(auto it=tr.find(l);it->first<=r;it=tr.erase(it)){
		al.emplace_back(ftr[it->first],b[it->second]-b[it->first-1]);
		add(it->first,it->second,-ftr[it->first]);
	}
	sort(al.begin(),al.end());
	ll ss=0,ts=0;
	for(auto [x,k]:al) ss+=k;
	for(auto [x,k]:al){
		if((ts+=k)*2<ss) continue;
		ftr.add(l,tr[l]=r,x);
		return x;
	}
	abort();
}

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1,x;i<=n;i++){
		cin>>x;
		assign(i,i);
		add(i,i,x);
	}
	for(int i=1;i<=n;i++) cin>>b[i],b[i]+=b[i-1];
	for(int i=1,opt,l,r,k;i<=m;i++){
		cin>>opt>>l>>r;
		if(opt==1){
			cin>>k;
			add(l,r,k);
		}
		else{
			cout<<assign(l,r)<<'\n';
		}
	}
	return 0;
}
```

::::
