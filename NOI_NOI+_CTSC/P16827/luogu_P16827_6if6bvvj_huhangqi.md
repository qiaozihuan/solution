谐音替换还在追我。

首先，字符串前缀和后缀的数量都是 $O(L)$ 级别，所以很容易直接把前缀和后缀都处理出来。

考虑合法情况，分开来的第一个子串和第三个子串都有一端固定，可以直接枚举另一个端点并进行哈希匹配。

我们考虑对于每一个第一个子串的选择，此时第二个子串的左端点也已经固定，只要找到一个第三个子串的合法左端点，其左边作为第二个子串右端点合法即可。

但是我们发现第二个子串右端点选择不好处理。

假如第二个子串只能是与某个前缀相同，则可以直接二分得到对应能够匹配到的最远右端点。

同理，我们可以开始时固定右端点，并得到第二个子串通过后缀得到的最远左端点。

但是还有一个问题就是可能存在一个第二个子串既是前缀又是后缀。

那么显然可以容斥，处理每个点可以接受的另一个端点范围，使用树状数组简单维护结果即可。不理解的可以直接看代码。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
using namespace std;
const int base=2333;
int n,m,prea[500005],prec[500005],R[500005],L[500005];
unordered_map<ull,int> mp1,mp2;
ull pw[500005],ha[500005];
char s[500005];
ull geth(int l,int r){
	return ha[r]-ha[l-1]*pw[r-l+1];
}
vector<int> ve[500005];
struct BT{
	int n,c[500005];
	void init(int _n){
		for(int i=0;i<=_n;i++)c[i]=0;
		n=_n;
	}
	void add(int x,int y){
		for(int i=x;i<=n;i+=(i&-i))c[i]+=y;
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=(i&-i))res+=c[i];
		return res;
	}
	int query(int l,int r){
		return query(r)-query(l-1);
	}
}bit;
signed main(){
	freopen("homophone.in","r",stdin);
	freopen("homophone.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	pw[0]=1;
	for(int i=1;i<=500000;i++)pw[i]=pw[i-1]*base;
	cin>>n>>m;
	while(n--){
		cin>>s+1;
		int len=strlen(s+1);
		ull h=0;
		for(int i=1;i<=len;i++)h=h*base+s[i],mp1[h]=1;
		h=0;
		for(int i=len;i>=1;i--)h=h+s[i]*pw[len-i],mp2[h]=1;
	}
	while(m--){
		cin>>s+1;
		int n=strlen(s+1);
		for(int i=1;i<=n;i++)ha[i]=ha[i-1]*base+s[i];
		for(int i=0;i<=n+1;i++)prea[i]=prec[i]=0;
		for(int i=1;i<=n;i++)if(mp1.count(geth(1,i))||mp2.count(geth(1,i)))prea[i]=1;
		for(int i=1;i<=n;i++)if(mp1.count(geth(i,n))||mp2.count(geth(i,n)))prec[i]=1;
		for(int i=1;i<=n;i++)prea[i]+=prea[i-1],prec[i]+=prec[i-1];
		int res=0;
		for(int i=2;i<n;i++)if(prea[i-1]-prea[i-2]){
			int l=i,r=n-1;
			while(l<=r){
				int mid=l+r>>1;
				if(mp1.count(geth(i,mid)))l=mid+1;
				else r=mid-1;
			}
			res+=prec[l]-prec[i];
			R[i]=l-1;
		}
		for(int i=2;i<n;i++)if(prec[i+1]-prec[i]){
			int l=2,r=i;
			while(l<=r){
				int mid=l+r>>1;
				if(mp2.count(geth(mid,i)))r=mid-1;
				else l=mid+1;
			}
			res+=prea[i-1]-prea[r-1];
			L[i]=r+1;
		}
		for(int i=1;i<=n;i++)ve[i].clear();
		for(int i=1;i<=n;i++)if(prec[i+1]-prec[i])ve[L[i]].push_back(i);
		bit.init(n);
		for(int i=2;i<n;i++){
			for(int j:ve[i])bit.add(j,1);
			if(prea[i-1]-prea[i-2])res-=bit.query(i,R[i]);
		}
		cout<<res<<'\n';
	}
	return 0;
}

```
