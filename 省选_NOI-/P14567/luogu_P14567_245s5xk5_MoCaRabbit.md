考虑对每个 $l$ 求离它最近的 $r$，再去考虑计算下一步的答案。

于是对于一个 $l$，我们尝试维护哪些 $r$ 可以使它是合法区间。

假设颜色 $c$，在 $p_{c,1},p_{c,2},\dots,p_{c,k}$ 位置出现了，考虑它能封锁的 $r$。

如 $l\le p_1$，那么不可取的 $r$ 的区间就是 $[p_{c,1},p_{c,k}-1]$。

如果 $p_1<l\le p_k$，找到一个最小的 $t$ 使得 $p_{c,t}\ge l$，它可以封锁 $[p_{c,t},n]$。

如果 $l>p_k$，那么这个颜色管不了这个 $l$。

接着考虑 $l$ 从 $l-1$ 移到 $l$ 的过程。

那么只用更改 $c_{l-1}$ 的贡献。

但这样不太好维护，因为我们需要在撤销这个颜色对一段区间的封锁。

所以尝试维护一个位置被几个颜色支持，这就很好维护了。

只有被 $n$ 个颜色支持的位置才是可以取的。

直接上线段树，线段树节点上维护这个区间的所有位置被支持的数量的最大值。

这时我们就可以线段树二分找出最小的 $r$ 了。

记得每次建议将 $[1,l-1]$ 的位置全部 $-n$，因为 $r$ 不能取这些位置。

接着，你有很多个区间，你现在需要快速的求 $\sum_{i=l}^r (v_i\times f_{i-l+1})$。

然后你发现这很难做，但是观察到性质 $f_i\le 10^3$ 且单调不降。

所以 $f_i$ 是由 $\le 10^3$ 个颜色段构成的。

于是对于每个区间统计答案可以枚举 $f$ 每个颜色段加上维护 $v$ 的前缀和来统计。

因为区间数量要么少，要么区间长度很小，加上洛谷机子跑得快，所以差不多能过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,c[1000010],v[1000010],f[1000010];
vector<int>p[1000010];
int t[4000010],tag[4000010];
inline void pushdown(int root,int l,int r){
	int mid=l+r>>1;
	t[root*2]+=tag[root],t[root*2+1]+=tag[root];
	tag[root*2]+=tag[root],tag[root*2+1]+=tag[root];
	tag[root]=0;
} 
inline void update(int l,int r,int v,int x=1,int y=n,int root=1){
	if(l>r) return;
	if(l<=x && y<=r){
		t[root]+=v,tag[root]+=v;
		return;
	}
	int mid=x+y>>1;
	pushdown(root,x,y);
	if(l<=mid) update(l,r,v,x,mid,root*2);
	if(mid<r) update(l,r,v,mid+1,y,root*2+1);
	t[root]=max(t[root*2],t[root*2+1]);
}
inline int ask(int l=1,int r=n,int root=1){
	if(l==r) return l;
	int mid=l+r>>1;
	pushdown(root,l,r);
	if(t[root*2]==n) return ask(l,mid,root*2);
	else if(t[root*2+1]==n) return ask(mid+1,r,root*2+1);
	else return r+1;
}
int cnt[1000010],s[1000010],L[1010],R[1010];
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>c[i],p[c[i]].push_back(i);
	for(int i=1;i<=n;i++) cin>>v[i],s[i]=s[i-1]+v[i];
	for(int i=1;i<=1000;i++) L[i]=2e9;
	for(int i=1;i<=n;i++) cin>>f[i],L[f[i]]=min(L[f[i]],i),R[f[i]]=max(R[f[i]],i);
    for(int i=1;i<=4*n;i++) t[i]=n;
	for(int i=1;i<=n;i++){
		if(p[i].empty()) continue;
		if(p[i][0]<p[i].back()) update(p[i][0],p[i].back()-1,-1);
	}
	int ans=1e18;
	for(int i=1;i<=n;i++){
		int r=ask();
		if(cnt[c[i]]==0) update(p[c[i]].back(),n,-1);
		if(cnt[c[i]]+1==p[c[i]].size()) update(p[c[i]].back(),n,1);
		else update(i+1,p[c[i]][cnt[c[i]]+1]-1,1);
		cnt[c[i]]++,update(1,i,-n);
		if(r<=n){//统计 [i,r] 的权值 
			int sum=0;
			for(int j=1;j<=f[n];j++){
				int p=L[j],q=R[j];
				if(p>q || p>r-i+1) continue;
				q=min(q,r-i+1);
				sum+=j*(s[i+q-1]-s[i+p-2]);
			}
			ans=min(ans,sum);
		}
	}
	cout<<ans;
	return 0;
}
```
