先二维转一维，点 $(x,y)$ 变成从 $y$ 到 $x$ 的区间，询问矩形同理。于是查询转换为：询问 $l,r$ 内
线段最短长度。

我们维护一棵线段树，用于查询右端点在一个区间内的线段的最短长度。由于要单点删，我们对线段树每个叶子开个 set。查询 $l,r$ 时，我们找出左端点在本区间内的最小右端点 $R$，答案就是线段树上查 $[R,r]$。正确性显然。

时间复杂度线性对数，代码容易实现：

```cpp
/*

		2025.10.12

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define fi first
#define se second
#define pb push_back
using namespace std;
typedef pair<int,int>P;
const int MAXN=500005,MAXN2=505,mod=1e9+7,inf=0x3f3f3f3f;
int n,m,x[MAXN],y[MAXN],lst;
struct sg{
	struct node{
		int l,r,w;
		multiset<int>a;
	}tree[MAXN*4];
	void build(int x,int l,int r){
		tree[x].l=l,tree[x].r=r;tree[x].w=inf;
		if(l==r)return ;
		int mid=(l+r)>>1;
		build(x*2,l,mid);
		build(x*2+1,mid+1,r);
	}
	void add(int x,int l,int t){
		if(tree[x].l==tree[x].r){
			tree[x].a.insert(t),tree[x].w=min(tree[x].w,t);
			return ;
		}
		int mid=(tree[x].l+tree[x].r)>>1;
		if(l<=mid)add(x*2,l,t);
		else add(x*2+1,l,t);
		tree[x].w=min(tree[x*2].w,tree[x*2+1].w);
	}
	void del(int x,int l,int t){
		if(tree[x].l==tree[x].r){
			tree[x].a.erase(tree[x].a.lower_bound(t));
			if(tree[x].a.empty())tree[x].w=inf;
			else tree[x].w=*tree[x].a.begin();
			return ;
		}
		int mid=(tree[x].l+tree[x].r)>>1;
		if(l<=mid)del(x*2,l,t);
		else del(x*2+1,l,t);
		tree[x].w=min(tree[x*2].w,tree[x*2+1].w);
	}
	int ask(int x,int l,int r){
		if(tree[x].l>=l&&tree[x].r<=r)return tree[x].w;
		int mid=(tree[x].l+tree[x].r)>>1,ans=inf;
		if(l<=mid)ans=min(ans,ask(x*2,l,r));
		if(r>mid)ans=min(ans,ask(x*2+1,l,r));
		return ans;
	}
}tr1,tr2;

signed main(){
	ios::sync_with_stdio(0);cin.tie(nullptr);
	cin>>n>>m;tr1.build(1,1,n);tr2.build(1,1,n);
	for(int i=1;i<=n;i++){
		cin>>x[i]>>y[i];
		tr1.add(1,x[i],x[i]-y[i]);tr2.add(1,y[i],x[i]);
	}
	while(m--){
		char tmp;int l,r,id;
		cin>>tmp;
		if(tmp=='Q'){
			cin>>r>>l;l^=lst,r^=lst;
			int t=tr2.ask(1,r,n);
			if(t>l)cout<<(lst=0)<<"\n";
			else cout<<(lst=tr1.ask(1,t,l))<<"\n";
		}
		else{
			cin>>id>>l>>r;id^=lst,l^=lst,r^=lst;
			tr1.del(1,x[id],x[id]-y[id]);tr2.del(1,y[id],x[id]);
			x[id]=l,y[id]=r;
			tr1.add(1,l,l-r);tr2.add(1,r,l);
		}
	}
	return 0;
}
```
