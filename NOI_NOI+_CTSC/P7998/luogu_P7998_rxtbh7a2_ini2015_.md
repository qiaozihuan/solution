有点百万富翁的感觉 qwq。

看到 $1.9813035$ 的奇怪限制，我们考虑 dp 出最小代价。

首先你发现真正有用的是区间长度，所以你记 $f_i$ 为已知 $q$ 在一个长度为 $i$ 的区间，你要找到 $q$ 的最小代价，观察发现你每次询问的区间 $[l,r]$ 一定满足 $l-1=n-r$，于是我们的转移式子就是：
$$f_i=\min_{\lceil \frac {i-1} 2\rceil\le j< i}f_j+\frac{1}{2j+2-i}$$
我们可以分段打表记录每个 $i$ 对应的最优决策，可以做到 $O(n)$，然而比较不牛，考虑一下正解。

我们发现 $\frac{1}{x}$ 是具有凸性的，也就是说 $f_i$ 具有决策单调性，使用二分队列来做决策单调性优化 dp，可以做到 $O(n\log n)$。

太久没写决策单调性优化 dp 了，写的很难看/kk。
```
const int N=1e5+5;
int n,m,T;
int p[N]; db f[N];
db w(int j,int i){
	if(j<(i+1)/2)return 1000000-j;
	return f[j]+1.0/(2*j+2-i);
}
pii query(int ql,int qr){
	cout<<"? "<<ql<<" "<<qr<<endl;
	int u,v; cin>>u>>v;
	return mkp(u,v);
}
int solve(int l,int r){
	if(l==r)return l;
	pii t=query(r-p[r-l+1],l+p[r-l+1]);
	if(t.se==0)return solve(t.fi+1,r);
	if(t.se==1)return t.fi;
	return solve(l,t.fi-1);
}
struct Opt{int l,r,id;}stk[N];
int hh,tt;
int main(){
	cin>>n;
	hh=tt=1;
	stk[1]=(Opt){2,n,1};
	for(int i=2;i<=n;i++){
		p[i]=stk[hh].id; f[i]=w(p[i],i);
		stk[hh].l=i+1; if(stk[hh].l>stk[hh].r)hh++;
		while(hh<=tt&&w(stk[tt].id,stk[tt].l)>w(i,stk[tt].l))tt--;
		int L=stk[tt].l,R=stk[tt].r;
		if(hh<=tt){
			if(w(stk[tt].id,stk[tt].r)>w(i,stk[tt].r)){
				while(L<R){
					int mid=(L+R+1)>>1;
					if(w(stk[tt].id,mid)>w(i,mid))R=mid-1;
					else L=mid;
				}
				stk[tt].r=R;
			}
			int qr=stk[tt].r;
			if(qr!=n)stk[++tt]=(Opt){qr+1,n,i};
		}
		else stk[++tt]=(Opt){i+1,n,i};
	}
	int ans=solve(1,n);
	cout<<"! "<<ans<<endl;
}
```
