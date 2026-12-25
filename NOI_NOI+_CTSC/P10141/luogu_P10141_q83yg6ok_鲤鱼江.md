朴素不难做到 $O(n^4)$，优化是困难的。

直觉上，$[l,r]$ 在合并完成后其权值大小就已经确定，而最后留下来的编号不管是什么，都不影响接下来的合并。

所以定位最后留下来的数在哪个区间比算每个数留到最后的概率更容易。

也就是说，我们用 $f_{l,r}$ 表示最后留下来的数在 $[l,r]$ 内的概率，那直接朴素就可以做到 $O(n^3)$。

注意到转移到 $f_{l,r}$ 的只有 $f_{l,*}$ 和 $f_{*,r}$，使用前缀和优化 DP 可以做到 $O(n^2)$。

具体地，设 $R_{l,r}$ 为最小的 $k$ 使得 $sum_{l,r}\le sum_{r+1,k}$，$L_{l,r}$ 是最大的 $k$ 使得 $sum_{k,l-1}>sum_{l,r}$。

直接存一下 $\frac{f_{l,r}}{r-l}$ 的前缀和就好转移了。

令 $s_{n+1}=s_0=\inf$ 可以减少一些 corner cases，想一下我们开了哪些数组。

两个前缀和数组，$L,R$，以及 DP 数组 $f_{l,r}$ 五个数组，空间有点小炸。

滚掉 $L,R$，变成一维的就好了。

你写的时候会发现一个小问题，我们怎么维护前缀和数组？

我们用到的前缀和数组，比如 $s_{x,y}$，肯定都是 $y-x>r-l$ 的，所以 $O(1)$ 更新就好啦。

具体可以看代码，$sumL$ 表示固定左端点做 $f$ 的后缀和，$sumR$ 是固定右端点做 $f$ 的前缀和。

稍微有点细节，如果捋清楚了还挺好写的。

```cpp
#include<bits/stdc++.h>

using namespace std;

const int inf=6e8;
const int N=5e3+10;
const int mod=1e9+7;
struct modint {
    int val;
    static int norm(const int& x) { return x < 0 ? x + mod : x; }
    modint inv() const {
        int a = val, b = mod, u = 1, v = 0, t;
        while (b > 0) t = a / b, swap(a -= t * b, b), swap(u -= t * v, v);
        return modint(u);
    }
    modint expow(int y){
    	modint res=1,x=val;
    	for(;y;y>>=1,x*=x) if(y&1) res*=x;
    	return res;
	}
    modint() : val(0) {}
    modint(const int& m) : val(norm(m)) {}
    modint(const long long& m) : val(norm(m % mod)) {}
    modint operator-() const { return modint(norm(-val)); }
    modint& operator+=(const modint& o) { return val = (1ll * val + o.val) % mod, *this; }
    modint& operator-=(const modint& o) { return val = norm(1ll * val - o.val), *this; }
    modint& operator*=(const modint& o) { return val = static_cast<int>(1ll * val * o.val % mod), *this; }
    modint operator-(const modint& o) const { return modint(*this) -= o; }
    modint operator+(const modint& o) const { return modint(*this) += o; }
    modint operator*(const modint& o) const { return modint(*this) *= o; }
	friend std::ostream& operator<<(std::ostream& os, const modint a) { return os << a.val; }
}f[N][N],sumL[N][N],sumR[N][N],inv[N];
int L[N],R[N],n,a[N],s[N];

int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;s[0]=a[0]=a[n+1]=inf;f[1][n]=1; 
	for(int i=1;i<=n;++i){cin>>a[i];s[i]=s[i-1]+a[i];}
	s[n+1]=s[n]+inf;for(int i=1;i<=n;++i) R[i]=n+1;
	for(int i=1;i<=n;++i) inv[i]=modint(i).inv();
	sumL[1][n]=sumR[1][n]=inv[n-1];
	for(int len=n-1;len;--len){
		for(int l=1;l<=n-len+1;++l){
			int r=l+len-1;while(s[r]-s[l-1]<s[l-1]-s[L[r]]) ++L[r];
			while(s[r]-s[l-1]<=s[R[l]-1]-s[r]) --R[l];
			//f[l][*]->f[l][r]
			f[l][r]+=sumL[l][r+1]-sumL[l][R[l]];
			//f[*][r]->f[l][r]
			f[l][r]+=sumR[l-1][r]-sumR[L[r]][r];
			//转移前缀和数组 
			sumL[l][r]=sumL[l][r+1]+f[l][r]*inv[len-1];
			sumR[l][r]=sumR[l-1][r]+f[l][r]*inv[len-1]; 
		}
	}
	for(int i=1;i<=n;++i) cout<<f[i][i]<<'\n';
	return 0;
}
```
