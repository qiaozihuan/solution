分两种情况，第一种是第二次选的区间在原来的 $s$ 中没被切断，那么直接枚举起点，然后第一次选的区间就必然是两边的子区间，简单算贡献即可。然后是第二次选的区间在原来的 $s$ 中被切断了，考虑先记 $a_i$ 表示 $s[i,n]$ 与 $t$ 的最长公共前缀，$b_i$ 表示 $s[1,i]$ 与 $t$ 的最长公共后缀，那么如果枚举起点 $i$ 和终点 $j$，那么可以凑成 $t$ 当且仅当 $a_i+b_j\ge m$，然后选的第一个区间的方案数就是满足 $x_i\le a_i,y_i\le b_i,x_i+y_i=m$ 的 $(x_i,y_i)$ 的方案数，可以发现是 $a_i+b_i-m+1$。优化就将起点从后往前扫，然后使用树状数组维护 $b_i\ge m-a_i$ 的个数和 $b_i$ 的和即可。时间复杂度 $\mathcal O(n\log n)$。

```cpp
int n,m,ans,a[400005],b[400005],tr[2][400005];
string s,t;
void add(int op,int x,int k){while(x)tr[op][x]+=k,x-=x&-x;}
int query(int op,int x){int ans=0;while(x<=m)ans+=tr[op][x],x+=x&-x;return ans;}
int c(int x){return x*(x+1)/2;}
int lcp(int i){
	int l=1,r=min(m,n-i+1),ans=0;
	while(l<=r){
		int mid=l+r>>1;
		if(hs1.qry1(i,i+mid-1)==hs2.qry1(1,mid)&&hs1.qry2(i,i+mid-1)==hs2.qry2(1,mid))ans=mid,l=mid+1;
		else r=mid-1;
	}
	return ans;
}
int lcs(int i){
	int l=1,r=min(m,i),ans=0;
	while(l<=r){
		int mid=l+r>>1;
		if(hs1.qry1(i-mid+1,i)==hs2.qry1(m-mid+1,m)&&hs1.qry2(i-mid+1,i)==hs2.qry2(m-mid+1,m))ans=mid,l=mid+1;
		else r=mid-1;
	}
	return ans;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>s>>t,n=s.size(),m=t.size(),s=" "+s,t=" "+t,hs1.init(n,s),hs2.init(m,t);
	for(int i=1;i<=n-m+1;i++)if(hs1.qry1(i,i+m-1)==hs2.qry1(1,m)&&hs1.qry2(i,i+m-1)==hs2.qry2(1,m))ans+=c(i-1)+c(n-i-m+1);
	for(int i=1;i<=n;i++){
		a[i]=lcp(i),b[i]=lcs(i);
		if(a[i]==m)a[i]--;if(b[i]==m)b[i]--;
	}
	for(int i=n-m;i;i--){
		add(0,b[i+m],1),add(1,b[i+m],b[i+m]);
		ans+=query(0,m-a[i])*(a[i]-m+1)+query(1,m-a[i]);
	}
	cout<<ans;
}
```
