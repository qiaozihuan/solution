两条路径一定是一条从 $(2,1)\to (n,m-1)$，另一条是从 $(1,2)\to (n-1,m)$ 的。设 $(2,1)$ 为 $S_1$，$(1,2)$ 为 $S_2$，$(n,m-1)$ 为 $T_1$，$(n-1,m)$ 为 $T_2$。

不交路径计数，我们考虑 LGV 引理。方案数即为 $S_1\to T_1,S_2\to T_2$ 的方案数减去 $S_1\to T_2,S_2\to T_1$ 的方案数，最后 $\times 2$ 即可，因为去和回的路径可以互换。

那么我们就去掉了路径不交的限制，接下便可以考虑 $O(k^2)$ 的 dp 转移即可。把所有点排序后，设 $f_{i,j}$ 表示走完了前 $\max(i,j)$ 个点，从 $S_1$ 出发到了第 $i$ 个点，从 $S_2$ 出发到了第 $j$ 个点的方案数。下一个到达的点就是 $\max(i,j)+1$，考虑由谁到这个点即可，转移系数就是简单的组合数。
```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
using namespace std;
typedef long long ll;
const int N=2e6+5;
const ll mod=1e9+7;
ll fac[N],inv[N],f[2005][2005];
int n,m,k,sa,sb,ta,tb;
pii a[N];
ll qpow(ll x,ll y){
	ll ss=1;
	while(y){
		if(y&1)ss=ss*x%mod;
		x=x*x%mod;y>>=1;
	}return ss;
}
void pre(){
	fac[0]=1;
	for(int i=1;i<N;i++)fac[i]=fac[i-1]*i%mod;
	inv[N-1]=qpow(fac[N-1],mod-2);
	for(int i=N-1;i>0;i--)
	inv[i-1]=inv[i]*i%mod;
}
ll C(ll n,ll m){
	if(n<0||m<0||m>n)return 0;
	return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
ll calc(int x,int y){
	int ax=a[x].first,ay=a[x].second;
	int bx=a[y].first,by=a[y].second;
	return C(by+bx-ax-ay,bx-ax);
}
int main(){
	cin>>n>>m>>k;pre();
	for(int i=1;i<=k;i++){
		scanf("%d%d",&a[i].first,&a[i].second);
		if(a[i].first==1&&a[i].second==1)i--,k--;
		else if(a[i].first==n&&a[i].second==m)i--,k--;
	}
	a[++k]={1,2};a[++k]={2,1};
	a[++k]={n-1,m};a[++k]={n,m-1};
	sort(a+1,a+k+1);
	k=unique(a+1,a+k+1)-a-1;
	for(int i=1;i<=k;i++)
	if(a[i].first==1&&a[i].second==2)sa=i;
	else if(a[i].first==2&&a[i].second==1)sb=i;
	else if(a[i].first==n-1&&a[i].second==m)ta=i;
	else if(a[i].first==n&&a[i].second==m-1)tb=i;
	swap(a[1],a[sa]);sa=1;//swap(a[n-1],a[ta]);ta=k-1;
	swap(a[2],a[sb]);sb=2;//swap(a[n],a[tb]);tb=k;
	sort(a+3,a+k+1);
	f[sa][sb]=1;
	for(int i=1;i<k;i++)
	for(int j=1;j<k;j++){
		int t=max(i,j)+1;if(i==j)continue; 
		f[t][j]=(f[t][j]+f[i][j]*calc(i,t))%mod;
		f[i][t]=(f[i][t]+f[i][j]*calc(j,t))%mod;
	}
	ll ss=(f[ta][tb]-f[tb][ta]+mod)*2%mod;
	cout<<ss<<endl;
	return 0;
}
```
