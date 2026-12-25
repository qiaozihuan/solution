# [P17533 [JAG 2026 Summer Camp #1] Longest Symmetry](https://www.luogu.com.cn/problem/P17533)

人类题解，但是 DS 控制大脑了。

:::info[belike]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/06qfbrcy.webp)
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/78f9dy1q.webp)
:::
## Description
数轴上有 $n$ 个点 $x_1,x_2,\dots,x_n$。  
一个编号区间的点 $x_l,x_{l+1},\dots,x_{r-1},x_r$ 是回文的，当且仅当 $\forall i \in [0,r-l],x_{l+i}+x_{r-i}=x_l+x_r$。  
一个回文区间 $[l,r]$ 的长度为 $x_r-x_l$。

有 $m$ 次询问，每次给出 $l,r$，求出 $[l,r]$ 内最长回文子区间的长度。
## Solution
对 $x$ 差分得到相邻点的距离 $d_2,d_3,\dots,d_n$，其中 $d_i=x_i-x_{i-1}$。

那么容易得到，一个区间是回文 $[l,r]$ 的，当且仅当 $d$ 数组的 $(l,r]$ 是回文的。

对于回文区间，按照点数量的奇偶分类。  

回文判定是简单的，可以 manacher 或者 hash 加二分，这里写的是 hash 加二分。

### 奇数
预处理以每一个点 $i$ 为中心可以扩展的最长长度 $len1_i$。

考虑以 $i$ 为中心的极长回文区间 $[L=i-len1_i,R=i+len1_i]$ 对询问 $[l,r]$ 的贡献。

##### $[L,R] \subseteq [l,r]$  
贡献是 $x_R-x_L$，条件是 $l \leq L \land R \leq r$，二维偏序可以直接做。
##### $[L,R]$ 与 $[l,r]$ 相交
假设是在 $[l,r]$ 右边相交，那么条件就是 $l \leq L \land i \leq r \leq R$，贡献的右半部分是 $[x_i,x_r]$。  
只需要求出来 $x$ 最小的一个作为答案即可。  
同样可以二维偏序，区间限制可以上线段树。  

在 $[l,r]$ 左边相交同理。
##### $[l,r] \subseteq [L,R]$
那么要求 $L \leq l \leq i \leq r \leq R$，直接做有三个偏序。  
贡献的一半是 $\min(x_i-x_l,x_r-x_i)$，加一个偏序条件拆掉就行。  
看似是四个，但是拆 $\min$ 的偏序其实已经把 $i \in [l,r]$ 处理掉了。

所以是三维偏序，直接上 cdq。
### 偶数
预处理以每一条线段 $x_{i-1},x_i$ 为中心可以扩展的最长长度 $len2_i$。

考虑以 $[i-1,i]$ 为中心的极长回文区间 $[L=i-len2_i-1,R=i+len2_i]$ 对询问 $[l,r]$ 的贡献。

$[L,R] \subseteq [l,r]$  和 $[L,R]$ 与 $[l,r]$ 相交两个情况其实是和奇数情况一致的，改一下参数就行。

对于 $[l,r] \subseteq [L,R]$，贡献是 $d_i+2\min(x_{i-1}-x_l,x_r-x_i)=\min(x_i+x_{i-1}-2x_l,2x_r-x_i-x_{i-1})$。

加一个偏序条件拆掉 $\min$，同样可以做到只有三维偏序，直接上 cdq 分治即可。

### Complexty
一共十个情况，六个是二维偏序四个是三维偏序，瓶颈是 cdq 三维偏序。  
所以时间复杂度是 $O((n+q)\log(n+q)\log n)$，空间复杂度是 $O(n+q)$。
## Code
喜提场上一血 + 最劣解。  
写的又臭又长。 

