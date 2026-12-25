啥 P8500 和 P9871 的结合体。

考虑 $[l_1,r_1]$ 和 $[l_2,r_2]$ 的交集，若两个区间的限制最小值相同则无视，反之缩小其中最小值较小的区间，原因显然。发现所有区间长度相等，所以一个区间在缩小后只会形成 $1$ 个有效子区间，并且每个位置只会被一种值覆盖，可以并查集维护。

现在，每两个相交区间的限制最小值必然相同。把所有限制最小值 $v$ 相同的位置一起拿出来处理，并把最小值视为 $1$，权值为 $1$，把其余值视为 $0$，权值为 $10^9-v$，则问题转化为要求每个区间至少有一个 $1$ 的方案的权值和。对于此类问题，可以找上个 $1$ 的位置处理。令 $f_i$ 表示 $i$ 为结尾且 $i$ 填 $1$ 时方案权值和，则 $f_i = \sum_{j=0}^{i-1} f_j \times v^{i-j-1}[\forall [l,r],[l,r] \not \subset  [j+1,i-1] ]$。

容易发现，当 $i$ 不断右移时，满足条件的 $j$ 的区间也在右移。并且上式可以被拆为 $f_i = v^{i} \times \sum_{j=0}^{i-1} \frac{f_j}  {v^{j+1}}[\forall [l,r],[l,r] \not \subset  [j+1,i-1] ]$，所以我们可以分离贡献，维护 $\frac{f_j}  {v^{j+1}}$ 的和即可。把所有区间挂在其右端点处，不断排除非法的 $j$ 并更新贡献，既可在 $O(n \log n)$ 的时间内完成 DP。（复杂度瓶颈在于快速幂）

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5,mod=1e9+7;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9')x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	return x*f;
}
inline int ksm(int a,int b){
	int ans = 1;
	while(b){
		if(b&1)ans=1ll*a*ans%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}return ans;
}
int n,k,w[N],p[N],len,cnt,f[N];
struct DSU{
	int fa[N];
	inline int find(int x){
		return x==fa[x]?x:fa[x]=find(fa[x]);
	}
	inline void merge(int x,int y){
		fa[find(x)]=find(y);
	}
	inline void init(){
		for(int i = 1;i<=n;i++)fa[i]=i;
		fa[n+1]=n+1;
	}
}L,R;
struct query{
	int l,r,v;
}q[N];
vector<pair<int,int>>v[N];
vector<int>g;
int main(){
	n=read(),k=read();
	if(k==1){
		printf("1");
		return 0;
	}
	L.init(),R.init();
	for(int i = 1;i<=n-k+1;i++)q[i]={i,i+k-1,read()},p[++len]=q[i].v;
	sort(p+1,p+len+1),len=unique(p+1,p+len+1)-p-1;
	for(int i = 1;i<=n-k+1;i++)q[i].v=lower_bound(p+1,p+len+1,q[i].v)-p,v[q[i].v].push_back({q[i].l,q[i].r});
	cnt=0;
	int ans = 1;
	for(int i = len;i>=1;i--){
		g.clear();
		for(auto[l,r]:v[i]){
			int ql = R.find(l),qr=L.find(r);
			if(ql>qr){
				printf("0");
				return 0;
			}
			if(!w[qr] || w[qr]<ql)w[qr]=ql;
		}
		g.push_back(0);f[0]=1;
		for(auto[l,r]:v[i]){
			for(int j = L.find(r);j>=l;j=L.find(j))L.merge(j,j-1);
			for(int j = R.find(l);j<=r;j=R.find(j))R.merge(j,j+1),g.push_back(j);
		}
		g.push_back(n+1);
		int b = 1e9-p[i];
		int pre = 0,val=ksm(b,mod-2);
		for(int z = 1;z<g.size();z++){
			int j = g[z];
			f[j]=ksm(b,z)*1ll*val%mod;
			val=(val + f[j]*1ll*ksm(ksm(b,z+1),mod-2))%mod;
			if(w[j]){
				while(g[pre]<w[j])val=(val-f[g[pre]]*1ll*ksm(ksm(b,pre+1),mod-2))%mod,pre++;
			}
		}
		ans=1ll*ans*f[n+1]%mod;
	}
	cout<<(ans+mod)%mod;
	return 0;
}

```
