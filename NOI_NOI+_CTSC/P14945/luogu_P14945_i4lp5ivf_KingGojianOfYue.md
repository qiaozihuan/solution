512MB 似乎不太允许我们在线，考虑离线算法。

考虑对行进行猫树分治，总共其实是对于 $n$ 个 `bitset`：$n^2\log n$ 次在某个位置并上一个数，$q$ 次区间查询并。

直接无脑硬上分块的话可以做到 $O(1)$ 修 $O(\frac{n\sqrt n}{w})$ 查，总复杂度是 $O(n^2\log n+\frac{qn\sqrt n}{w})$ 的。好像很劣，由于神秘原因，跑得比用老哥数据结构的要快不少。

代码：

```cpp
constexpr int N=2003;
constexpr int B=45;
constexpr int block=N/B+1;
bitset<N>st[B+5],now[2005],ans[500005];
int n,q,a[N][N],bl[N],L[B+5],R[B+5];
struct node{int l1,r1,l2,r2;}ask[500005];
vector<int>as[N];
inline void work(int k){
	for(int i=1;i<=n;++i)now[i].set(a[k][i]),st[bl[i]].set(a[k][i]);
	for(auto it:as[k]){
		int l=ask[it].l2,r=ask[it].r2;
		if(bl[l]+1>=bl[r]){
			for(int i=l;i<=r;++i)ans[it]|=now[i];
		}else{
			for(int i=R[bl[l]];i>=l;--i)ans[it]|=now[i];
			for(int i=L[bl[r]];i<=r;++i)ans[it]|=now[i];
			for(int i=bl[l]+1;i<bl[r];++i)ans[it]|=st[i];
		}
	}
}
inline void solve(int lr,int rr,const vector<int>&v){
	if(v.empty())return;
	int mid=(lr+rr)>>1;
	vector<int>vl,vr;
	for(auto it:v){
		if(ask[it].r1<mid  ){vl.emplace_back(it);continue;}
		if(ask[it].l1>mid+1){vr.emplace_back(it);continue;}
		if(ask[it].l1<mid+1)as[ask[it].l1].emplace_back(it);
		if(ask[it].r1>mid  )as[ask[it].r1].emplace_back(it);
	}
	for(int c=mid  ;c>=lr;--c)work(c);
	for(int c=mid  ;c>=lr;--c)for(int i=1;i<=n;++i)now[i].reset(a[c][i]),st[bl[i]].reset(a[c][i]);
	for(int c=mid+1;c<=rr;++c)work(c);
	for(int c=mid+1;c<=rr;++c)for(int i=1;i<=n;++i)now[i].reset(a[c][i]),st[bl[i]].reset(a[c][i]);
	for(int i=lr;i<=rr;++i)as[i].clear();
	solve(lr,mid,vl),solve(mid+1,rr,vr);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)for(int j=1;j<=n;++j)cin>>a[i][j];
	fill(bl+1,bl+min(n,block)+1,1);for(int i=block+1;i<=n;++i)bl[i]=bl[i-block]+1;
	for(int i=1;i<=bl[n];++i)L[i]=(i-1)*block+1,R[i]=min(i*block,n);
	cin>>q;
	for(int i=1;i<=q;++i)cin>>ask[i].l1>>ask[i].r1>>ask[i].l2>>ask[i].r2;
	vector<int>c(q);
	for(int i=0;i<q;++i)c[i]=i+1;
	solve(1,n,c);
	for(int i=1;i<=q;++i)cout<<ans[i].count()<<'\n';
	return 0;
}
```
