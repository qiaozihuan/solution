这个题咋这么牛。我咋这么菜。要退役了。

> 接 asdfz 队爷 wtz 推荐来看此题。他说是个绝世好题，遂来看。花了整整 10 min 才思考出 $O(nq \log n)$ 的做法，在队爷 wtz 的介绍下，我发现我前一晚才大概学了四边形不等式，遂研究决策单调性。今晚又花了 1.5h 写了此题，因为奇妙错误耽误了一些时间。


首先我们考虑转化成以下问题：给你 $n$ 个二元组 $(a_i,b_i)$，再给你一个 $k$。你需要选择 $\ge k$ 个数，然后对手将你的其中 $k$ 个数的 $a_i$ 变成 $-b_i$，求你选择的二元组的最终 $a_i$ 在最坏情况下可以达到的最大值。

思考一会儿，我们发现这个题等价于你选择一些数将 $a_i$ 累加起来，然后对手选择 $a_i+b_i$ 最大的 $k$ 个数给你剪掉。

然后我们考虑反悔贪心统计答案。直接先按 $a_i + b_i$ 排序，然后枚举分割点。如果分割点在 $j$，就代表你需要在前 $j$ 个中选择前 $k$ 小的 $b_i$ 去选。因为已知 $a_i \ge 0$，所以后面的全选一定不劣。

然后我们就得出了 $O(nq \log n)$ 的做法。

我们考虑到主席树可以求前 $i$ 个数中前 $k$ 小的数的和，那么我们需要感性分析：我们假设 $k=i$ 的最优解位置为 $jc_i$，那么 $jc_i$ 是否具有以下性质：

+ 对于满足 $i < j$ 的，一定有 $jc_i < jc_j$。

具体证明有篇题解很详细，我就不讲了。

然后我们就考虑用分治或者说是整体二分的板子排上去就好了。没学过整体二分的建议先看看四边形不等式会好理解一点。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

unordered_map<int,int>mp;
int to[200005];
int po;
struct pp{
	int a,b;
}a[200005];
long long c[200005];
long long sp[200005];
int jc[200005];
struct node{
	int ls,rs,g;
	long long s;
}tree[5000005];
bool cmp(pp x,pp y){
	return x.a+x.b==y.a+y.b?x.a>y.a:x.a+x.b>y.a+y.b;
}
int p[200005];
long long ans[200005];
int n,q,cnt;
int zz[200005];
int build(int l,int r){
	int now=++cnt;
	if (l==r) return now;
	int mid=(l+r)/2;
	tree[now].ls=build(l,mid);
	tree[now].rs=build(mid+1,r);
	return now;
}
int insert(int pre,int l,int r,int x){
	int now=++cnt;
	tree[now]=tree[pre];
	tree[now].g=tree[pre].g+1;
	tree[now].s=tree[pre].s+to[x];
	if (l==r) return now;
	int mid=(l+r)/2;
	if (x<=mid) tree[now].ls=insert(tree[pre].ls,l,mid,x);
	else tree[now].rs=insert(tree[pre].rs,mid+1,r,x);
	return now;
}
long long query(int pre,int now,int l,int r,int k){
	if (k==0) return 0; 
	if (l==r) return tree[now].s/tree[now].g*k;
	int mid=tree[tree[now].ls].g-tree[tree[pre].ls].g;
	int pmid=(l+r)/2;
	if (k<=mid) return query(tree[pre].ls,tree[now].ls,l,pmid,k);
	else return tree[tree[now].ls].s-tree[tree[pre].ls].s+query(tree[pre].rs,tree[now].rs,pmid+1,r,k-mid);
}
void solve(int l,int r,int L,int R){
//	cout<<l<<" "<<r<<" "<<L<<" "<<R<<endl; 
	if (l>r||L>R) return;
	if (l==r){
		for(int i=L;i<=R;i++) jc[i]=l;
		return;
	}
	int mid=(L+R)/2;
	int pos=0;long long ans=-2e18;
	for(int i=l;i<=r;i++){
		if (i<mid) continue;
		long long sum=-query(zz[0],zz[i],1,po,mid)+sp[n]-sp[i];
		if (sum>ans) ans=sum,pos=i;
	}
	jc[mid]=pos; 
	solve(l,pos,L,mid-1);
	solve(pos,r,mid+1,R);
}
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i].a>>a[i].b; 
	sort(a+1,a+1+n,cmp);
	for(int i=1;i<=n;i++) c[i]=a[i].b;
	for(int i=1;i<=n;i++) sp[i]=sp[i-1]+a[i].a;
	sort(c+1,c+1+n);
	for(int i=1;i<=n;i++){
		while(c[i]==c[i+1]) i++;
		mp[c[i]]=++po;
		to[po]=c[i];
	}
	zz[0]=build(1,po);
	for(int i=1;i<=n;i++) zz[i]=insert(zz[i-1],1,po,mp[a[i].b]);
//	cout<<query(zz[0],zz[n],1,po,2)<<endl; 
	solve(0,n,0,n);
//	for(int i=0;i<=n;i++) cout<<jc[i]<<endl; 
	for(int i=0;i<=n;i++) ans[i]=-query(zz[0],zz[jc[i]],1,po,i)+sp[n]-sp[jc[i]];
	while(q--){
		int x;
		cin>>x;
		cout<<ans[x]<<endl;
	}
	return 0;
}

```

时间复杂度 $O(n \log^2 n)$。
