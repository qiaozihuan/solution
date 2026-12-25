# Dirichlet 卷积

Dirichlet 卷积式子如下，这个式子非常重要。

$$(f*g)(n)=\sum_{d\mid n}f(d)g(\dfrac{n}{d})$$

# 筛法过程（算法介绍）

设 $s(n)=\sum_{i=1}^n f(i)$，$f$ 和 $g$ 均为积性函数，尝试推以下式子。

$$\sum_{i=1}^n (f*g)(i)=\sum_{i=1}^n\sum_{d\mid i}f(d)g(\dfrac{i}{d})=\sum_{d=1}^n g(d)\sum_{i=1}^{\lfloor\frac{n}{d}\rfloor}f(i)=\sum_{d=1}^n g(d)S(\lfloor\frac{n}{d}\rfloor)$$

又可以继续用以上式子推出 $S(n)=\dfrac{\sum_{i=1}^n (f*g)(i)-\sum_{d=2}^n g(d)S(\lfloor\frac{n}{d}\rfloor)}{g(1)}$。

$\sum_{d=2}^n g(d)S(\lfloor\frac{n}{d}\rfloor)$ 显然可以整除分块。

如果你能快速的求 $f*g$ 的前缀和，求 $g$ 的前缀和，你就可以用以上式子快速的求 $S(n)$。

我们可以选择一个阈值 $B$，预处理 $1$ 到 $B$ 的 $f$ 的前缀和来直接回答。

注意，递归时需要加个记忆化（用哈希表）。

如果要求 $\mu$ 的前缀和，我们可以注意到 $\mu∗I=\epsilon$。

$I$ 的前缀和与 $\epsilon$ 的前缀和都好求，于是 $\mu$ 就做出来了。

如果要求 $\varphi$ 的前缀和，我们可以注意到 $\varphi∗I=id$。

$I$ 的前缀和与 $id$ 的前缀和都好求，于是 $\varphi$ 就做出来了。

# 正确性证明

此时可以证明 $B=n^{\frac{2}{3}}$ 时，单次询问的时间复杂度是 $O(n^{\frac{2}{3}})$ 的。

$$O(\sum_{i=1}^{\lfloor\frac{n}{B}\rfloor} \sqrt{\dfrac{n}{i}})=O(n^{\frac{2}{3}})$$

# 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int sm[1000010],sp[1000010];
bitset<1000010>isprime;
#define mod 999983
struct node{
	vector<pair<int,int> >h[mod+2];
	inline void insert(int x,int v){
		int m=x%mod;
		for(int i=0;i<h[m].size();i++)
			if(h[m][i].first==x){
				h[m][i].second=v;
				return;
			}
		h[m].push_back({x,v});
	}
	inline bool count(int x){
		int m=x%mod;
		for(int i=0;i<h[m].size();i++)
			if(h[m][i].first==x) return 1;
		return 0;
	}
	inline int ask(int x){
		int m=x%mod;
		for(int i=0;i<h[m].size();i++)
			if(h[m][i].first==x) return h[m][i].second;
		return 0;
	}
}H1,H2;
inline int get_miu(int x){
	if(x<=1000000) return sm[x];
	if(H1.count(x)) return H1.ask(x);
	int ans=1;
	for(int l=2,r=1;l<=x;l=r+1){
		r=(x/(x/l));
		ans-=(r-l+1)*get_miu(x/l);
	}
	H1.insert(x,ans);
	return ans;
}
inline int get_phi(int x){
	if(x<=1000000) return sp[x];
	if(H2.count(x)) return H2.ask(x);
	int ans=x*(x+1)/2;
	for(int l=2,r=1;l<=x;l=r+1){
		r=(x/(x/l));
		ans-=(r-l+1)*get_phi(x/l);
	}
	H2.insert(x,ans);
	return ans;
}
void solve(){
	int x;
	cin>>x;
	cout<<get_phi(x)<<" "<<get_miu(x)<<"\n";
}
signed main() {
    ios::sync_with_stdio(0);
	for(int i=1;i<=1000000;i++) sm[i]=1,sp[i]=i;
	for(int i=2;i<=1000000;i++){
		if(!isprime[i]){
			sm[i]=-1,sp[i]=i-1;
			for(int j=2;i*j<=1000000;j++){
				isprime[i*j]=1;
				if(j%i==0) sm[i*j]=0;
				else sm[i*j]*=-1;
				sp[i*j]=sp[i*j]/i*(i-1);
			}
		}
	}
	for(int i=1;i<=1000000;i++) sm[i]+=sm[i-1],sp[i]+=sp[i-1];
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```
