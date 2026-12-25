先不管区间限制考虑问题。$i$ 可以送礼物给 $a_i>b_j$ 的 $j$，要求 $i$ 恰好出入度为 $1$，显然是一个考虑是否存在完美匹配的问题，等价于求 $|S|> |N(S)|$ 是否恒成立。

考虑一个集合 $S$ 是否满足 $|S|> |N(S)|$，又 $a_i>b_i$ 不难发现满足仅有 $S$ 中 $a$ 的最大/次大值为 $a_r/a_l$ 满足 $a_l<b_r<a_l$ 且不存在 $i(\neq S)$ 满足 $b_i<a_i$。

我们希望知道有没有 $S$ 满足 $|S|> |N(S)|$（下称漂亮），不妨考虑 $a_r$ 作为最大 $a$ 是否能找出不合法 $S$，所以考虑 $i(\neq r)$ 是否放到 $S$ 里面。

+ 如果 $a_i>a_r$，只能放到 $S$ 外面，应该有 $b_i>a_r$。综合下来就是只用满足 $b_i>a_r$ 就不会影响漂亮性。

+ 如果 $a_i<a_r$，如果放到 $S$ 外面的话一定满足 $b_i<a_r$ 一定会导致不漂亮，必须放到 $S$ 里面，要求 $a_i<b_r$。综合下来就是只要满足 $a_i<b_r$ 就不会影响漂亮性。

题目希望对于每一个 $a_r$ 对应不出来漂亮的 $S$，也就是存在一个一定影响漂亮性的 $i$。又因为题目是区间查询，对于每一个 $a_r$ 我们只关心左右第一个 $i$ 满足 $b_i<a_r$ 且 $a_i>b_r$。这个可以 cdq 分治，但是也可以线段树，一维排序一次出现来偏序，令一位在线段树上维护区间最值，然后线段树二分找到位置即可。

对于每一个 $r$ 希望 $L_r/R_r\in [Q_l,Q_r]$，只需要查询是否存在 $L_r<Q_l<r<Q_r<R_r$，二维偏序多来几次就行了。

