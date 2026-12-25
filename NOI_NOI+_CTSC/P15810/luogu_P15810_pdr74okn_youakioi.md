显然，当数组存在逆序对时，交换的两个数一定是一个逆序对，因为你交换顺序对还会增加答案。

所以我们考虑交换两个数 $i,j,i>j$，对答案的贡献是多少：$1+\sum _{k=j+1}^{i-1} [a_i\le a_k<a_j]+[a_i<a_k\le a_j]$，其中 $[P]$ 在 $P$ 成立时为 $1$，否则为 $0$。

上面那个式子应该不难理解：$a_k<a_j$ 时算一次，$a_k>a_i$ 时算一次。

考虑 $i,j$ 什么时候最优，换种说法，我们发现当 $i'>i$，且 $a_{i'}\le a_i$，此时 $a_{i'}$ 更优。所以最终更优的 $i$ 满足 $a_{i'}>a_i$，也就是说 $i$ 是后缀 $\min$，同理，$j$ 应是前缀 $\max$。

那么将所有 $i,j$ 找出来并排序后，$a_i,a_j$ 应该都是单调的。所以我们考虑一个 $k$ 能对什么 $(i,j)$ 有贡献，此时的 $i$ 对应的是一个区间，$j$ 也是一个区间。将这个区间对拍到二维上，也就是一个矩阵，最终要求的其实就是贡献最大的点，扫描线即可。

对于没有逆序对的情况，看有没有相邻的相同数，有就交换这两然后答案为 $0$，没有就只能随便交换两个相邻的，答案为 $1$。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N=1e5+10,inf=1e18;
struct node{
	int id,k;
	inline bool operator<(const node &x)const{
		return k<x.k;
	} 
}b[N],c[N];
struct Node{
	int i,l,r,op;
	inline bool operator<(const Node&x)const{
		return i<x.i;
	}
}l[N<<2];
struct sgm_t{
	struct sgm{
		int tag,maxn;
	}t[N<<2];
	inline void jf(int k,int p){
		t[k].maxn+=p;
		t[k].tag+=p;
	}
	inline void spread(int k){
		if(t[k].tag){
			jf(k<<1,t[k].tag);
			jf(k<<1|1,t[k].tag);
			t[k].tag=0;
		}
	}
	void add(int k,int l,int r,int L,int R,int p){
		if(l>R||L>r) return;
		if(l<=L&&R<=r){
			jf(k,p);
			return;	
		}
		spread(k);
		int mid=(L+R)>>1;
		add(k<<1,l,r,L,mid,p);
		add(k<<1|1,l,r,mid+1,R,p);
		t[k].maxn=max(t[k<<1].maxn,t[k<<1|1].maxn); 
	}
	int query(int k,int l,int r,int L,int R){
		if(l>R||L>r) return 0;
		if(l<=L&&R<=r) return t[k].maxn;
		spread(k);
		int mid=(L+R)>>1; 
		return max(query(k<<1,l,r,L,mid),query(k<<1|1,l,r,mid+1,R));
	}
}t1;
int n,a[N],f,cb,cc,m,d[N],e[N];
struct bit{
	int t[N];
	inline void add(int x){
		for(;x<=n;x+=x&(-x)) t[x]++;
	}
	inline int query(int x){
		int sum=0;
		for(;x;x-=x&(-x)) sum+=t[x];
		return sum;
	}
}t2;
inline void add(int li,int ri,int lj,int rj){
//	cout<<li<<' '<<rj<<endl;
	if(li>ri||lj>rj) return;
	l[++m]={li,lj,rj,1};
	l[++m]={ri+1,lj,rj,-1};
} 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i]; 
		if(a[i]<a[i-1]) f=1;
	}
	if(!f){
		for(int i=1;i<=n;i++) if(a[i]==a[i-1]) f=1;
		if(f) cout<<0<<endl;
		else cout<<1<<endl;
		return 0;
	}
	for(int i=1,mx=0;i<=n;i++) if(a[i]>mx) mx=a[i],b[++cb]={i,a[i]};
	for(int i=n,mi=inf;i>=1;i--) if(a[i]<mi) mi=a[i],c[++cc]={i,a[i]};
	sort(b+1,b+cb+1);
	sort(c+1,c+cc+1);
	for(int i=1;i<=n;i++){
		int lj=lower_bound(b+1,b+cb+1,node{0,a[i]})-b,ri=lower_bound(c+1,c+cc+1,node{0,a[i]})-c-1;
		if(lj<=cb&&b[lj].k>=a[i]&&ri&&c[ri].k<a[i]){
			lj=b[lj].id,ri=c[ri].id;
			add(lj,i-1,i+1,ri);
		}
		lj=upper_bound(b+1,b+cb+1,node{0,a[i]})-b,ri=upper_bound(c+1,c+cc+1,node{0,a[i]})-c-1;
		if(lj<=cb&&b[lj].k>a[i]&&ri&&c[ri].k<=a[i]){
			lj=b[lj].id,ri=c[ri].id;
			add(lj,i-1,i+1,ri);
		}
	}
	sort(l+1,l+m+1);
	int maxn=0;
	for(int i=1;i<=m;i++){
		int j=i;
		while(j<=m&&l[j].i==l[i].i) t1.add(1,l[j].l,l[j].r,1,n,l[j].op),j++;
		i=j-1;
		maxn=max(maxn,t1.t[1].maxn);
	}
	int ans=0;
	for(int i=1;i<=n;i++) d[i]=a[i];
	sort(d+1,d+n+1);
	for(int i=n;i>=1;i--){
		a[i]=lower_bound(d+1,d+n+1,a[i])-d;
		ans+=t2.query(a[i]-1);
		t2.add(a[i]);
	}
	cout<<ans-maxn-1<<endl;
	return 0;
} 
```
:::
