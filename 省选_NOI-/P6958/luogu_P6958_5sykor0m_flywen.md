因为 $k$ 是 $O(n^2)$ 量级，所以考虑将第 $k$ 小通过二分答案转化为计数小于等于 $mid$ 的方案数有多少。

记 $\Delta_{1,i}=\sum_{j=1}^ib_j-a_j,\Delta_{2,i}=\sum_{j=1}^ic_j-b_j$。

对于区间 $[x-r+1,x]$ 和 $[y-r+1,y]$，其中 $x<y$。

当 $x<y-r+1$ 时：

$$\sum_{i=1}^na_i+(\Delta_{1,x}-\Delta_{1,x-r})+(\Delta_{1,y}-\Delta_{1,y-r})$$

当 $x\geq y-r+1$ 时：

$$\begin{aligned}&\sum_{i=1}^na_i+\Delta_{1,y}-\Delta_{1,x-r}+\Delta_{2,x}-\Delta_{2,y-r}\\=&\sum_{i=1}^na_i+(\Delta_{2,x}-\Delta_{1,x-r})+(\Delta_{1,y}-\Delta_{2,y-r})\end{aligned}$$

离线扫描 $y$ 进行二维数点即可，时间复杂度 $O(n\log n\log \sum c_i)$

```cpp
ll chk(ll mid){
	ll cnt=0;
	//Case #1
	for(int i=1;i<=len;++i)bs[i]=0;
	for(int y=(m<<1);y<=n;++y){
		add(v[y-m],1);
		cnt+=qry(upper_bound(sv+1,sv+len+1,mid-d1[y]+d1[y-m]-s)-sv-1);
	}
	//Case #2
	for(int i=1;i<=len2;++i)bs[i]=0;
	for(int y=m+1;y<=n;++y){
		add(v2[y-1],1);if(y-m>=m)add(v2[y-m],-1);
		cnt+=qry(upper_bound(sv2+1,sv2+len2+1,mid-d1[y]+d2[y-m]-s)-sv2-1);
	}
	return cnt;
}

multiset<ll>st;
ll mx(){
	ll res=0,mx=0;
	for(int x=m;x<=n-m;++x)v[x]=d1[x]-d1[x-m];
	for(int y=(m<<1);y<=n;++y){
		mx=max(mx,v[y-m]);
		res=max(res,d1[y]-d1[y-m]+s+mx);
	}
	if(m==1)return res;
	for(int x=m;x<n;++x)v[x]=d2[x]-d1[x-m];
	for(int y=m+1;y<=n;++y){
		st.insert(v[y-1]);
		if(y-m>=m)st.erase(st.find(v[y-m]));
		res=max(res,d1[y]-d2[y-m]+s+*st.rbegin());
	}
	return res;
}

int main(){
	scanf("%d%d%lld",&n,&m,&k);ll l=0,r=0,ans=0;
	for(int i=1;i<=n;++i)scanf("%lld",&a[i]),l+=a[i];s=ans=l;
	for(int i=1;i<=n;++i)scanf("%lld",&b[i]),d1[i]=b[i]-a[i]+d1[i-1];
	for(int i=1;i<=n;++i)scanf("%lld",&c[i]),d2[i]=c[i]-b[i]+d2[i-1];
	r=mx()+1;
	//Case #1
	for(int x=m;x<=n-m;++x)v[x]=sv[++len]=d1[x]-d1[x-m];
	sort(sv+1,sv+len+1);len=unique(sv+1,sv+len+1)-sv-1;
	for(int x=m;x<=n-m;++x)v[x]=lower_bound(sv+1,sv+len+1,v[x])-sv;
	//Case #2
	for(int x=m;x<n;++x)v2[x]=sv2[++len2]=d2[x]-d1[x-m];
	sort(sv2+1,sv2+len2+1);len2=unique(sv2+1,sv2+len2+1)-sv2-1;
	for(int x=m;x<n;++x)v2[x]=lower_bound(sv2+1,sv2+len2+1,v2[x])-sv2;
	while(l<r){
		ll mid=(l+r)>>1;
		if(chk(mid)>=k)r=mid,ans=mid;
		else l=mid+1;
	}
	printf("%lld",ans);
	return 0;
}
```
