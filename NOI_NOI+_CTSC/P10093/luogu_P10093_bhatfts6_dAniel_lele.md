考虑钦定前 $k$ 大中最小的 $a_i$。

从大往小往一个集合内加入 $a_i$，不妨设 $a_i$ 是前 $k$ 大中最小的。考虑将目前已经加入的位置中 $i$ 周围的 $2k$ 个（左边 $k$ 的，右边 $k$ 个），不妨设为 $pos_1<pos_2<\dots<pos_{k+1}=i<\dots<pos_{2k+1}$。此时，所有 $l\in(pos_{i-1},pos_i],r\in[pos_{i+k-1},pos_{i+k})$ 的 $[l,r]$ 区间扣减的量均已经确定（为 $\sum_{j=i}^{i+k-1}a_{pos_j}$）。考虑将这些区间统一计算。

于是，我们将题目转化为以下两个问题：

* 动态加入数求周围 $2k$ 个数。
* 求一个区间所有前缀/后缀中和最大的。

动态加入数求周围 $2k$ 个数是容易的，考虑使用 `set` 维护已经存在的点，链表求周围 $2k$ 个数，这样做复杂度是 $O(nk+n\log n)$ 的。

求一个区间所有前缀/后缀中和最大的时可以考虑倍增预处理。以前缀为例，先求出所有 $[i,i+2^k)$ 的答案 $f_{i,k}$。对于求 $[l,r]$ 的答案，可以找出最大的 $2^k\leq r-l+1$，答案即为 $\max(f_{l,k},f_{r-2^k+1,k}+\sum_{i=l}^{r-2^k}a_i)$。这样做预处理 $O(n\log n)$，单次询问 $O(1)$。

总复杂度 $O(n\log n+nk)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
#define lowbit(i) (i&(-i))
using namespace std;
set<int> st;
int lst[200005],nxt[200005];
int a[200005],pre[200005];
int f[200005][20],g[200005][20],lg2[200005];
int qryl(int l,int r){
	int k=lg2[r-l+1];
	return max(f[l][k],f[r-(1<<k)+1][k]+pre[r-(1<<k)]-pre[l-1]);
}
int qryr(int l,int r){
	int k=lg2[r-l+1];
	return max(g[r][k],g[l+(1<<k)-1][k]+pre[r]-pre[l+(1<<k)-1]);
} 
int tmp[215];
int rpre[215];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	for(int i=2;i<=200000;i++) lg2[i]=lg2[i/2]+1;
	int n,k; cin>>n>>k;
	for(int i=1;i<=n;i++) cin>>a[i],pre[i]=pre[i-1]+a[i];
	if(k==0){
		int sum=0,maxv=-1e18;
		for(int i=1;i<=n;i++){
			sum+=a[i];
			maxv=max(maxv,sum);
			if(sum<0) sum=0;
		}
		cout<<maxv;
		return 0;
	}
	for(int i=1;i<=n;i++) f[i][0]=a[i],g[i][0]=a[i];
	for(int j=1;j<=19;j++){
		for(int i=1;i+(1<<j)-1<=n;i++){
			f[i][j]=max(f[i][j-1],f[i+(1<<(j-1))][j-1]+pre[i+(1<<(j-1))-1]-pre[i-1]);
			g[i+(1<<j)-1][j]=max(g[i+(1<<j)-1][j-1],g[i+(1<<(j-1))-1][j-1]+pre[i+(1<<j)-1]-pre[i+(1<<(j-1))-1]);
		}
	}
	vector<pair<int,int>> vc;
	for(int i=1;i<=n;i++) vc.push_back(make_pair(a[i],i));
	sort(vc.begin(),vc.end());
	reverse(vc.begin(),vc.end());
//	cout<<"OK"<<endl;
	int ans=0;
	for(auto v:vc){
		int pos=v.second;
//		cout<<v.first<<" "<<v.second<<"\n";
		auto p=st.lower_bound(pos);
		if(p!=st.end()){
			nxt[pos]=*p;
			lst[*p]=pos;
		}
		else nxt[pos]=n+1;
		if(p!=st.begin()){
			p=prev(p);
			lst[pos]=*p;
			nxt[*p]=pos; 
		}
		else lst[pos]=0;
		st.insert(v.second);
//		cout<<v.first<<" "<<v.second<<endl;
		int l=101,r=103,now;
		tmp[102]=pos;
		for(now=lst[pos];l>=102-k-1&&now!=0;l--,now=lst[now]) tmp[l]=now;
		if(now==0) tmp[l]=0;
		else l++;
		for(now=nxt[pos];r<=102+k+1&&now!=n+1;r++,now=nxt[now]) tmp[r]=now;
		if(now==n+1) tmp[r]=n+1;
		else r--;
		rpre[l]=0;
		for(int i=l+1;i<=r;i++) rpre[i]=rpre[i-1]+a[tmp[i]];
		for(int i=l+1,j=l+k;j<r;i++,j++){
			int ext=pre[tmp[j]-1]-pre[tmp[i]]-(rpre[j]-rpre[i-1]);
			ans=max(ans,qryl(tmp[j],tmp[j+1]-1)+qryr(tmp[i-1]+1,tmp[i])+ext);
		}
	}
    cout<<ans;
	return 0;
}
```
