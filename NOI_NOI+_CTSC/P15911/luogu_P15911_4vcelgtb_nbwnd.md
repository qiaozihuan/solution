### P15911 [TOPC 2024] Game of Rounding

考虑解决最大化问题。

先来化式子，设最大值为 $x$，那么对于 $l$ 要求存在一个 $r$ 使得：
$$
\lfloor\frac{pre_r-pre_{l-1}}{r-l+1}+\frac{1}{2}\rfloor= x 
$$
等价于：
$$
\frac{pre_r-pre_{l-1}}{r-l+1}+\frac{1}{2}\ge x
$$
为了方便同时 $\times 2$ 不难得到：
$$
-2xr+2pre_r+r\ge -2xl+2x+2pre_{l-1}+l-1
$$
显然答案满足单调性，可以直接二分，然后套用该式，不难使用李超线段树求解。

考虑解决最小次数。

不难考虑到线段树二分，但是由于我们每次的 $x$ 不同，不太好维护。

考虑整体二分，依次加入 $mid\to l$ 的边，到达询问的 $l$ 就判断是否满足条件，不难向下分治得到答案。

::::info[Code]
```cpp
void solve(int l,int r,vector<question> q)
{
	if(q.empty()) return;
	if(l==r)
	{
		for(auto v:q) ans[v.id]=l;
		return;
	}
	clear();
	int mid=(l+r)>>1;
	for(auto &v:q) v.l=max(v.l,l);
	sort(q.begin(),q.end(),cmp);
	vector<question> ql,qr;
	while(!q.empty()&&q.back().l>mid) 
		qr.push_back(q.back()),q.pop_back();
	for(int i=mid;i>=l;i--)
	{
		update(rt,1,1e9,i);
		while(!q.empty()&&q.back().l==i)
		{
			int res=query(rt,1,1e9,q.back().x);
			if(res>=q.back().limit) ql.push_back(q.back());
			else qr.push_back(q.back());
			q.pop_back();
		}
	}
	solve(l,mid,ql);
	solve(mid+1,r,qr);
}

void solve()
{
	clear();
	q.clear();
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) pre[i]=pre[i-1]+a[i];
	for(int i=1;i<=n;i++) li[i]={-2*i,i+2*pre[i]};
	for(int i=n;i>=1;i--)
	{
		update(rt,1,1e9,i);
		int r=1e9,l=0;
		while(r>=l)
		{
			int mid=(l+r)>>1;
			int val=2*pre[i-1]-2*mid*i+2*mid+i-1;
			if(query(rt,1,1e9,mid)>=val)
				l=mid+1,limit[i]=mid;
			else r=mid-1;
		}
		q.push_back({i,i,n,limit[i],2*pre[i-1]-2*limit[i]*i+2*limit[i]+i-1});
	}
	solve(1,n,q);
	for(int i=1;i<=n;i++) cout<<ans[i]-i+1<<" ";
	cout<<endl;
}
```
::::
