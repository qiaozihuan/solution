### Solution

记 $V=2^{63}$。首先一个简单的观察是 $a_i\sim \sqrt[k]V$，这是因为一个出现过的位有恰好 $\frac 12$ 的概率为 $1$，如果有远大于 $\sqrt[k]V$ 的位出现的话答案会直接爆掉。

据此可以直接爆搜线性基过掉 $k\ge 3$。

然后考虑 $k\le 2$。$k=1$ 直接拆位即可，然后考虑 $k=2$。

依然考虑拆位。若第 $i$ 位与第 $j$ 位同时为 $1$，则会产生 $2^{i+j}$ 的贡献。然后考虑求第 $i$ 位与第 $j$ 位同时为 $1$ 的概率，发现这直接保留每个数的第 $i$ 位与第 $j$ 位，然后建线性基类似做即可。

推而广之，可以做到 $O(n\log V+k\log^{k+1}V)$ 或更低。

关于输出，可以发现答案乘 $2$ 后一定是整数，输出时特判一下即可。

### Code

```cpp
bool Mst;
#include<bits/stdc++.h>
using namespace std;
using ui=unsigned int;
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using u128=__uint128_t;
using pii=pair<int,int>;
#define fi first
#define se second
constexpr int N=1e5+5;
int n,K,lim;ull a[N],ans;
struct LS{
	int L;ull p[64];
	LS(){
		L=0;
		for(int i=0;i<64;i++)p[i]=0;
	}
	LS(int _L){
		L=_L;
		for(int i=0;i<64;i++)p[i]=0;
	}
	inline void init(int _L){
		L=_L;
		for(int i=0;i<L;i++)p[i]=0;
	}
	inline ull& operator [](int i){return p[i];}
	inline const ull& operator [](int i)const{return p[i];}
	inline void ins(ull x){
		for(int i=L-1;i>=0;i--)
			if(x>>i&1){
				if(!p[i]){
					p[i]=x;
					break;
				}
				else x^=p[i];
			}
	}
	inline ull qry(){
		ull ans=0;
		for(int i=L-1;i>=0;i--)
			ans=max(ans,ans^p[i]);
		return ans;
	}
	inline ui rnk(){
		ui res=0;
		for(int i=0;i<L;i++)
			res+=!!p[i];
		return res;
	}
}L,_L;
ull b[64];
void dfs(int x,int sum){
	if(x==K){
		_L.init(K);
		for(int i=0;i<lim;i++)
			_L.ins(b[i]);
		if(_L.qry()==(1ull<<K)-1)
			ans+=1ull<<(sum-_L.rnk()+1);
		return;
	}
	for(int k=0;k<lim;k++){
		for(int i=0;i<lim;i++)
			b[i]^=(L[i]>>k&1)<<x;
		dfs(x+1,sum+k);
		for(int i=0;i<lim;i++)
			b[i]^=(L[i]>>k&1)<<x;
	}
}
bool Med;
int main(){
	cerr<<abs(&Mst-&Med)/1048576.0<<endl;
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>K;lim=63/K+1;
	L.init(lim);
	for(int i=1;i<=n;i++)cin>>a[i],L.ins(a[i]);
	dfs(0,0);
	if(ans&1)cout<<(ans>>1)<<".5\n";
	else cout<<(ans>>1)<<'\n';
	return 0;
}

```
