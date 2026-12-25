#### 思路分析

先判掉 $S=\{k\}$ 的情况，此时答案为 $0$，注意到 $\le k$ 的元素均是无用的，当答案 $\ge 2$ 时我们将无用元素插入到操作中把它删掉即可，所以我们再判掉答案为 $1$ 的，剩余情况均有答案 $\ge 2$。

考虑倒推，由于要凑出 $k$，故 $0\sim k-1$ 均要有恰好 $1$，设现在为 $w$ 位，则若有 $a_i=w$ 我们不用管它，否则还要凑出一个 $w$，那么就要用 $0\sim w-1$ 的数了，这启发我们记一个 $ned$ 表示现在第 $w$ 位需要多少，如果 $a_i\ge w$ 就不用管，否则 $w\leftarrow 2w-a_i$，然后 $ans\leftarrow ans+w-a_i$。

直接做是 $\mathcal{O}(\sum k)$ 的，但是考虑到 $a_i$ 总共只有 $n$ 个，故当 $w$ 极大时直接暴力往后跳即可，复杂度 $\mathcal{O}(n\log n)$。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ull unsigned long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=5e5+10;
const int M=14; 
const int mod=998244353;
const int inf=1e12;
int n,k,T;
int a[N];
bool is[N];
map<int,int>mp;
int q_pow(int a,int b){
	int ans=1;
	while (b){
		if (b&1) ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	} 
	return ans;
}
signed main(){
	freopen("transform.in","r",stdin);
	freopen("transform.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>T;
	while (T--){
		cin>>n>>k;
		mp.clear();
		F(i,1,n){
			cin>>a[i]; 
			mp[a[i]]++;
		}
		sort(a+1,a+1+n);
		if (n==1 && a[1]==k){
			cout<<0<<'\n';
			continue;
		}
		if (n>=k){
			int q=0;
			while (mp[q]) q++;
			if (q==k){
				cout<<1<<'\n';
				continue;
			}
		}
		int ans=1;
		int ned=1;
		bool p=0;
		R(i,k-1,0){
			if (mp[i]>=ned && !p){
				continue;
			}
			ans+=ned-mp[i];
			ans%=mod;
			ned+=ned-mp[i];
			if (ned>inf) p=1;
			if (p && i){
				int h=lower_bound(a+1,a+1+n,i)-a-1;
				h=a[h];
				h=min(h,i-1);
				ans+=ned%mod*(q_pow(2,i-h-1)-1)%mod;
				ans%=mod;
				ned%=mod;
				ned*=q_pow(2,i-h-1)%mod;
				ned%=mod;
				i=h+1;
			}
		}
		p=0;
		int cnt=0;
		if (k<=n){
			F(i,1,n) if (a[i]<k) is[a[i]]=1;
			F(i,0,k-1) cnt+=is[i];
		}
		if (cnt==k) cout<<max(2ll,(ans%mod+mod)%mod)<<'\n';
		else cout<<(ans%mod+mod)%mod<<'\n';
	}
	return 0;
}


```
