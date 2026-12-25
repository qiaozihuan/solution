唉我可能确实不会做这种题。

设 $f(L)$ 表示 token 长度为 $L$ 时至多可以选出多少个位置，显然有单调性。

考虑到 $f(L)\leq \lfloor\dfrac nL\rfloor$，因此 $f$ 总共只有 $O(\sqrt n)$ 中不同的点值。

考虑如何计算 $f$ 单点点值。可以根据 $s[i:i+L-1]$ 将 $[L,n]$ 划分成若干等价类，每个等价类从左向右贪心。特别的，等价类在后缀数组上构成若干个无交的连续段，因此不需要额外非常数的代价记录和维护等价类，即可以做到 $O(n)$ 计算 $f$ 单点值。

因此配合分治可以做到 $O(n\sqrt n\log n)$，常数非常小，直接飞过去了。

```cpp
#include<bits/stdc++.h>

using namespace std;

#define endl '\n'
const int N=2e5+9;

int sa[N],rk[N<<1],lsa[N],lrk[N<<1],cnt[N],h[N],n;

inline void CalcSA(string &s){
	n=s.size(),s=" "+s;

	for(int i=1;i<=n;i++) cnt[rk[i]=s[i]]++;
	for(int i=1;i<128;i++) cnt[i]+=cnt[i-1];
	for(int i=n;i>=1;i--) sa[cnt[rk[i]]--]=i;
	for(int i=0;i<128;i++) cnt[i]=0;

	int m=0;
	for(int i=1;i<=n;i++) lrk[i]=rk[i];
	for(int i=1;i<=n;i++){
		if(lrk[sa[i]]!=lrk[sa[i-1]]) m++;
		rk[sa[i]]=m;
	}

	for(int k=1;k<=n&&m<n;k<<=1){
		int t=0;
		for(int i=n-k+1;i<=n;i++) lsa[++t]=i;
		for(int i=1;i<=n;i++) if(sa[i]>k) lsa[++t]=sa[i]-k;

		for(int i=1;i<=n;i++) cnt[rk[lsa[i]]]++;
		for(int i=1;i<=m;i++) cnt[i]+=cnt[i-1];
		for(int i=n;i>=1;i--) sa[cnt[rk[lsa[i]]]--]=lsa[i];
		for(int i=0;i<=m;i++) cnt[i]=0;

		m=0;
		for(int i=1;i<=n;i++) lrk[i]=rk[i];
		for(int i=1;i<=n;i++){
			if(lrk[sa[i]]!=lrk[sa[i-1]]||lrk[sa[i]+k]!=lrk[sa[i-1]+k]) m++;
			rk[sa[i]]=m;
		}
	}

	for(int i=1,k=0;i<=n;i++){
		if(k) k--;
		while(s[i+k]==s[sa[rk[i]-1]+k]) k++;
		h[rk[i]]=k;
	}
}

int f[N],g[N],p[N],tnc[N];
inline int F(int x){
	if(x>n) return 0;
	if(x<1) return n+1;
	if(f[x]) return f[x];
	int c=0;
	g[1]=++c;
	for(int i=2;i<=n;i++){
		if(h[i]<x) c++;
		g[i]=c;
	}
	for(int i=1;i<=c;i++) tnc[i]=0,p[i]=-n;
	for(int i=1;i<=n;i++){
		if(p[g[rk[i]]]+x<=i){
			p[g[rk[i]]]=i;
			tnc[g[rk[i]]]++;
		}
	}
	return f[x]=*max_element(tnc+1,tnc+c+1);
}
inline void Conquer(int l,int r){
	if(F(l)==F(r)){
		for(int i=l;i<=r;i++) f[i]=f[l];
		return ;
	}
	int mid=l+r>>1;
	if(mid==l) return ;
	Conquer(l,mid),Conquer(mid+1,r);
}

int solve(int k,string s){
	CalcSA(s);
	Conquer(1,k);
	int ans=n;
	for(int i=1;i<=k;i++) ans=min(ans,n-F(i)*(i-1));
	return ans;
}

signed main(){
	cin.tie(0),cout.tie(0);
	ios::sync_with_stdio(0);

	int k;
	string s;
	cin>>k>>s;

	cout<<solve(k,s)<<endl;

	return 0;
}
```