场上比较懒写了单模哈希，很容易会被卡，换了几个模数才过，不建议模仿。
:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=2e5+5,B=998244353,P=1e9+9;
int n,q;
int a[N],d[N];
ll h1[N],h2[N],pw[N];
ll ha1(int l,int r){
	if(l>r) return 0;
	return (h1[r]-h1[l-1]*pw[r-l+1]%P+P)%P;
}
ll ha2(int l,int r){
	if(l>r) return 0;
	return (h2[l]-h2[r+1]*pw[r-l+1]%P+P)%P;
}
int len1[N],len2[N];
int ql[N],qr[N];
int ans[N];
void chk(int &x,int y){x=max(x,y);}
namespace In{
	// point : max {ql <= i-len && i+len <= qr}x_{i+len}-x_{i-len}
	int t[N];
	void updt(int p,int x){
		while(p) chk(t[p],x),p&=p-1;
	}
	int ma(int p){
		int res=0;
		while(p<=n) chk(res,t[p]),p+=p&-p;
		return res;
	}
	vector <int> upd[N],qry[N];
	void solve(){
		rep(i,1,q) qry[qr[i]].push_back(i);
		rep(i,1,n) upd[i+len1[i]].push_back(i-len1[i]);
		rep(i,1,n){
			for(int x:upd[i]) updt(x,a[i]-a[x]);
			for(int id:qry[i]) chk(ans[id],ma(ql[id]));
		}
	}
	void Solve(){
		rep(i,1,n) qry[i].clear(),upd[i].clear();
		rep(i,1,n) t[i]=0;
		rep(i,1,q) qry[qr[i]].push_back(i);
		rep(i,2,n) upd[i+len2[i]].push_back(i-len2[i]-1);
		rep(i,1,n){
			for(int x:upd[i]) updt(x,a[i]-a[x]);
			for(int id:qry[i]) chk(ans[id],ma(ql[id]));
		}
		
	}
}
namespace LR{
	//point : max{i-len<=l<=i i+len<=r} i
	//point : min{i<=r<=i+len l<=i-len} i 
	int t[N<<2];
	#define ls p<<1
	#define rs p<<1|1
	#define mid ((pl+pr)>>1)
	void upd(int p,int pl,int pr,int l,int r,int x){
		if(l<=pl&&pr<=r) return chk(t[p],x);
		if(l<=mid) upd(ls,pl,mid,l,r,x);
		if(r>mid) upd(rs,mid+1,pr,l,r,x);
	}
	int query(int p,int pl,int pr,int x){
		if(pl==pr) return t[p];
		int res=t[p];
		chk(res,x<=mid?query(ls,pl,mid,x):query(rs,mid+1,pr,x));
		return res;
	}
	vector <int> val[N],qry[N];
	void solve(){
		rep(i,1,n<<2) t[i]=-1e9;
		rep(i,1,n) val[i+len1[i]].push_back(i);
		rep(i,1,q) qry[qr[i]].push_back(i);
		rep(i,1,n){
			for(int x:val[i]) upd(1,1,n,x-len1[x],x,x);
			for(int x:qry[i]){
				int y=query(1,1,n,ql[x]);
				if(y>0) chk(ans[x],(a[y]-a[ql[x]])*2);
			}
		}
		rep(i,1,n) val[i].clear(),qry[i].clear();
		rep(i,1,n<<2) t[i]=-1e9;
		rep(i,1,n) val[i-len1[i]].push_back(i);
		rep(i,1,q) qry[ql[i]].push_back(i);
		per(i,n,1){
			for(int x:val[i]) upd(1,1,n,x,x+len1[x],-x);
			for(int x:qry[i]){
				int y=-query(1,1,n,qr[x]);
				if(y>n) continue;
				chk(ans[x],(a[qr[x]]-a[y])*2);
			}
		}
	}
	void Solve(){
		rep(i,1,n) val[i].clear(),qry[i].clear();
		rep(i,2,n) val[i+len2[i]].push_back(i);
		rep(i,1,q) qry[qr[i]].push_back(i);
		rep(i,1,n<<2) t[i]=-1e9;
		rep(i,1,n){
			for(int x:val[i]) upd(1,1,n,x-len2[x]-1,x,x);
			for(int x:qry[i]){
				int y=query(1,1,n,ql[x]);
				if(y<=0) continue;
				int r=y*2-ql[x]-1;
				chk(ans[x],a[r]-a[ql[x]]);
			}
		}
		rep(i,1,n) val[i].clear(),qry[i].clear();
		rep(i,1,n<<2) t[i]=-1e9;
		rep(i,2,n) val[i-len2[i]-1].push_back(i);
		rep(i,1,q) qry[ql[i]].push_back(i);
		per(i,n,1){
			for(int x:val[i]) upd(1,1,n,x,x+len2[x],-x);
			for(int x:qry[i]){
				int y=-query(1,1,n,qr[x]);
				if(y>n) continue;
				int l=y-(qr[x]-y+1);
				chk(ans[x],a[qr[x]]-a[l]);
			}
		}
	}
	#undef mid
}
namespace Out{
	// i-len <=ql&&qr<=i+len
	// max{2x_i >= x_ql+x_qr} x_i - x_ql 
	// x_qr- min{2x_i <=x_ql+x_qr}_x_i +max {-x_i}
	const int M=N*2,INF=1e18;
	struct op{
		int x,y,z,v,id;
	}o[M];
	int cnt;
	int t[N];
	void upd(int p,int x){
		while(p) chk(t[p],x),p&=p-1;
	}
	void clr(int p){
		while(p) t[p]=-INF,p&=p-1;
	}
	int qry(int p){
		int res=-INF;
		while(p<=n) chk(res,t[p]),p+=p&-p;
		return res;
	}
	int res[N];
	void cdq(int l,int r){
		if(l==r) return;
		int mid=(l+r)>>1;
		cdq(l,mid);
		cdq(mid+1,r);
		int j=l;
		rep(i,mid+1,r){
			while(j<=mid&&o[i].y<=o[j].y){
				if(!o[j].id) upd(o[j].z,o[j].v);
				++j;
			}
			if(o[i].id) chk(res[o[i].id],qry(o[i].z));
		}
		rep(i,l,j-1) clr(o[i].z);
		inplace_merge(o+l,o+mid+1,o+r+1,[](op x,op y){return x.y>y.y;});
	}
	void solve(){
		cnt=0;
		rep(i,1,n) o[++cnt]={i-len1[i],2*a[i],i+len1[i],-a[i],0};
		rep(i,1,q) o[++cnt]={ql[i],a[ql[i]]+a[qr[i]],qr[i],0,i};
		sort(o+1,o+cnt+1,[](op x,op y){return x.x==y.x?x.id<y.id:x.x<y.x;});
		rep(i,1,n) t[i]=-INF;
		rep(i,1,q) res[i]=-INF;
		cdq(1,cnt);
		rep(i,1,q) if(res[i]>-INF/2) chk(ans[i],2*(a[qr[i]]+res[i]));
		cnt=0;
		rep(i,1,n) o[++cnt]={i-len1[i],-2*a[i],i+len1[i],a[i],0};
		rep(i,1,q) o[++cnt]={ql[i],-a[ql[i]]-a[qr[i]],qr[i],0,i};
		sort(o+1,o+cnt+1,[](op x,op y){return x.x==y.x?x.id<y.id:x.x<y.x;});
		rep(i,1,n) t[i]=-INF;
		rep(i,1,q) res[i]=-INF;
		cdq(1,cnt);
		rep(i,1,q) if(res[i]>-INF/2) chk(ans[i],2*(res[i]-a[ql[i]]));
	}
	void Solve(){
		cnt=0;
		rep(i,2,n) o[++cnt]={i-len2[i]-1,a[i]+a[i-1],i+len2[i],-a[i]-a[i-1],0};
		rep(i,1,q) o[++cnt]={ql[i],a[ql[i]]+a[qr[i]],qr[i],0,i};
		sort(o+1,o+cnt+1,[](op x,op y){return x.x==y.x?x.id<y.id:x.x<y.x;});
		rep(i,1,n) t[i]=-INF;
		rep(i,1,q) res[i]=-INF;
		cdq(1,cnt);
		rep(i,1,q) if(res[i]>-INF/2) chk(ans[i],2*a[qr[i]]+res[i]);
		cnt=0;
		rep(i,2,n) o[++cnt]={i-len2[i]-1,-a[i]-a[i-1],i+len2[i],a[i]+a[i-1],0};
		rep(i,1,q) o[++cnt]={ql[i],-a[ql[i]]-a[qr[i]],qr[i],0,i};
		sort(o+1,o+cnt+1,[](op x,op y){return x.x==y.x?x.id<y.id:x.x<y.x;});
		rep(i,1,n) t[i]=-INF;
		rep(i,1,q) res[i]=-INF;
		cdq(1,cnt);
		rep(i,1,q) if(res[i]>-INF/2) chk(ans[i],res[i]-2*a[ql[i]]);
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	rep(i,1,n) cin>>a[i],d[i]=a[i]-a[i-1];
	pw[0]=1;
	rep(i,1,n) pw[i]=pw[i-1]*B%P;
	rep(i,2,n) h1[i]=(h1[i-1]*B+d[i])%P;
	per(i,n,2) h2[i]=(h2[i+1]*B+d[i])%P;
	rep(i,1,n){
		int l=0,r=min(i-1,n-i);
		while(l<r){
			int mid=(l+r+1)>>1;
			if(ha1(i+1,i+mid)==ha2(i-mid+1,i)) l=mid;
			else r=mid-1;
		}
		len1[i]=l;
	}
	rep(i,2,n){
		int l=0,r=min(i-2,n-i);
		while(l<r){
			int mid=(l+r+1)>>1;
			if(ha1(i+1,i+mid)==ha2(i-mid,i-1)) l=mid;
			else r=mid-1;
		}
		len2[i]=l;
	}
	cin>>q;
	rep(i,1,q){
		int l,r;
		cin>>l>>r;
		ql[i]=l,qr[i]=r;
	}
	In::solve();
	In::Solve();
	LR::solve();
	LR::Solve();
	Out::solve();
	Out::Solve();
	rep(i,1,q) cout<<ans[i]<<'\n';
	return 0;
}

```
:::