```cpp
#include<bits/stdc++.h>
#define int long long
#define up(i,l,r) for(int i=l; i<=r; ++i)
#define dn(i,r,l) for(int i=r; i>=l; --i)
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define pb push_back

using namespace std;

const int N=1000005;

int n, m, tot, ran, a[N], b[N], Ans[N], tr[N<<2], l[N], r[N], bit[N];
struct Query {
	int i, id, v;
	Query() {}
	Query(int I,int Id,int V) { i=I, id=Id, v=V; } 
	bool operator<(const Query &rhs) const { return i<rhs.i; }
} arr[N];
struct node {
	int id, l, r;
	node() {}
	node(int Id,int L,int R) { id=Id, l=L, r=R; }
	bool operator<(const node &rhs) const {
		if(l!=rhs.l) return l>rhs.l;
		return id>rhs.id;
	}
} p[N];
struct hypoxia {
	int id, r, v;
	hypoxia() {}
	hypoxia(int Id,int R,int V) { id=Id, r=R, v=V; }
	bool operator<(const hypoxia rhs) const { return r<rhs.r; } 
} o[N];

void updata(int x,int v,int p=1,int s=1,int e=n) {
//	cout << "upt " << x <<  ' ' << v << " : " << tr[1] << '\n';
	if(s==e) { tr[p]=v; return; }
	int mid=(s+e)>>1;
	if(x<=mid) updata(x,v,ls(p),s,mid);
	if(x>mid) updata(x,v,rs(p),mid+1,e);
	tr[p]=max(tr[ls(p)],tr[rs(p)]);
}

int lower(int x,int v,int p=1,int s=1,int e=n) {
	if(x<1||tr[p]<v) return 0;
	int mid=(s+e)>>1, res=0;
	if(1<=s&&e<=x) {
		if(s==e) return s;
		if(tr[rs(p)]>v) return lower(x,v,rs(p),mid+1,e);
		return lower(x,v,ls(p),s,mid);
	}
	if(x>mid) res=lower(x,v,rs(p),mid+1,e);
	if(!res) res=lower(x,v,ls(p),s,mid);
	return res;  
}

int upper(int x,int v,int p=1,int s=1,int e=n) {
//	cout << "upper " << x <<  ' ' << v << " : " << s << ' ' << e << ' ' << p <<' ' << tr[p] << '\n';
	// 查询 x 后面第一个 >v 的   
	if(x>n||tr[p]<v) return 0;
	int mid=(s+e)>>1, res=0;
	if(x<=s&&e<=n) {
		if(s==e) return s;
		if(tr[ls(p)]>v) return upper(x,v,ls(p),s,mid);
		return upper(x,v,rs(p),mid+1,e); 
	}
	if(x<=mid) res=upper(x,v,ls(p),s,mid);
	if(!res) res=upper(x,v,rs(p),mid+1,e);
	return res;
}

inline void add(int x,int v) {
	if(x<1) return;
	for( ; x<=n; x+=x&-x) bit[x]+=v;
}

inline int ask(int x=n) {
	if(x<1) return 0;
	int ret=0;
	for( ; x; x-=x&-x) ret+=bit[x];
	return ret;
} 

inline void clear() {
	ran=0;
	up(i,1,n) bit[i]=0;
}

signed main() {
	freopen("party.in","r",stdin);
	freopen("party.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n;
	up(i,1,n) cin >> a[i];
	up(i,1,n) cin >> b[i];
	up(i,1,n) {
		arr[++tot]=Query(a[i],-i,b[i]);
		arr[++tot]=Query(b[i],i,a[i]);
	}
	sort(arr+1,arr+1+tot);
	up(u,1,tot) {
		int i=arr[u].i, id=arr[u].id, v=arr[u].v;
//		cout << id << ' ' << i << ' ' << v << '\n';
//		cout << "sos " << tr[1] << '\n';
		if(id>0) {
			updata(id,v);
		}
		else {
			id=-id;
			l[id]=lower(id-1,v);
			r[id]=upper(id+1,v);
//			if(id==2) cout << "ranget " << v << ' ' << l[id] << ' ' << r[id] << '\n';
//			exit(0);
		}
	}
	up(i,1,n) if(!r[i]) r[i]=n+1;
//	cout << "checklr\n"; up(i,1,n) cout << l[i] << ' ' << r[i] << '\n';
	cin >> m;
	up(i,1,m) {
		p[++ran].id=-i;
		cin >> p[ran].l >> p[ran].r;
		Ans[i]=p[ran].l-p[ran].r-1;
	}
	up(i,1,m) {
		o[++ran]=hypoxia(i,p[i].r,p[i].l);
		o[++ran]=hypoxia(-i,p[i].l-1,p[i].l); 
	}
	sort(o+1,o+1+ran);
	int j=0;
	up(i,1,ran) {
		while(j<o[i].r) ++j, add(l[j],1);
		int id=o[i].id;
		if(id>0) Ans[id]+=ask()-ask(o[i].v-1);
		else Ans[-id]-=ask()-ask(o[i].v-1);
	}
//	cout << "ans1 "; up(i,1,m) cout << Ans[i] << ' '; cout << '\n';
	
	clear();
	up(i,1,m) {
		o[++ran]=hypoxia(i,p[i].r,p[i].r);
		o[++ran]=hypoxia(-i,p[i].l-1,p[i].r);
	} j=0;
	sort(o+1,o+1+ran);
	up(i,1,ran) {
		while(j<o[i].r) ++j, add(r[j],1);
		int id=o[i].id;
		if(id>0) Ans[id]+=ask(o[i].v);
		else Ans[-id]-=ask(o[i].v);
	}
//	cout << "ans2 "; up(i,1,m) cout << Ans[i] << ' '; cout << '\n';
	
	clear(), ran=m;
	up(i,1,n) {
		p[++ran]=node(i,l[i],r[i]);
	}
	sort(p+1,p+1+ran);
	up(u,1,ran) {
		int id=p[u].id, R=p[u].r;
		if(id>0) add(R,1);
		else Ans[-id]-=ask(R);
	}
	clear();
	
	up(i,1,m) {
//		cout << "Ans = " << Ans[i] << '\n';
		if(!Ans[i]) cout << "Yes\n";
		else cout << "No\n";
	}
	
	return 0;
}
```
