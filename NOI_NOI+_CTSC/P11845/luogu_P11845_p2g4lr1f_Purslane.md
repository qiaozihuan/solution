# Solution

赛时被这题肘击了，花了一个半小时才过。

---------

先考虑咋做 $01$。也就是你需要判断，能否把一段 $01$ 串用给定的操作变为 $1$。

显然全是 $0$ 不行。

如果有 $\ge 3$ 个 $1$，我们可以不断操作使得两个 $1$ 相邻，这样无论怎么操作都可以保证有至少一个 $1$ 了。

如果有 $1$ 个 $1$，分类讨论发现，最后有 $1$ 等价于有偶数个 $0$，但是 $010$ 除外。

如果有 $2$ 个 $1$，发现只有 $|S|=4$ 或 $6$ 的时候有 $O(1)$ 种情况不能变为 $1$。

~~证明略，毕竟你在打比赛。~~

所以我们得出了计算过程：如果区间长度是奇数返回最大值，否则返回次大值。对于所有长度 $\le 6$ 的区间重新暴力计算即可。

--------

所以我们只需要求出：所有区间长度为奇数的区间最大值和，以及区间长度为偶数的次大值和。

对于前者，只需要维护两侧比他大的第一个数（方便起见，对元素进行双关键字排序）；对于后者，维护两侧比他大的两个数即可。

这一部分只有无聊的分类讨论，略过。

复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
int n,a[MAXN],ans,v[MAXN];
set<int> st;
vector<int> rev[MAXN];
int check(int l,int r,int *a) {
	int cnt=0;
	ffor(j,l,r) cnt+=a[j];
	if(cnt>=3) return 1;
	if(cnt==0) return 0;
	if(cnt==1) {
		if((r-l+1)%2==0) return 0;
		if(r-l+1==3&&a[l+1]==1) return 0;
		return 1;
	}
	if(cnt==2) {
		if((r-l+1)==4&&(a[l]==a[l+2]||a[l+1]==a[l+2]&&a[l+1]==1)) return 0;
		if((r-l+1)==6&&(a[l+1]&&a[l+3]||a[l+2]&&a[l+4]||a[l+1]&&a[l+4])) return 0;
		return 1;	
	}
}
int calc(int l,int r) {
	if(l==r) return 0;
	int mx=0;
	vector<int> vc;
	ffor(i,l,r) vc.push_back(a[i]);	
	sort(vc.begin(),vc.end(),[](int A,int B) {return A>B;});
	for(auto id:vc) {
		ffor(i,l,r) v[i]=(a[i]>=id);
		if(check(l,r,v)) return -((r-l+1)%2==0?vc[1]:vc[0])+id;	
	}
}
pair<int,int> ccalc(int l,int r) {
	int c0=0,c1=0;
	c0=r/2,c1=r-r/2;
	c0-=(l-1)/2,c1-=l-1-(l-1)/2;
	return {c0,c1};	
}
int solve1(int a1,int b1,int a2,int b2) {
	auto pr1=ccalc(a1,b1),pr2=ccalc(a2,b2);
	return pr1.first*pr2.first+pr1.second*pr2.second;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) cin>>a[i],rev[a[i]].push_back(i);
	roff(i,n,1) for(auto id:rev[i]) {
		int l1=0,l2=0,r1=n+1,r2=n+1;
		auto it=st.lower_bound(id);
		if(it!=st.end()) {
			r1=*it;
			++it;
			if(it!=st.end()) r2=*it;	
		}
		it=st.lower_bound(id);
		if(it!=st.begin()) {
			--it;
			l1=*it;
			if(it!=st.begin()) --it,l2=*it;	
		}
		ans+=i*solve1(1,id-l1,1,r1-id);
		ans+=((l1-l2)*(r1-id)-solve1(id-l1+1,id-l2,1,r1-id)+(r2-r1)*(id-l1)-solve1(r1-id+1,r2-id,1,id-l1))*i;
		st.insert(id);
	}
	ffor(l,1,n) ffor(r,l,min(n,l+5)) ans+=calc(l,r);
	cout<<ans;
	return 0;
}
```
