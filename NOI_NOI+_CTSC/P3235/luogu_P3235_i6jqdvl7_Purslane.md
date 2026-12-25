# Solution

闹麻了，这也能黑？

考虑算 SG 函数。如果当前石子为 $n$ 个，计算其所有可能的后继。

假设我们分了 $d$ 堆，则石子最多 $\lceil \frac{n}{d} \rceil$ 个，最少 $\lfloor \frac{n}{d} \rfloor$ 个。

考虑 $l \le d \le r$ 时，满足 $\lfloor \frac{n}{d} \rfloor = t$，则后继中 $t+1$ 有 $n-dt$ 个，$t$ 有 $d(t+1)-n$ 个。

发现这两者都是关于 $d$ 的等差数列，公差都是 $t$（绝对值）。而你只关注他们的奇偶性，暴力算两项（相邻的）即可。

根据整除分块，复杂度 $O(n \sqrt n)$。

注意一下 mex 咋求，不要写丑了。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int T,n,m=100000,sg[MAXN],vis[MAXN*2],k;
inline int mex(vector<int>& vc) {
	for(auto id:vc) vis[id]=1;
	int ans=0;
	ffor(i,0,m) if(!vis[i]) {ans=i;break ;}
	for(auto id:vc) vis[id]=0;
	return ans;
}
inline int calc(const int n,const int d) {
	int sm=n/d,bg=n/d+1,ans=0;
	int bc=n-sm*d,sc=d-bc;
	if(bc&1) ans^=sg[bg];
	if(sc&1) ans^=sg[sm];
	return ans;
}
int calc_sg(int n) {
	vector<int> vc;
	int l=2;
	while(l<=n) {
		int r=n/(n/l);
		ffor(j,l,min(r,l+1)) vc.push_back(calc(n,j));
		l=r+1;	
	}
	return mex(vc);
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T>>k;
	ffor(i,k,m) sg[i]=calc_sg(i);
	while(T--) {
		int n,xs=0;
		cin>>n;
		ffor(i,1,n) {
			int v;
			cin>>v,xs^=sg[v];	
		}
		cout<<!!xs<<' ';
	}
	return 0;
}
```
