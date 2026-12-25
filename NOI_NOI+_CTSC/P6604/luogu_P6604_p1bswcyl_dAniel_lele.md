考虑先预处理出所有前缀/后缀中，$1\leq l\leq r\leq i$ 的 $[l,r]$ 区间最小值之和与 $i\leq l\leq r\leq n$ 的$[l,r]$ 区间最小值之和。这是容易使用笛卡尔树+前缀和求出的。

考虑如何查询。取出查询区间 $[l,r]$ 中的最小值位置记为 $v$。将所有子区间分为三部分：

* $l\leq l'\leq r'<v$；
* $v<l'\leq r'\leq r$；
* $l'\in [l,v]$，$r'\in[v,r]$。

最后一类是好求的，显然答案是 $(v-l+1)(r-v+1)a_v$，因为 $a_v$ 是区间最小值。

考虑前两类怎么求，以第一类为例。我们预处理出了后缀区间最小值之和，于是我们可以使用 $[l,n]$ 后缀区间最小值之和减去 $[v,n]$ 后缀区间最小值之和再减去跨越 $v$ 的区间最小值之和。显然难点在于第三部分。

由于 $a_v\geq\max(a_l,a_{l+1},\dots,a_{v-1})$，容易发现所有区间一定不大于 $a_v$，同时左边 $a_{l'}\sim a_{v-1}$ 不会对最小值有任何影响。也就是说，对于所有 $l'\in[l,v-1]$，对应的所有 $r'\in[v,n]$ 的所有区间最小值之和都是一样的，且均为 $l'=v$ 对应的所有 $r'\in[v,n]$ 的所有区间最小值之和。于是第一类的答案其实就是 $(v-l)(suf_v-suf_{v+1})$。

同理可以计算出第二类。时间复杂度根据不同实现在 $O(n+q)$（需要 $O(n)$ 建笛卡尔树，$O(n)-O(1)$ 最近公共祖先）和 $O(n\log n+q)$ 之间。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
using namespace std;
namespace gen{
	typedef unsigned long long ull;
	ull s,a,b,c,lastans=0;
	ull rand(){
		return s^=(a+b*lastans)%c;
	}
};
struct node{
	int minv,pos;
};
node merge(node x,node y){
	if(x.minv<y.minv) return x;
	return y;
}
node st[100005][18];
int lg[100005];
int qry(int l,int r){
	int k=lg[r-l+1];
	return merge(st[l][k],st[r-(1<<k)+1][k]).pos;
}
int fl[100005],fr[100005],a[100005];
int prec[100005],sufc[100005];
vector<pair<int,int>> vc;
int findl(int i){return fl[i]==i?fl[i]:fl[i]=findl(fl[i]);};
int findr(int i){return fr[i]==i?fr[i]:fr[i]=findr(fr[i]);}; 
signed main(){
	for(int i=2;i<=100000;i++) lg[i]=lg[i/2]+1;
	int n,q,tp=0; cin>>n>>q;
	cin>>tp;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		vc.push_back(make_pair(a[i],i));
	}
	if(tp) cin>>gen::s>>gen::a>>gen::b>>gen::c;
	sort(vc.begin(),vc.end()); reverse(vc.begin(),vc.end());
	for(auto v:vc){
		int i=v.second;
		fl[i]=i,fr[i]=i;
		int L1=i,L2=i,R1=i,R2=i;
		if(fl[i-1]){
			fl[findl(i)]=findl(i-1);
			fr[findr(i-1)]=findr(i);
			L1=findl(i-1);
		}
		if(fr[i+1]){
			fr[findr(i)]=findr(i+1);
			fl[findl(i+1)]=findl(i);
			R2=findr(i+1);
		}
		int l=L2-L1+1,r=R2-R1+1;
		prec[i]+=l*a[i];
		if(R2+1<=n) prec[R2+1]-=l*a[i];
		sufc[i]+=r*a[i];
		if(L1-1>=1) sufc[L1-1]-=r*a[i];
	}
	for(int i=1;i<=n;i++) prec[i]+=prec[i-1];
	for(int i=1;i<=n;i++) prec[i]+=prec[i-1];
	for(int i=n;i>=1;i--) sufc[i]+=sufc[i+1];
	for(int i=n;i>=1;i--) sufc[i]+=sufc[i+1];
//	for(int i=1;i<=n;i++) cout<<prec[i]<<" "<<sufc[i]<<"\n";
	for(int i=1;i<=n;i++) st[i][0].minv=a[i],st[i][0].pos=i;
	for(int j=1;j<=17;j++) for(int i=1;i+(1<<j)-1<=n;i++) st[i][j]=merge(st[i][j-1],st[i+(1<<(j-1))][j-1]);
	unsigned long long res=0;
	while(q--){
		int l,r;
		if(tp==0) cin>>l>>r;
		else{
			l=gen::rand()%n+1;
			r=gen::rand()%n+1;
			if(l>r) std::swap(l,r);
		}
//		cout<<l<<" "<<r<<"\n"; 
		int v=qry(l,r);
		int ans=(v-l+1)*(r-v+1)*a[v];
		int ptl=sufc[l]-sufc[v]-(sufc[v]-sufc[v+1])*(v-l);
		int ptr=prec[r]-prec[v]-(prec[v]-prec[v-1])*(r-v);
		int ret=(unsigned long long)(ans+ptl+ptr);
//		cout<<ret<<" "<<ans<<" "<<ptl<<" "<<ptr<<"\n";
		res^=ret;
		gen::lastans=ret;
	}
	cout<<res;
	return 0;
}
```
