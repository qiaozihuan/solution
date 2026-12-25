我是糖糖。

#### 思路分析


一眼 ODT，发现我们每一次修改都会把一段连续的极长连续段给染成相同的颜色，故直接覆盖均摊时间是 $\mathcal{O}(q)$ 的。

考虑动态维护每一个颜色对应的数量，对于操作 $2$，我们考虑新加一个点 $id$，然后把原来的颜色 $x$ 给变成 $w$，现在的颜色 $x$ 变为 $id$，并且以后所有对 $x$ 的操作都替换为对 $id$ 做，那么考虑维护一个数组 $g_w$ 表示原来有哪些编号到 $w$ 那去了，操作 $3$ 同理。

容易发现 $g$ 可以用并查集维护，然后加一个 set 的复杂度为 $\mathcal{O}(q\log q)$。

#### 完整代码

有点细节。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define G(a,b) (a*m+b)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=5e6+10;
const int M=810;
const int inf=1e18;
const int mod=1e9+7;
struct node{
	int l,r,d;
	bool operator < (const node&a) const{
		return a.l>l;
	}
};
struct point{
	int id,w;
	bool operator < (const point&a) const{
		if (a.w==w) return a.id<id;
		return a.w>w;
	}
};
int v[N],tv,tot;
int q,m,tot2;
int op[N],ql[N],qr[N],x[N],w[N];
int fa[N];
int L[N],R[N];
int sz[N],n;
int now[N],tnow[N];
set<node>s;
set<point>ans;
int find(int x){
	return fa[x]==x?x:fa[x]=find(fa[x]);
}
void merge(int x,int y){
	fa[x]=y;
	sz[y]+=sz[x];
}
signed main(){
//	freopen("mascot2.in","r",stdin);
//	freopen("mascot.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);	
	F(i,1,N-1) fa[i]=i,now[i]=i,tnow[i]=i;
	cin>>n>>m>>q;
	F(i,1,q){
		cin>>op[i];
		if (op[i]==1){
			cin>>ql[i]>>qr[i]>>x[i];
			tv++,v[tv]=ql[i]-1;
			tv++,v[tv]=qr[i];
		}
		else if (op[i]==2) cin>>x[i]>>w[i];
		else if (op[i]==3) cin>>ql[i]>>qr[i];
		else if (op[i]==4) cin>>w[i];
	}
	sort(v+1,v+1+tv);
	tv=unique(v+1,v+1+tv)-v-1;
	F(i,1,tv){
		if (v[i]>=v[i-1]+1){
			tot2++;
			L[tot2]=v[i-1]+1;
			R[tot2]=v[i];
		}
	}
	tv=tot2;
	sz[0]=n;
	s.insert({1,tv,0});
	tot=m;
	F(i,1,q){
		if (op[i]==1){
			int l=lower_bound(R+1,R+1+tv,ql[i])-R;
			int r=lower_bound(R+1,R+1+tv,qr[i])-R;
			ql[i]=l,qr[i]=r;
			node ll=*--s.upper_bound({l,l,0});
			node rr=*--s.upper_bound({r,r,0});
			x[i]=now[x[i]];
			while (ll.l!=rr.l){
				s.erase(ll);
				int gl=max(ll.l,l),gr=min(ll.r,r);
				if (gl!=ll.l) s.insert({ll.l,gl-1,ll.d});
				if (gr!=ll.r) s.insert({gr+1,ll.r,ll.d});
				if (gr>=gl){
					s.insert({gl,gr,x[i]});
					sz[find(ll.d)]-=R[gr]-L[gl]+1;
					if (now[tnow[find(ll.d)]]==find(ll.d)) ans.insert({tnow[find(ll.d)],sz[find(ll.d)]});
					sz[x[i]]+=R[gr]-L[gl]+1;
					ans.insert({tnow[x[i]],sz[x[i]]});
				}
				ll=*s.upper_bound(ll);
			}
			s.erase(ll);
			int gl=max(ll.l,l),gr=min(ll.r,r);
			if (gl!=ll.l) s.insert({ll.l,gl-1,ll.d});
			if (gr!=ll.r) s.insert({gr+1,ll.r,ll.d});
			if (gr>=gl){
				s.insert({gl,gr,x[i]});
				sz[find(ll.d)]-=R[gr]-L[gl]+1;
				if (now[tnow[find(ll.d)]]==find(ll.d)) ans.insert({tnow[find(ll.d)],sz[find(ll.d)]});
				sz[x[i]]+=R[gr]-L[gl]+1;
				ans.insert({tnow[x[i]],sz[x[i]]});
			}
			ll=*--s.upper_bound({l,l,0});
			while (ll.d==(*s.upper_bound(ll)).d){
				s.erase(ll);
				int r=(*s.upper_bound(ll)).r;
				s.erase((*s.upper_bound(ll)));
				s.insert({ll.l,r,ll.d});
				ll={ll.l,r,ll.d};
			}
		}
		else if (op[i]==2){
			int h=x[i];
			x[i]=now[x[i]],w[i]=now[w[i]];
			tot++;
			merge(x[i],w[i]);
			ans.insert({h,0});
			ans.insert({tnow[w[i]],sz[w[i]]});
			now[h]=tot;
			tnow[tot]=h;
		}
		else if (op[i]==3){
			int h1=ql[i],h2=qr[i];
			ql[i]=now[ql[i]],qr[i]=now[qr[i]];
			merge(ql[i],tot+2);
			merge(qr[i],tot+1);
			ans.insert({h2,sz[tot+2]});
			ans.insert({h1,sz[tot+1]});
			now[h1]=tot+1;
			now[h2]=tot+2;
			tnow[tot+2]=h2;
			tnow[tot+1]=h1;
			tot+=2;
		}
		else if (op[i]==4){
			w[i]=now[w[i]];
			cout<<sz[w[i]]<<'\n';
		}
		else{
			while ((int)ans.size() && (sz[now[(*--ans.end()).id]]!=(*--ans.end()).w || !(*--ans.end()).id)){
				ans.erase((*--ans.end()));
			}
			if (!(int)ans.size()){
				cout<<0<<'\n';
				continue;
			}
			point u=*--ans.end();
			if (u.w) cout<<u.id<<'\n';
			else cout<<0<<'\n';
		}
	}
	return 0;
}
```
