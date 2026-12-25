一般。

区间 dp，$f_{i,j}$ 表示这个区间的数可否被操作到只剩一个数。

转移枚举 $3$ 个子区间表示这三个区间合并后的数作为选择的 $i,j,k$。

可以容易做到 $O(Tn^6)$。

设 $w(l,r)$ 表示 $[l,r]$ 的异或和。

考虑优化，设:

$g_{l,x}= \mathrm {arg}\min\limits_{r \geq l} \{ \exists p<k,p,k\in[l,r) ,f_{l,k}\ \mathrm{and} \ f_{k,r} \  \mathrm{and}\ ( w(l,k) \ \mathrm{xor}\ w(p,r) =x )\}$

可得：

$f_{l,r}= \mathrm{or} _{i=l+1}^{r} \{ [g_{l,s_r \ \mathrm{xor} \ s_{i-1}}<i] \}$

求 $g$ 不好求，考虑继续优化：

设 $h_{l,x}= \mathrm {arg}\min\limits_{r \geq l} \{ f_{l,r} \ \mathrm{and}\ w(l,r)=x \},q_{l,x}=\min\limits_{k \geq l} \{ h_{k,x}\}$。

对于 $h,q$ 是好求的，考虑如何求 $g$：

$g_{l,x}=\min\limits_{s=0}^{2^9-1}\{q_{h_{l,s}+1,s \ \mathrm{xor} \ x} \}$

上述所有都是容易求解的，复杂度 $O(Tn^2A)$。

构造方案直接在 dp 的时候记录是从哪里转移的即可。

最后直接递归求解方案。

Code：

```cpp
#pragma GCC target("sse,sse2,sse3,ssse3,sse4,popcnt,abm,mmx,avx,avx2")
#pragma GCC optimize("Ofast","unroll-loops","inline")
#include<bits/stdc++.h>
#define ll long long
//#define int ll
#define pb push_back 
#define i16 unsigned short
using namespace std;
const int N=5e2+20,Mx=512;
bool f[N][N];i16 n,a[N],s[N],h[N][N],q[N][N],g[N][N],pg[N][N],pf[N][N];
struct node{int p1,p2,p3;};
vector<node> ans;
i16 calc(i16 l,i16 r,i16 d){
	if(l==r) return 0;
	i16 R=pf[l][r];i16 L=pg[l][s[r]^s[R-1]];
	i16 S=0,T=0,u=s[r]^s[R-1]^s[L]^s[l-1];
	for(S=L+1;S<R;S++){
		for(T=S;T<R;T++) if(f[S][T]&&((s[T]^s[S-1])==u)) break;
		if(T<R&&f[S][T]&&((s[T]^s[S-1])==u)) break;
	}
	i16 p1=0,p2=0,p3=0,res=0;
	p1=l-d;res+=calc(l,L,d),d+=L-l;
	p2=S-d;res+=calc(S,T,d),d+=T-S;
	p3=R-d;res+=calc(R,r,d),d+=r-R;
	ans.pb((node){p1,p2,p3});
	return res+1;
}
void solve(){
	cin>>n;ans.clear();
	s[0]=0;for(int i=1;i<=n;i++) cin>>a[i],s[i]=s[i-1]^a[i];
	for(int i=1;i<=n;i++) for(int j=i+1;j<=n;j++) f[i][j]=0;
	for(int i=1;i<=n+1;i++) for(int j=0;j<Mx;j++) h[i][j]=q[i][j]=g[i][j]=n+1,pg[i][j]=pf[i][j]=0;
	for(int l=n;l;l--){
		for(int x=0;x<Mx;x++) q[l][x]=q[l+1][x];
		for(int r=l;r<=n;r++){
			if(l==r) f[l][r]=1;
			else{
				for(int i=l+1;i<=r;i++){
					if(f[l][r]) break;
					if(f[i][r]&&g[l][s[r]^s[i-1]]<i) f[l][r]=1,pf[l][r]=i;
				}
			}
			if(f[l][r]){
				i16 w=s[r]^s[l-1],lst=h[l][w];
				h[l][w]=min(h[l][w],(i16)r);
				q[l][w]=min(h[l][w],q[l][w]);
				if(lst==n+1) for(int x=0;x<Mx;x++){
					if(h[l][w]<g[l][x]&&q[h[l][w]+1][w^x]<g[l][x]) g[l][x]=q[h[l][w]+1][w^x],pg[l][x]=h[l][w];
				}
			}
		}
	}
	if(!f[1][n]) return cout<<"Shuiniao\n",void();
	cout<<"Huoyu\n";cout<<calc(1,n,0)<<'\n';
	for(node v:ans) cout<<v.p1<<' '<<v.p2<<' '<<v.p3<<'\n';
}
signed main(){
//	freopen("merge2.in","r",stdin);
//	freopen("merge.out","w",stdout);
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	int T;cin>>T;
	while(T--) solve();
	return 0;
}
```
