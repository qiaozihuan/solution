::::info[AI 使用说明]

使用 gemini 提供卡常方法。

::::

将 $a,b$ 中每种数值分别看作左、右部点，对每个位置连边 $(a_i,b_i)$。由于选出的集合不能有交且要覆盖所有位置，每个连通块要么全选左部点，要么全选右部点。设连通块左、右部点数分别为 $sum,sum2$，则单块代价为 $\min(sum,sum2)$，$k=0$ 直接并查集维护即可。

对于 $k=1,2$，修改一个数等价于删去一条边 $(a_i,b_i)$，再从 $a_i$ 或 $b_i$ 连出一条新边。删边可以用缺一分治配合可撤销并查集维护，分治到叶子 $l=r$ 时图中恰好删去了第 $l$ 条边。

记每个连通块的点数差 $d=|sum-sum2|$。合并两个同号连通块（如都满足 $sum\ge sum2$）答案不变；合并两个异号连通块答案会增加 $\min(d_x,d_y)$。设在叶子处保留的端点所在连通块为 $x$：
- $k=1$ 时希望增量尽量为 $0$。只要 $x$ 不是孤立点，或者图中存在其他同号连通块或 $sum=sum2$ 的连通块，连过去答案就不变；否则答案只能加 $1$。
- $k=2$ 时希望增量尽量大。贪心找异号连通块中 $d_y$ 最大的一个连边（或连向新值令 $d_y=1$），最大增量为 $\min(d_x,\max(1,d_y))$。

在回滚并查集中维护 $d$ 的桶时，为了避免 `multiset` 多一个 $\log$ 被卡常，注意到值域不超过 $n$，可以用 `unsigned long long` 在计数桶上套一个三层 $64$ 叉位图树压位，使插入、删除和查最大值均为 $\mathcal O(1)$。

总时间复杂度 $\mathcal O(n\log n\alpha(n))$。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;

