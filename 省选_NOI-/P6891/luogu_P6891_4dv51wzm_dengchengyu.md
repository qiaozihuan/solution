这是一个非 DP 做法。另外我的做法还能顺便证明其他 DP 做法的正确性。

不妨令 $a_i>b_i$，再多记一个 $c_i=0/1$ 表示 `A` 取 $a_i$ 还是 $b_i$ 即可。

首先可以确定一些必选的位置：

- 若 $b_i>a_{i+1}$，则无解。
- 若 $a_i>a_{i+1}$，则 $i$ 必选 $b_i$。
- 若 $b_i>b_{i+1}$，则 $i+1$ 必选 $a_{i+1}$。

正反各扫一遍即可确定所有必选的位置。

现在剩下的相邻都没有必选的位置形如只有两种情况：

- $a_i\le b_{i+1}$。
- $a_i> b_i$。

按照 $a_i\le b_{i+1}$ 的位置将没有必选的连续段再分段，则每一段在最终方案里形如存在一个分界线，使得分界线之前取 $b_i$，分界线之后取 $a_i$。

考虑到分界线往后挪一位时，这一段 `A` 的数量会 $\pm 1$，因此这一段 `A` 的数量可以取在一个区间 $[l,r]$，其中 $l$ 是可以取到的最小值，$r$ 是可以取到的最大值。

之后就容易做了，合法条件是 $n\in [C+\sum l,C+\sum r]$，其中 $C$ 是一开始确定的必选位置中取到 `A` 的数量。构造也是容易的。

复杂度 $O(n)$。

::::success[AC 代码]
```cpp
int a[N],b[N],c[N];
int o[N],sm[N];
int n;
void Main() {
	cin>>n;
	n*=2;
	fo(i,1,n) cin>>a[i];
	fo(i,1,n) {
		cin>>b[i];
		if(a[i]<b[i]) swap(a[i],b[i]),c[i]=1;
	}
	fo(i,1,n-1) {
		if(b[i]>a[i+1]) return No();
		if(a[i]>a[i+1]) a[i]=b[i],o[i]=-1;
		if(b[i]>b[i+1]) b[i+1]=a[i+1],o[i+1]=1;
	} 
	fd(i,n-1,1) {
		if(a[i]>a[i+1]) a[i]=b[i],o[i]=-1;
		if(b[i]>b[i+1]) b[i+1]=a[i+1],o[i+1]=1;
	}
	int A=0;
	fo(i,1,n) if(o[i]) {
		if(o[i]==1) A+=(c[i]==0);
		if(o[i]==-1) A+=(c[i]==1);
	}
	fo(i,1,n) sm[i]=sm[i-1]+c[i];
	int L=0,R=0;
	vector<tuple<int,int,int,int>> q;
	fo(i,1,n) if(!o[i]) {
		int j=i;
		while(j<n&&!o[j+1]&&!(a[j]<b[j+1])) ++j;
		int l=1e9,r=0;
		fo(k,i-1,j) {
			int cnt=sm[k]-sm[i-1]+(j-k-(sm[j]-sm[k]));
			l=min(l,cnt);
			r=max(r,cnt);
		}
		q.eb(i,j,l,r);
		L+=l,R+=r;
		i=j;
	}
	if(n/2<A+L||A+R<n/2) return No();
	A+=L;
	for(auto &[i,j,l,r] : q) {
		int to=min(n/2-A,r-l);
		fo(k,i-1,j) {
			int cnt=sm[k]-sm[i-1]+(j-k-(sm[j]-sm[k]));
			if(cnt-l==to) {
				fo(p,i,k) o[p]=-1;
				fo(p,k+1,j) o[p]=1;
				break;
			} 
		}
		A+=to;
	}
	fo(i,1,n) {
		if(o[i]==1) {
			cout<<(c[i] ? 'B' : 'A');
		}
		else {
			cout<<(c[i] ? 'A' : 'B');
		}
	}
}
```
::::
