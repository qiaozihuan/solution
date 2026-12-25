显然问题可以拆分为水平和垂直两个独立的部分。  


* 考虑水平的贡献  
  发现什么时候贡献不是很好算，于是先加上所有水平贡献，考虑什么时候不贡献。  
  显然在某个为 $0$ 的数位于一行的第一个或最后一个时要减去他前面/后面的贡献，这部分是可以调和级数 $\mathcal{O}(n \log n)$ 时间计算的。
* 考虑垂直的贡献  
  对于一个 $w$，垂直的贡献是 $$\sum_p [S_p = 0] \cdot (S_{p+w} + S_{p-w})$$，我们可以构造 $$F(x) = \sum_{i=0}^{n-1} [S_{i+1} = 0] \cdot x^i$$，$$G(x) = \sum_{i=0}^{n-1} S_{n-i} \cdot x^i$$，然后我们考虑他们的卷积 $$H(x) = F(x) \cdot G(x)$$，其中 $$H_w = \sum_{i+j=w} [S_{i+1}=0] \cdot S_{n-j}$$。我们考虑这个式子的意义，注意到 $H_{n-w-1}$ 的贡献：$$\sum_{p} [S_p = 0] \cdot S_{p+w}$$，也就是一个为 $0$ 的数下一行的贡献，同样的，$H_{n+w-1}$ 的贡献：$$\sum_{p} [S_p = 0] \cdot S_{p-w}$$，就是一个为 $0$ 的数的上一行的贡献，所以对于 $w$，垂直部分的答案就是 $H_{n+w-1}+H_{n-w-1}$，由此我们可以通过多项式卷积 $\mathcal{O}(n \log n)$ 的计算这个部分。  
然后就是为什么 NTT 是可行的，NTT 的系数的一个并不严格的上界是 $n\times20$ 的，这显然远小于模数，因此卷积的系数就是真实的系数。

最后，上代码。（并不优雅的 NTT ）
~~~
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod = 998244353;
const ll g = 3;
const ll gi = 332748118;
ll qpow(ll x, ll k) {
    ll ret = 1, base = x;
    while (k) {
        if (k & 1) {
            ret = ret * base % mod;
        }
        base = base * base % mod;
        k >>= 1;
    }
    return ret;
}
void ntt(vector<ll>& a, int type, int len) {
    int l = 0;
    while ((1 << l) < len) {
        ++l;
    }
    for (int i = 0; i < len; ++i) {
        int j = 0;
        for (int k = 0; k < l; ++k) {
            if (i & (1 << k)) {
                j |= (1 << (l - 1 - k));
            }
        }
        if (i < j) {
            swap(a[i], a[j]);
        }
    }
    for (int mid = 1; mid < len; mid <<= 1) {
        ll Wn = qpow(type == 1 ? g : gi, (mod - 1) / (mid << 1));
        for (int i = 0; i < len; i += (mid << 1)) {
            ll w = 1;
            for (int j = 0; j < mid; ++j) {
                ll x = a[i + j];
                ll y = w * a[i + j + mid] % mod;
                a[i + j] = (x + y) % mod;
                a[i + j + mid] = (x - y + mod) % mod;
                w = w * Wn % mod;
            }
        }
    }
    if (type == -1) {
        ll inv_len = qpow(len, mod - 2);
        for (int i = 0; i < len; ++i) {
            a[i] = a[i] * inv_len % mod;
        }
    }
}
char mp[500009];
ll ans[500009];
vector<ll> ff,gg; 
int n,k,a[500009];
ll sum;
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>k;
    for(int i=1;i<=n;i++) {
    	cin>>mp[i];
    	a[i]=mp[i]-'0';
	}
	for(int i=1;i<=n;i++) {
		if(a[i]==0) {
			sum+=a[i-1]+a[i+1];//加上所有水平贡献
		}
	}
	for(int i=1;i<=n;i++) {
		for(int j=i;j<n;j+=i) {
			if(a[j]==0||a[j+1]==0) {
				ans[i]-=a[j]+a[j+1];//减去水平贡献
			}
		}
	} 
	ll sz=1;
	while(sz<=2*n+1) {
		sz*=2;
	}
	ff.assign(sz,0);
	gg.assign(sz,0);
	for(int i=1;i<=n;i++) {
		if(a[i]==0) {
			ff[i-1]=1;
		}
		gg[n-i]=a[i];
	}
	ntt(ff,1,sz);
	ntt(gg,1,sz);
	for(int i=0;i<sz;i++) {
		ff[i]=ff[i]*gg[i]%mod;//卷积计算垂直贡献
	}
	ntt(ff,-1,sz);
	for(int i=1;i<n;i++) {
		ans[i]+=ff[n-i-1]+ff[n+i-1];
	}
	sort(ans+1,ans+n+1);
	cout<<ans[n-k+1]+sum;
    return 0;
}
~~~
