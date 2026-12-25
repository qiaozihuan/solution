这种搞笑东西也能被扔到公开赛里的？？？？

将值域区间 $[L,R]$ 的价值记作 $w(L,R)$。

首先 $[l_i,r_i]$ 是乱序给出的，我们可以强制钦定 $l_i$ 从小到大，容易发现对于某个区间 $[l_j,r_j]$，如果存在另一个 $j\ne k$ 使得 $[l_j,r_j]\subseteq[l_k,r_k]$，那么可以不考虑 $j$ 对所有 $w(L,R)$ 的贡献，因为 $w(L,R)$ 是对所有的 $1\sim m$ 取最大值。所以我们可以**忽略所有被其他区间包含的区间**。

考虑找一下 $w(L,R)$ 的性质。那么发现如果 $w(L,R)\ge 4$，因为 $a_i$ 是互不相同的，那么每个单点最多贡献 $1$，我们可以令 $w(L,R)=t$，在 $t\ge 4$ 时找到一个分界线 $k\in[L,R)$，使得 $|w(L,k)-w(k+1,R)|\leq 1$，此时一定有 $w(L,k)w(k+1,R)\ge w(L,R)=t\ge 4$。（$w\in\Z$，且 $w(L,k)$ 连续）

注意到 $w(L,R)=1$ 对答案没有贡献，所以可以找出来 $w(L,R)\in\lbrace2,3\rbrace$ 的所有区间。我们可以要求这些值域区间 $[L,R]$ 都只在某个区间 $[l_i,r_i]$ 中的点上取，这样做一定不会漏过最优解，并且不会比最优答案得出更优的错解。具体的维护方法就是将所有区间排序，$l$ 有序时，由于没有包含所以 $r$ 一定有序。扫描线序列维，```std::set``` 维护所有的数，新加入点时加入所有 $w(L,R)=2,3$ 且与这个点有关的区间。由于每个点贡献 $O(1)$ 个区间所以总区间个数是 $O(n)$ 的。

然后再扫描线值域维进行 dp，经典套路，由于乘积很大所以可以转化为取 $\log$ 求和。令 $w=2$ 的权值为 $1$，$w=3$ 的权值为 $\log_23$，最大化不交区间的权值和即可，真实乘积作为 dp 转移过程中的属性维护即可。

时间复杂度 $O(n\log n)$。


```cpp
int n,____,m,a[maxn];
const double A=1;
const double B=1.5849625007211563;
double f[maxn];
int g[maxn];
vector<int>g2[maxn],g3[maxn];
void solve(){
	n=read(),____=read();
	F(i,1,n)a[i]=read();
	vector<pii>Readin,vec;
	F(_,1,____){
		int l=read(),r=read();
		Readin.push_back(mkp(l,r));
	}
	sort(Readin.begin(),Readin.end(),[&](pii x,pii y){
		return x.fi==y.fi?x.se>y.se:x.fi<y.fi;
	});
	int mxr=0;
	for(auto [l,r]:Readin)if(r>mxr)mxr=r,vec.push_back(mkp(l,r));
	set<int>st;
	vector<pii>V2,V3;
	int lstl=n+2,lstr=0;
	for(auto [l,r]:vec){
		F(i,lstl,min(l-1,lstr))st.erase(a[i]);
		F(i,max(l,lstr+1),r){
			st.insert(a[i]);
			auto it=st.find(a[i]);
			int x=0,y=0;
			if(it!=st.begin())x=*prev(it);
			if(next(it)!=st.end())y=*next(it);
			if(x)V2.push_back(mkp(x,a[i]));
			if(y)V2.push_back(mkp(a[i],y));
			if(x&&y)V3.push_back(mkp(x,y));
			if(x){
				auto it1=prev(it);
				if(it1!=st.begin())V3.push_back(mkp(*prev(it1),a[i]));
			}
			if(y){
				auto it2=next(it);
				if(next(it2)!=st.end())V3.push_back(mkp(a[i],*next(it2)));
			}
		}
		lstl=l,lstr=r;
	}
	for(auto [l,r]:V2)g2[r].push_back(l);
	for(auto [l,r]:V3)g3[r].push_back(l);
	f[0]=0,g[0]=1;
	F(i,1,n){
		f[i]=f[i-1],g[i]=g[i-1];
		for(int j:g2[i]){
			const double val=f[j-1]+A;
			if(val>f[i])f[i]=val,g[i]=2ll*g[j-1]%mod;
		}
		for(int j:g3[i]){
			const double val=f[j-1]+B;
			if(val>f[i])f[i]=val,g[i]=3ll*g[j-1]%mod;
		}
	}
	printf("%d",g[n]);
}
```