namespace Firefly{
	const int N=400005;
	int T,n,k;
	int to[N],a[N],b[N],c[N];
	int cnt,cntp,nowsum,c0,c1,c2;
	int f1[N],f2[N];
	ull b1[(N>>6)+5],b2[(N>>12)+5],b3;
	ull d1[(N>>6)+5],d2[(N>>12)+5],d3;
	void ins1(int x){
		if(!x)return;
		c1++;
		if(!f1[x]){
			b1[x>>6]|=1ull<<(x&63);
			b2[x>>12]|=1ull<<((x>>6)&63);
			b3|=1ull<<(x>>12);
		}
		f1[x]++;
	}
	void del1(int x){
		if(!x)return;
		c1--;
		f1[x]--;
		if(!f1[x]){
			b1[x>>6]^=1ull<<(x&63);
			if(!b1[x>>6]){
				b2[x>>12]^=1ull<<((x>>6)&63);
				if(!b2[x>>12])b3^=1ull<<(x>>12);
			}
		}
	}
	int mx1(){
		if(!b3)return 0;
		int i=__lg(b3);
		int j=(i<<6)|__lg(b2[i]);
		return (j<<6)|__lg(b1[j]);
	}
	void ins2(int x){
		if(!x)return;
		c2++;
		if(!f2[x]){
			d1[x>>6]|=1ull<<(x&63);
			d2[x>>12]|=1ull<<((x>>6)&63);
			d3|=1ull<<(x>>12);
		}
		f2[x]++;
	}
	void del2(int x){
		if(!x)return;
		c2--;
		f2[x]--;
		if(!f2[x]){
			d1[x>>6]^=1ull<<(x&63);
			if(!d1[x>>6]){
				d2[x>>12]^=1ull<<((x>>6)&63);
				if(!d2[x>>12])d3^=1ull<<(x>>12);
			}
		}
	}
	int mx2(){
		if(!d3)return 0;
		int i=__lg(d3);
		int j=(i<<6)|__lg(d2[i]);
		return (j<<6)|__lg(d1[j]);
	}
	namespace dsu{
		int sum[N],sum2[N],fa[N],siz[N],top;
		pair<int,int>stk[N];
		void add_comp(int x){
			if(sum[x]>sum2[x]){
				ins1(sum[x]-sum2[x]);
				nowsum+=sum2[x];
			}else if(sum2[x]>sum[x]){
				ins2(sum2[x]-sum[x]);
				nowsum+=sum[x];
			}else{
				c0++;
				nowsum+=sum[x];
			}
		}
		void del_comp(int x){
			if(sum[x]>sum2[x]){
				del1(sum[x]-sum2[x]);
				nowsum-=sum2[x];
			}else if(sum2[x]>sum[x]){
				del2(sum2[x]-sum[x]);
				nowsum-=sum[x];
			}else{
				c0--;
				nowsum-=sum[x];
			}
		}
		void init(){
			top=0;
			nowsum=0;
			c0=0;
			c1=0;
			c2=0;
			b3=0;
			d3=0;
			for(int i=0;i<=n;i++){
				f1[i]=0;
				f2[i]=0;
			}
			for(int i=0;i<=(n>>6)+1;i++){
				b1[i]=0;
				d1[i]=0;
			}
			for(int i=0;i<=(n>>12)+1;i++){
				b2[i]=0;
				d2[i]=0;
			}
			for(int i=1;i<=cnt;i++){
				sum[i]=0;
				sum2[i]=0;
				siz[i]=1;
				fa[i]=i;
				if(i<=cntp){
					sum[i]=1;
					ins1(1);
				}else{
					sum2[i]=1;
					ins2(1);
				}
			}
		}
		int Find(int x){
			while(x!=fa[x])x=fa[x];
			return x;
		}
		void Union(int x,int y){
			x=Find(x);
			y=Find(y);
			if(x==y){
				top++;
				stk[top]={-1,-1};
				return;
			}
			if(siz[x]<siz[y])swap(x,y);
			siz[x]+=siz[y];
			del_comp(x);
			del_comp(y);
			fa[y]=x;
			sum[x]+=sum[y];
			sum2[x]+=sum2[y];
			add_comp(x);
			top++;
			stk[top]={x,y};
		}
		void undo(){
			int x=stk[top].first;
			int y=stk[top].second;
			top--;
			if(x==-1&&y==-1)return;
			siz[x]-=siz[y];
			fa[y]=y;
			del_comp(x);
			sum[x]-=sum[y];
			sum2[x]-=sum2[y];
			add_comp(x);
			add_comp(y);
		}
	}
	using namespace dsu;
	void prework(){
		cin>>n;
		for(int i=1;i<=n;i++)cin>>a[i];
		for(int i=1;i<=n;i++)cin>>b[i];
		cnt=0;
		for(int i=1;i<=n;i++){
			if(to[a[i]])continue;
			cnt++;
			to[a[i]]=cnt;
		}
		cntp=cnt;
		for(int i=1;i<=n;i++){
			c[i]=a[i];
			a[i]=to[a[i]];
		}
		for(int i=1;i<=n;i++)to[c[i]]=0;
		for(int i=1;i<=n;i++){
			if(to[b[i]])continue;
			cnt++;
			to[b[i]]=cnt;
		}
		for(int i=1;i<=n;i++){
			c[i]=b[i];
			b[i]=to[b[i]];
		}
		for(int i=1;i<=n;i++)to[c[i]]=0;
	}
	void solve(){
		for(int i=1;i<=cnt;i++){
			fa[i]=i;
			siz[i]=1;
			sum[i]=(i<=cntp);
			sum2[i]=(i>cntp);
		}
		for(int i=1;i<=n;i++){
			int x=Find(a[i]),y=Find(b[i]);
			if(x!=y){
				if(siz[x]<siz[y])swap(x,y);
				fa[y]=x;
				siz[x]+=siz[y];
				sum[x]+=sum[y];
				sum2[x]+=sum2[y];
			}
		}
		int res=0;
		for(int i=1;i<=cnt;i++)if(fa[i]==i)res+=min(sum[i],sum2[i]);
		cout<<res<<"\n";
	}
	int ans;
	void updmin1(int px){
		if(sum[px]<=sum2[px]||c1>=2||c0>=1||sum2[px])ans=min(ans,nowsum);
		else ans=min(ans,nowsum+1);
	}
	void updmin2(int py){
		if(sum2[py]<=sum[py]||c2>=2||c0>=1||sum[py])ans=min(ans,nowsum);
		else ans=min(ans,nowsum+1);
	}
	void updmax1(int px){
		if(sum[px]>sum2[px])ans=max(ans,nowsum+min(sum[px]-sum2[px],max(1,mx2())));
		else if(sum2[px]>sum[px])ans=max(ans,nowsum+min(sum2[px]-sum[px],mx1()));
		else ans=max(ans,nowsum);
	}
	void updmax2(int py){
		if(sum2[py]>sum[py])ans=max(ans,nowsum+min(sum2[py]-sum[py],max(1,mx1())));
		else if(sum[py]>sum2[py])ans=max(ans,nowsum+min(sum[py]-sum2[py],mx2()));
		else ans=max(ans,nowsum);
	}
	void sol(int l,int r,int op){
		if(l==r){
			int px=Find(a[l]),py=Find(b[l]);
			if(op==1){
				updmin1(px);
				updmin2(py);
			}else{
				updmax1(px);
				updmax2(py);
			}
			return;
		}
		int mid=(l+r)>>1;
		int presiz=top;
		for(int i=mid+1;i<=r;i++)Union(a[i],b[i]);
		sol(l,mid,op);
		while(top>presiz)undo();
		for(int i=l;i<=mid;i++)Union(a[i],b[i]);
		sol(mid+1,r,op);
		while(top>presiz)undo();
	}
	int solve_seg(int op){
		init();
		ans=(op==1?0x3f3f3f3f:0);
		sol(1,n,op);
		return ans;
	}
	void main(){
		cin>>T>>k;
		while(T--){
			prework();
			if(k==0)solve();
			else if(k==1)cout<<solve_seg(1)<<"\n";
			else cout<<solve_seg(2)<<"\n";
		}
	}
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	Firefly::main();
	return 0;
}
