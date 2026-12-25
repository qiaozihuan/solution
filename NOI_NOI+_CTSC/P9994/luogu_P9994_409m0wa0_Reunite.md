简单题。

## 一
---

对 $y_i$ 出现的次数进行根号分治，设阈值为 $B$。

对于修改操作，遍历所有出现次数 $\ge B$ 的 $y$，然后 $O(1)$ 修改。因为这样的 $y$ 最多只有 $\frac{n}{B}$ 种，这里的复杂度是 $O(\frac{nm}{B})$ 的。否则的话我们直接给 $x$ 打上标记。

对于询问操作，若询问的 $y\ge B$，则直接 $O(1)$ 输出答案。否则我们遍历所有询问的 $y$ 的点，用快速幂计算答案。这里的单次复杂度是 $O(B\log_2 V)$。$V$ 为值域。总复杂度是 $O(mB\log_2V)$。

这样的话就做完了，总时间复杂度 $O(\frac{nm}{B}+mB\log_2V)$，平衡复杂度可以做到 $O(m\sqrt{n\log_2V})$。

然后欧拉定理来算算指数就不说了。

## 二
---

接下来说说如何减小常数，如果你开两个 vector 来存对应的信息的话，不要存编号，而是用二元组记录下来，这样可以有效使得内存访问连续，可以减小超过一半的常数。实测 $B$ 取 $[80,200]$ 效率较为优秀。


```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#define ll long long
#define mod 1000000007
#define md 1000000006
using namespace std;

int n,m,B=80;
ll er[1000005];
int a[1000005];
ll ans[1000005];
ll mi[1000005];
int h[1000005];
int ind[1000005];
int xx[1000005];
int yy[1000005];
ll vv[1000005];
vector <pair <int,ll>> g[1000005];
vector <pair <int,ll>> f[1000005];

inline ll calc(ll x,int k){
	ll tmp=1;
	while(k){
		if(k&1) tmp=1ll*tmp*x%mod;
		x=1ll*x*x%mod;
		k>>=1;
	}
	return tmp;
}

class IO_helper{
private:
	static const int L = 1 << 16;
	char in_buf[L], *in_st, *out_st;

	char _getc(){
		if (in_st == out_st)
		{
			out_st = (in_st = in_buf) + fread(in_buf, 1, L, stdin);
			if (in_st == out_st) return EOF;
		}
		return *in_st++;
	}
public:
	template <typename IntType>
	IO_helper &operator>>(IntType &x){
		bool ok=0;
		char c; while ((c = _getc()) < '0' || c > '9')ok|=c=='-';
		for (x = 0; c >= '0' && c <= '9'; c = _getc())
			x = x * 10 + c - '0';
		x=(ok?-x:x);
		return *this;
	}
} IO;

int main(){
	IO>>n>>m;
	for(int i=1;i<=n;i++) IO>>xx[i]>>yy[i]>>vv[i],ind[yy[i]]++;
	er[0]=1;
	for(int i=1;i<=m;i++) er[i]=er[i-1]*2%md;
	for(int i=1;i<=n;i++){
		mi[i]=1;
		if(ind[yy[i]]>=B){
			g[xx[i]].emplace_back(make_pair(yy[i],vv[i]));
			(ans[yy[i]]+=vv[i])%=mod;
		}
		else f[yy[i]].emplace_back(make_pair(xx[i],vv[i]));
	}
	while(m--){
		int op,x;
		IO>>op>>x;
		if(op==1){
			for(int i=0;i<(int)g[x].size();i++){
				ans[g[x][i].first]=(ans[g[x][i].first]-g[x][i].second+mod)%mod;
				(g[x][i].second*=g[x][i].second)%=mod;
				ans[g[x][i].first]=(ans[g[x][i].first]+g[x][i].second)%mod;
			}
			h[x]++;
			mi[x]=er[h[x]];
		}
		else{
			if(ind[x]>=B) printf("%lld\n",ans[x]);
			else{
				ll s=0;
				for(int i=0;i<(int)f[x].size();i++)
					(s+=calc(f[x][i].second,mi[f[x][i].first]))%=mod;
				printf("%lld\n",s);
			}
		}
	}

	return 0;
}
```
