很好的思维题。

被我校某 ad-hoc 大神秒杀了，吓哭。

# 

我们先假设有且仅有一个合法的 $l$ 及 $r$ 序列。在给定该序列后，我们会发现有一个位置满足 $l_i=0$ 和 $r_i=n+1$，于是我们将其拆成两部分，然后递归下去即可。每次递归产生的贡献即为从所有数字中选出左半边这些数字的方案数。

然后你发现出题人并没有给出这个序列。我们假设满足改条件的数字为 $p$，那么显然有 $l$ 序列中小于 $p$ 的数字个数比 $r$ 序列中小于等于 $p$ 的数字个数大一。那么我们令 $L_i=\sum [l_j<i]$，$R_i=\sum[y_j\leq i]$，找到 $R_i-L_i=1$ 的位置即可找出 $p$。这个时候我们删去 $p$ 所对应的 $0$ 和 $n+1$，并将序列拆成两部分，不断递归下去即可。

我们注意到如果前面有两个 $p$ 满足 $L_p-R_p=1$，那么当我们拆分序列并且删除新序列当中的“$0$”和“$n+1$”时会存在 $L_i<R_i$，显然不可能， 故上文猜想得证。

我们注意到我们不断递归下去的过程中，$L_i-R_i$ 的值就是其当前的层数。我们又可以通过单调栈快速求出其产生贡献的区间。于是结束。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define B7 __int128
#define pb push_back
#define point pair<int,int>
#define U6 unsigned long long
#define x first
#define y second
#define Qin ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
#define mpr make_pair
using namespace std;void solve();void init();
void file(string s){freopen((s+".in").c_str(),"r",stdin);freopen((s+".out").c_str(),"w",stdout);}
int main(){Qin;init();int t,M=0;M?(cin>>t,0):t=1;while(t--)solve();return 0;}
#define int long long
const int inf=1e18,N_=100050,mod=998244353,P=1e9+7,N=1e6+50,N2=5050;
void init(){}
int n,l[N],r[N],b[N],st[N],top,L[N],R[N],fac[N],ifac[N];
int qpow(int a,int b){
	int s=1;for(;b;b>>=1,a=a*a%mod)if(b&1)s=s*a%mod;return s;
}
int C(int n,int m){
	return fac[n]*ifac[n-m]%mod*ifac[m]%mod;
}
void solve(){
	cin>>n;
	fac[0]=ifac[0]=1;
	for(int i=1;i<=n;i++){
		cin>>l[i];
		b[l[i]+1]++;
		fac[i]=fac[i-1]*i%mod;
		ifac[i]=qpow(fac[i],mod-2);
	}
	for(int i=1;i<=n;i++){
		cin>>r[i];
		b[r[i]]--;
	}
	for(int i=1;i<=n;i++)b[i]+=b[i-1];//cout<<b[i]<<" ";
	for(int i=1;i<=n;i++){
		while(b[i]<b[st[top]])top--;
		L[i]=st[top];
		st[++top]=i;
	}
	top=0;
	st[0]=n+1;
	for(int i=n;i>=1;i--){
		while(b[i]<b[st[top]])top--;
		R[i]=st[top];
		st[++top]=i;
	}
	int ans=1;
	// for(int i=1;i<=n;i++)cout<<"("<<L[i]<<","<<R[i]<<")";
	for(int i=1;i<=n;i++)ans=ans*C(R[i]-L[i]-2,R[i]-i-1)%mod;
	cout<<ans;
}
```
::::
