我们发现，固定 $k$，$i,j$ 可以被分割为 $i\le p<j$ 使 $i\sim p$ 与 $k$ 这个字符串翻转相等，$p+1\sim j$ 是回文的。我们枚举这个 $p$，那么转化为两个问题。

- 第一段相等，我们直接哈希二分即可。

- 第二段回文，我们枚举中心哈希二分求出最远延申距离，差分即可。

时间复杂度是单 $\log$。

```c++
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
using namespace std;

namespace Firefly{

	string s,s2;
	const int N=1e6+10;
	const ull P=1e9+1;
	int n,m;
	char ch[N],ch2[N]; 
	ull h[N],h2[N],h3[N];
	ull pw[N];

	int query1(int l,int r){
		return h[r]-h[l-1]*pw[r-l+1];
	}
	int query2(int l,int r){
		return h2[r]-h2[l-1]*pw[r-l+1];
	}
	int query3(int l,int r){
		return h3[l]-h3[r+1]*pw[r-l+1];
	}
	int d[N];
	void main(){
		cin>>s>>s2;
		n=s.length();
		m=s2.length();
		for(int i=1;i<=n;i++)ch[i]=s[i-1];
		for(int i=1;i<=m;i++)ch2[i]=s2[i-1];
		for(int i=1;i<=n;i++)h[i]=h[i-1]*P+ch[i];
		for(int i=1;i<=m;i++)h2[i]=h2[i-1]*P+ch2[i];
		for(int i=n;i>=1;i--)h3[i]=h3[i+1]*P+ch[i];
		pw[0]=1;
		for(int i=1;i<N;i++)pw[i]=pw[i-1]*P;
		for(int i=1;i<=n;i++){
			int L=0,R=min(i-1,n-i);
			while(L<R){
				int mid=(L+R+1)>>1;
				if(query3(i-mid,i)==query1(i,i+mid))L=mid;
				else R=mid-1;
			}
			d[i-L]++;
			d[i+1]--; 
		}
		for(int i=2;i<=n;i++){
			int L=0,R=min(i-1,n-i+1);
			while(L<R){
				int mid=(L+R+1)>>1;
				if(query3(i-mid,i-1)==query1(i,i-1+mid))L=mid;
				else R=mid-1;
			}
			if(!L)continue;
			d[i-L]++;
			d[i]--; 
		}
		for(int i=1;i<=n;i++)d[i]+=d[i-1];
		int ans=0;
		for(int i=1;i<n;i++){
			if(ch[i]!=ch2[1])continue;
			int L=1,R=i;
			while(L<R){
				int mid=(L+R+1)>>1;
				if(query2(1,mid)==query3(i-mid+1,i))L=mid;
				else R=mid-1;
			}
			ans+=L*d[i+1];
		}
		cout<<ans<<'\n';
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
	return 0;
}
```
