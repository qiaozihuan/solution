注意到我们可以把原序列分成若干段，对于每段，最多只会剩下一个元素，否则因为每个位置只会对一个数，所以我们可以继续分。

因此我们把问题转化为如何 $O(1)$ 计算 $cost$。

首先我们先把不合法判了，令 $L_i,R_i$ 分别表示 $i$ 作为左端点/右端点扩展到的最右/最左位置，容易发现，如果存在一个位置 $p$ 留到最后，那么一定有 $p\in[R_r,L_l]$ 之间，因为只有这样 $l,r$ 的贡献才能到达 $p$，容易发现清空也必须满足这个条件。

然后我们考虑每个位置对最终值的贡献，容易发现奇偶位的贡献系数是恒定的，即奇偶性和目标位置相同的贡献系数为奇数，贡献不同的系数为偶数，因此我们定义 $s_i=\sum\limits_{j=1}^i(-1)^{j-1}a_j$。

如果 $s_r-s_{l-1}=0$ 那么显然最后会清空；否则若 $s_r-s_{l-1}>0$ 最后留下的一定是奇数位；否则留下的一定是偶数位。

对于第一问，如果清空的话，贡献为 $\sum\limits_{i=l}^r b_i$，否则的话在对应区间内对应奇偶性 ban 掉一个数，显然是 ban 掉最小值，因为 $n\le 5000$，初始化的时候跑一下暴力都行。

对于第二问，清空显然为 $\prod_{i=l}^r c_i$，否则 ban 掉一个数，注意在对应区间内的对应奇偶性的数都可能被 ban 掉，因为是计数，所以提取公因数求和。

然而你发现这样计数要算重，比如 `1 1 2`，前两个数变成 $0$ 之后会对第三个数造成贡献。所以我们得到 $0$ 值之后直接割掉。具体的，在 $L/R$ 初始化的时候，当得到 $0$ 的时候直接结束并把值设为当前的 $l/r$。

时间复杂度 $O(n^2)$，写得比较丑，还有很多优化空间。

```cpp
#include<bits/stdc++.h>
#define int long long
#define inf 0x3f3f3f3f3f3f3f3fLL
#define endl '\n'
using namespace std;
const int N=5005,mod=1e9+7;
int t,T,n,a[N],b[N],c[N],s[N],f[N],L[N],R[N],sum[N],h[N][N][2],hh[N][N][2],mul[N],inv_c[N],inv_mul[N];
int qpow(int a,int b){
	int s=1;
	while(b){
		if(b&1) s=s*a%mod;
		a=a*a%mod,b>>=1;
	}
	return s;
}
int cost(int l,int r){
	if(min(r,L[l])<max(l,R[r])) return -inf;
	int w=s[r]-s[l-1];
	if(!w) return sum[r]-sum[l-1];
	if(w>0) return sum[r]-sum[l-1]-h[max(l,R[r])][min(L[l],r)][1];
	return sum[r]-sum[l-1]-h[max(l,R[r])][min(r,L[l])][0];
}
int solve1(){
	memset(f,-inf,sizeof(f));
	f[0]=0;
	for(int i=1;i<=n;++i) for(int j=1;j<=i;++j) f[i]=max(f[i],f[j-1]+cost(j,i));
	return f[n];
}
int COST(int l,int r){
	if(min(r,L[l])<max(l,R[r])) return 0;
	int w=s[r]-s[l-1];
	if(!w) return mul[r]*inv_mul[l-1]%mod;
	if(w>0) return mul[r]*inv_mul[l-1]%mod*hh[max(l,R[r])][min(L[l],r)][1]%mod;
	return mul[r]*inv_mul[l-1]%mod*hh[max(l,R[r])][min(r,L[l])][0]%mod;
}
int solve2(){
	memset(f,0,sizeof(f));
	f[0]=1;
	for(int i=1;i<=n;++i) for(int j=1;j<=i;++j) f[i]=(f[i]+f[j-1]*COST(j,i))%mod;
	return f[n];
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>t>>T;
	while(T--){
		cin>>n;
		for(int i=1;i<=n;++i) cin>>a[i];
		for(int i=1;i<=n;++i) cin>>b[i],sum[i]=sum[i-1]+b[i];
		mul[0]=inv_mul[0]=1;
		for(int i=1;i<=n;++i) cin>>c[i],inv_c[i]=qpow(c[i],mod-2),mul[i]=mul[i-1]*c[i]%mod,inv_mul[i]=qpow(mul[i],mod-2);
		for(int i=1;i<=n;++i){
			s[i]=s[i-1];
			if(i&1) s[i]+=a[i];
			else s[i]-=a[i];
		}
		memset(h,inf,sizeof(h));
		for(int l=1;l<=n;++l){
			h[l][l][l&1]=b[l];
			for(int r=l+1;r<=n;++r){
				h[l][r][r&1]=min(h[l][r-1][r&1],b[r]);
				h[l][r][r-1&1]=h[l][r-1][r-1&1];
			}
		}
		memset(hh,0,sizeof(hh));
		for(int l=1;l<=n;++l){
			hh[l][l][l&1]=inv_c[l];
			for(int r=l+1;r<=n;++r){
				hh[l][r][r&1]=(hh[l][r-1][r&1]+inv_c[r])%mod;
				hh[l][r][r-1&1]=hh[l][r-1][r-1&1];
			}
		}
		for(int l=1;l<=n;++l){
			L[l]=l;
			int res=a[l];
			for(int r=l+1;r<=n;++r){
				if(res>a[r]){
					L[l]=r-1;
					break;
				}
				res=a[r]-res;
				if(r==n||!res){
					L[l]=r;
					break;
				}
			}
		}
		for(int r=n;r;--r){
			R[r]=r;
			int res=a[r];
			for(int l=r-1;l;--l){
				if(res>a[l]){
					R[r]=l+1;
					break;
				}
				res=a[l]-res;
				if(l==1||!res){
					R[r]=l;
					break;
				}
			}
		}
		cout<<solve1()<<' '<<solve2()<<endl;
	}
	return 0;
}
```
