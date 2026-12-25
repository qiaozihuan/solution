这道题的两问还是比较不一样的。

### $T=1$

一个很显然的贪心就是对于 $s$ 的最高位 $x$，所有第 $x$ 位为 $0$ 的数异或 $s$，反之不异或。

询问离线记录 $p_{i,j}$ 表示最近的一个第 $i$ 位和第 $j$ 位不同的数的位置。

那么对于 $s$ 中为 $0$ 的位，就是区间 $\text{AND}$。

对于 $s$ 中为 $1$ 的位 $j$，必须满足每一个数的第 $j$ 位和第 $x$ 位都相同这一位才会是 $1$，即 $p_{x,j}<L$。

复杂度 $\mathcal O(n\log^2 V+q\log V)$。

### $T=2$

赛时想了很久贪心，但是其实这个感觉是没有什么很好的性质的。

同样的，$s$ 中为 $0$ 的位就是区间 $\text{OR}$，我们不考虑。

对于 $s$ 中为 $1$ 的位，每一个数 $a_i$ 中都会有一些位是 $0$，一些位是 $1$。记是 $0$ 的位是 $S$，为 $1$ 的是 $T$。

则对于每一个数我们相当于是可以选择 $\text{OR}$ 上 $S$ 中的每一位还是 $T$ 中的每一位。

考虑这样一件事情，我们设当前还是 $0$ 的位是 $G$，一个不太正确的贪心是我们对于每一个数，如果异或上 $s$，能让 $G$ 中的数变少的更多我们就异或，否则不异或。

我们发现每次 $G$ 的大小都至少会减半，也就是说我们至多只需要用 $\log\omega$ 个数就能让所有位都为 $1$。

否则的话我们可以直接 $2^{len}$ 枚举每个数是否异或。

复杂度 $\mathcal O(n\log V+q\log V\log\log V)$。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned ll
const int N=5e5+5;
int n,Q,_,pre[35][2],p[35][35][2][2];
ll a[N];
struct node{int l;ll t;int id;};
vector<node>qy[N];
namespace Sub_1{
	void solve(){
		ull ans(0);
		for(int op=1;op<=Q;++op){
			int l,r;ll t;
			scanf("%d%d%lld",&l,&r,&t);
			qy[r].push_back({l,t,op});
		}
		for(int i=1;i<=n;++i){
			ll v=a[i];
			for(int j=0;j<32;++j){
				pre[j][(v>>j)&1]=i;
				for(int k=0;k<j;++k)
					p[j][k][(v>>j)&1][(v>>k)&1]=i;
			}
			for(auto x : qy[i]){
				ull res(0);
				if(!x.t){
					for(int j=0;j<32;++j)
						if(pre[j][0]<x.l)res|=(1ll<<j);
					ans+=1ull*x.id*res;
					continue;
				}
				int h(0);
				for(int j=31;j>=0;--j)
					if((x.t>>j)&1){h=j;break;}
				res|=(1ll<<h);
				for(int j=0;j<32;++j){
					if(!((x.t>>j)&1)){
						if(pre[j][0]<x.l)res|=(1ll<<j);
						continue;
					}
					if(j==h)continue;
					if(max(p[h][j][0][1],p[h][j][1][0])<x.l)res|=(1ll<<j);
				}
				ans+=1ull*x.id*res;
			}
		}
		cout<<ans;
	}
}
namespace Sub_2{
	ull w[N];
	void solve(){
		ull ans(0);
		for(int op=1;op<=Q;++op){
			int l,r;ll t;
			scanf("%d%d%lld",&l,&r,&t);
			qy[r].push_back({l,t,op});
		}
		for(int i=1;i<=n;++i){
			ll v=a[i];
			for(int j=0;j<32;++j)
				pre[j][(v>>j)&1]=i;
			for(auto x : qy[i]){
				ull res(0);
				if(i-x.l+1>5){
					for(int j=0;j<32;++j)
						if((x.t>>j)&1)res|=(1ll<<j);
						else if(pre[j][1]>=x.l)res|=(1ll<<j);
					ans+=1ull*x.id*res;
					continue;
				}
				int len=0;
				for(int j=x.l;j<=i;++j)w[len++]=a[j];
				for(int s=0;s<(1<<len);++s){
					ull nw(0);
					for(int j=0;j<len;++j)
						if((s>>j)&1)nw|=(w[j]^x.t);
						else nw|=w[j];
					res=max(res,nw);
				}
				ans+=1ull*x.id*res;
			}
		}
		cout<<ans;
	}
}
int main(){
	scanf("%d%d%d",&_,&n,&Q);
	for(int i=1;i<=n;++i)
		scanf("%lld",&a[i]);
	if(_==1)Sub_1::solve();
	else Sub_2::solve();
	return 0;
}
```

::::
