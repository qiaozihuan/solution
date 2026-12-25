首先看到题将题转化为原序列与相反数的序列匹配，不难想到要分治。

考虑对 $[L,R)$ 计算跨中点的的贡献。当中心在 $mid$ 左侧时记当前字符串中心为 $mid-d$，即整个串为 $[mid-m-d,mid-d-1],[mid-d,mid-d+m-1]$，这两个串匹配。

我们 $mid-m$ 与 $mid$ 开头的 $lcs$，再找 $mid-m-1$ 与 $mid-1$ 的 $lcp$，不难发现，要求即为 $[-d,m-1-d]\subseteq[-lcs,lcp-1]$，解不等式可得 $d\in [m-lcp,lcs]$，保证不出边界与跨过中点即可。

中心在 $mid$ 右边同理。

时间复杂度 $O(n\log^2 n)$。

:::success[code]
```cpp
const int mod1=1e9+97,N=5e5+5,B=131;
ll h1[N],h2[N],pw[N];
ll a[N],b[N];
int n;
ll ans=0;
inline bool chk(int l,int r,int len){
	return (h1[l+len-1]-h1[l-1]*pw[len]%mod1+mod1)%mod1==(h2[r+len-1]-h2[r-1]*pw[len]%mod1+mod1)%mod1;
}
inline int lcpab(int i,int j,int mx){
	if(mx<=0) return 0;
	int l=0,r=min(n-max(i,j)+1,mx),res=0;
	while(l<=r){
		int mid=l+r>>1;
		if(chk(i,j,mid)) l=mid+1,res=mid;
		else r=mid-1;
	}
	return res;
}
inline int lcsab(int i,int j,int mx){
	if(mx<=0) return 0;
	int l=0,r=min({i,j,mx}),res=0;
	while(l<=r){
		int mid=l+r>>1;
		if(chk(i-mid+1,j-mid+1,mid)) l=mid+1,res=mid;
		else r=mid-1;
	}
	return res;
}
inline void solve(int l,int r){
	if(r-l<2) return;
	int mid=l+r>>1;
	For(m,1,mid-l){
		int lcp=lcpab(mid-m,mid,m),lcs=lcsab(mid-m-1,mid-1,m);
		int hi=min({m-1,lcs,mid-m-l}),lo=max({0,m-lcp,mid+m-r});
		if(hi>=lo)ans+=hi-lo+1;
	}
	For(m,1,r-mid-1){
		int lcp=lcpab(mid,mid+m,m),lcs=lcsab(mid-1,mid+m-1,m);
		int hi=min({m-1,lcs,mid-l}),lo=max({1,m-lcp,mid+2*m-r});
		if(hi>=lo)ans+=hi-lo+1;
	}
	solve(l,mid),solve(mid,r);
}
void MAIN(){
	cin>>n;
	For(i,1,n)  cin>>a[i],b[i]=-a[i];
	For(i,1,n){
		b[i]+=500000;a[i]+=500000;
		h1[i]=(1ll*h1[i-1]*B%mod1+a[i])%mod1;
		h2[i]=(1ll*h2[i-1]*B%mod1+b[i])%mod1;
		// cout<<h1[i]<<" "<<h2[i]<<endl;
	}
	ans=0;
	solve(1,n+1);
	cout<<ans<<endl;
}
```
:::
