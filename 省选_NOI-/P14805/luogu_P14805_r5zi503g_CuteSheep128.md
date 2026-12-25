难点在于发现背包可撤销。

考虑做一个转化：

$$
\sum P(x=k)k=\sum P(x\ge k)
$$

即计数中位数 $\ge k$ 的概率。

中位数 $\ge k$ 即有 $\frac{m+1}{2}$ 个数比 $k$ 大。

其中 $k$ 的取值为所有可能 $\frac{a_i}{d_j}$ 共算 $O(nm)$ 次。

考虑先把所有可能的 $k$ 排序。每次计算时，先求出每个弹珠低于 $k$ 的概率 $p_i$，由于单调性，two-pointers 可以做到均摊 $O(nm)$。

你发现答案是这个：

$$
\sum_{S\subseteq \{1,2\cdots,n\},2\lvert S\rvert>m }\prod_{i\in S}p_i\prod_{i\notin S}(1-p_i)
$$

这是个背包状物，朴素算一次无论如何都 $O(m^2)$，当然拍个分治 NTT 可以 $O(m\log ^2 m)$，但是这不在讨论范围内。

因为我们发现，$p_i$ 的变化量一共是 $O(nm)$ 的，所以只要 $p_i$ 变化时用个 $O(m)$ 撤销即可做到 $O(m^2n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define fir first
#define sec second
pair<int,int>p[250005];
const int mod=1e9+7;
long long fpow(long long a,long long b){
	long long ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		b>>=1;a=a*a%mod;
	}
	return ans;
}
int gcd(int a,int b){
	return b? gcd(b,a%b):a;
}
int invn,n,m,tot,a[505],d[505];
int pos[505];
long long dp[505];
void insert(int x){
	int val1=1ll*invn*x%mod,val0=(1-val1+mod)%mod;
//	cout<<"insert"<<x<<'\n';
	for(int j=m;j>=0;j--){
		dp[j]=dp[j]*val0%mod;
		if(j)dp[j]=(dp[j]+dp[j-1]*val1)%mod;
	}
}
void del(int x){
	if(x==n+1)return;
	int val1=1ll*invn*x%mod,val0=(1-val1+mod)%mod;
	int inv0=fpow(val0,mod-2);
//	cout<<"del"<<x<<'\n';
	if(x==n){
		for(int j=0;j<m;j++)dp[j]=dp[j+1];
		dp[m]=0;
		return ;
	}
	for(int j=0;j<=m;j++){
		if(j)dp[j]=(dp[j]-dp[j-1]*val1%mod)%mod;
		dp[j]=dp[j]*inv0%mod;
		dp[j]=(dp[j]+mod)%mod;
	}
}
int main(){
	// freopen("flower.in","r",stdin);freopen("flower.out","w",stdout);
	ios::sync_with_stdio(0);cout.tie(0);cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){cin>>a[i];a[i]=-a[i];}
	for(int i=1;i<=m;i++)cin>>d[i];
	sort(a+1,a+n+1);sort(d+1,d+m+1);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			int g=gcd(a[i],d[j]);
			p[++tot]={a[i]/g,d[j]/g};
		}
	}//return 0;
	long long ans=0;
//	return 0;
	sort(p+1,p+tot+1,[](pair<int,int> x,pair<int,int> y){return 1ll*x.fir*y.sec<1ll*x.sec*y.fir;});
//	return 0;
	tot=unique(p+1,p+tot+1)-p-1;
	dp[0]=1;
	invn=fpow(n,mod-2);
	p[0].sec=1;//return 0;
	for(int i=1;i<=tot;i++){
		pair<int,int>now=p[i];
	//	cout<<"solve"<<p[i].fir<<" "<<p[i].sec<<'\n';
		for(int j=1;j<=m;j++){
			int old=pos[j];
			while(pos[j]<=n&&1ll*a[pos[j]]*now.sec<1ll*now.fir*d[j])pos[j]++;
		//	cout<<pos[j]<<" ";
			if(old==pos[j])continue;
			del(n-old+1);insert(n-pos[j]+1);
		}
	//	cout<<'\n';
	//	for(int j=0;j<=m;j++)cout<<dp[j]<<" ";
	//	cout<<'\n';
		long long val=1ll*p[i].fir*fpow(p[i].sec,mod-2)-1ll*p[i-1].fir*fpow(p[i-1].sec,mod-2);
		val=(val%mod+mod)%mod;
		long long res=0;
		for(int j=(m+1)/2;j<=m;j++)res=(res+dp[j])%mod;
		
		ans=(ans+val*res%mod)%mod;
	}
	cout<<ans<<'\n';
	return 0;
}

```
