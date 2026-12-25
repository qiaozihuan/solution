省流：四只老哥过 $10^5$。

考虑查询 $[l,r]$ 相当与连点 $l-1$ 和 $r$ 的边，边的费用为 $\gcd_{l\le i\le r}a_i$，则确定数组 $b$，即使得 $0\sim n$ 的点连通，因为要求费用最小，故求最小生成树。

但我们肯定不能显式地把图建出来然后跑最小生成树算法，这样时间复杂度是不优的。考虑 prim 求最小生成树的过程，即每次选连接已选点与未选点的最小边。根据前后缀 $\gcd$ 的单调性，最小值肯定在最长的前后缀中取，且连 $0$ 和 $n$ 的边是必选的，故答案为
$$
\gcd_{1\le i\le n}a_i+\sum_{i=1}^n\min(\gcd_{1\le j\le i}a_j,\gcd_{i+1\le j\le n}a_j)
$$
考虑怎么动态维护这个东西。我们做过 [P4435](https://www.luogu.com.cn/problem/P4435)，所以我们知道一个经典 trick：如果变化后的 $\gcd$ 与变化前不同，则至多为变化前的一半，故考虑将相同的 $\gcd$ 的压缩，但此题每个点要取前后缀 $\gcd$ 的 $\min$，咋整？

考虑一个非常暴力的想法，维护一个三元组 $(p,r,c)$，$p,s$ 分别表示前后缀 $\gcd$，$c$ 表示前后缀分别为 $p,r$ 的数量，压缩这个东西是简单的，于是可以写出代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define first fi
#define second se
using namespace std;
const int maxn=1e5+10;
int n,q,a[maxn];
int gcd(int x,int y){
	int kx=__builtin_ctzll(x),ky=__builtin_ctzll(y);
	int k=min(kx,ky);
	y>>=ky;
	while(x){
		x>>=kx;
		int c=y-x;
		if(!c) break;
		kx=__builtin_ctzll(c);
		if(x<y) y=x;
		x=abs(c);
	}
	return y<<k;
}
struct node{
	int l,r;
	vector<array<int,3>> f;
	int gcd,res;
}tr[4*maxn];
node operator+(node L,node R){
	node rt;
	rt.l=L.l; rt.r=R.r; rt.res=0;
	rt.gcd=gcd(L.gcd,R.gcd);
	vector<array<int,3>> tmp;
	for(int i=0;i<L.f.size();i++) tmp.push_back({L.f[i][0],gcd(L.f[i][1],R.gcd),L.f[i][2]});
	tmp.push_back({L.gcd,R.gcd,1});
	for(int i=0;i<R.f.size();i++) tmp.push_back({gcd(R.f[i][0],L.gcd),R.f[i][1],R.f[i][2]});
	int cur=-1;
	for(int i=0;i<tmp.size();i++){
		if(cur==-1||rt.f[cur][0]!=tmp[i][0]||rt.f[cur][1]!=tmp[i][1]) rt.f.emplace_back(tmp[i]),cur++;
		else rt.f[cur][2]+=tmp[i][2];
	}
	for(int i=0;i<rt.f.size();i++) rt.res+=min(rt.f[i][0],rt.f[i][1])*rt.f[i][2];
	return rt;
}
void pushup(int id){
	tr[id]=tr[id<<1]+tr[id<<1|1];
}
void build(int id,int l,int r){
	tr[id].l=l; tr[id].r=r;
	if(l==r){
		tr[id].gcd=a[l];
		tr[id].f.clear();
		tr[id].res=a[l];
		return;
	}
	int mid=(l+r)>>1;
	build(id<<1,l,mid); build(id<<1|1,mid+1,r);
	pushup(id);
}
void modify(int id,int x,int k){
	if(tr[id].l==tr[id].r){
		tr[id].gcd=k;
		tr[id].f.clear();
		tr[id].res=k;
		return;
	}
	int mid=(tr[id].l+tr[id].r)>>1;
	if(x<=mid) modify(id<<1,x,k);
	else modify(id<<1|1,x,k);
	pushup(id);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	//freopen(".in","r",stdin);
	//freopen*".out","w",stdout);
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	build(1,1,n);
	cout<<tr[1].gcd+tr[1].res<<endl;
	while(q--){
		int x,k;
		cin>>x>>k;
		modify(1,x,k);
		cout<<tr[1].gcd+tr[1].res<<endl;
	}
 	return 0;
}
```
分析一下时间复杂度，计算 $\gcd$ 是 $\log V$ 的，合并是 $\log^2 V$ 的，单点修改是 $\log n$ 的，于是总时间复杂度为
$$
O(n\log^3V+q\log n\log^3 V)
$$
直接信仰提交，无需卡常，轻松通过。
