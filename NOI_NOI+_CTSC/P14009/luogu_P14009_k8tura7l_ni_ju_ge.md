## 思路
考虑一个经典的莫反：

$$\sum_{i=1}^{n}\sum_{j=1}^m [\gcd(i,j)=1]=\sum_d \mu(d) \lfloor\dfrac{n}{d}\rfloor \lfloor\dfrac{m}{d}\rfloor$$

推广到 $r-l+1$ 元即得：

$$f(l,r)=\sum_d \mu(d)\prod_{i=l}^r\lfloor \dfrac{a_i}{d}\rfloor$$

那么题目所求即为

$$\sum_{l=1}^n\sum_{r=l}^n\sum_d \mu(d)\prod_{i=l}^r\lfloor \dfrac{a_i}{d}\rfloor$$

所有子段乘积之和使用线段树是好维护的，并且 $\lfloor \dfrac{a_i}{d}\rfloor$ 的变化次数是 $O(\sqrt V)$ 的，维护每个 $d$ 时变化的 $a_i$，直接依次求和就是 $O(n\sqrt V \log n)$，对于有很多个 $a_i$ 的 $d$，直接暴力重构可以做到 $O(n\sqrt{V\log n})$。
## 代码
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define ri register int
#define ld long double
#define stg string
#define Cn const
using namespace std;
int read() {
    int r=0,flag=1;char c = getchar();
    while(c<'0'||c>'9') {if(c=='-') flag=-1;c=getchar();}
    while(c<='9'&&c>='0') {r=(r<<1)+(r<<3)+(c-'0');c=getchar();}
    return r*flag;
}
Cn int N=7e4+5,B=4000;
Cn ll mod=998244353;
struct seq {
	ll ans,pre,suf,sm;
	seq operator +(Cn seq &x) Cn {
		return {((ans+x.ans)%mod+(suf*x.pre)%mod)%mod,(pre+(sm*x.pre)%mod)%mod,((x.sm*suf)%mod+x.suf)%mod,(sm*x.sm)%mod};
	}
};
ll b[N],a[N],n;
ll ans;
struct sgt {
	seq dat[N<<2];
	void bd(int pos,int l,int r) {
		if(l==r) {
			ll v=a[l]%mod;
			dat[pos]=(seq){v,v,v,v};
			return;
		}
		int mid=l+r>>1;
		bd(pos*2,l,mid);bd(pos*2+1,mid+1,r);
		dat[pos]=dat[pos*2]+dat[pos*2+1];
	}
	void mdf(int pos,int l,int r,int G,ll K) {
		if(l>G||r<G) return;
		if(l==r) {
			ll v=K%mod;
			dat[pos]=(seq){v,v,v,v};
			return;
		}
		int mid=l+r>>1;
		mdf(pos*2,l,mid,G,K);mdf(pos*2+1,mid+1,r,G,K);
		dat[pos]=dat[pos*2]+dat[pos*2+1];
	}
} tr;
bool vis[N+5];ll p[N+5],mu[N+5],cnt;
void init() {
	mu[1]=1;
	for(int i=2;i<=N;i++) {
		if(!vis[i]) p[++cnt]=i,mu[i]=-1;
		for(int j=1;i*p[j]<=N;j++) {
			int m=i*p[j];vis[m]=1;
			if(i%p[j]==0) {mu[m]=0;break;
			} else mu[m]=-mu[i];
		}
	}
}
vector<int> q[N];
int main() {init();
	n=read();
	for(int i=1;i<=n;i++) b[i]=read()%mod;
	for(int i=1;i<=n;i++) {
		for(int l=1,r;l<=b[i];l=r+1) {
			r=b[i]/(b[i]/l);
			q[l].push_back(i);
		}
        q[b[i]+1].push_back(i);
	}
	for(int i=1;i<N;i++) {
		if(i==1||q[i].size()>B) {
			for(int j=1;j<=n;j++) a[j]=(b[j]/i);
			tr.bd(1,1,n);
			ans=((ans+mu[i]*tr.dat[1].ans)%mod+mod)%mod;
		} else {
			for(auto pos:q[i]) tr.mdf(1,1,n,pos,b[pos]/i);
			ans=((ans+mu[i]*tr.dat[1].ans)%mod+mod)%mod;
		}
	}
	cout<<ans%mod;
}
```
