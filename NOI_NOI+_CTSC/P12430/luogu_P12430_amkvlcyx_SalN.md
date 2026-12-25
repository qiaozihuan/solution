首先 $ans\in[\max\{a_i\},\max\{a_i\}+\log_2{len}]$，因为答案不超过 $a_i$ 全都最大的情况（要用 $\log$ 层的），然后就是隔着来点 $a_i\gets \max\{a_i,a_{i-1},a_{i+1}\}$ 显然不影响答案（

假设区间 $[l,r]$ 满足 $a_{l+1,\dots,r-1}<a_l/a_r$，那么先做区间里面的操作显然不劣，加上刚刚的观察可以发现最后的子问题等价于 $(a_{l+1,\dots,r-1}=v)<a_l/a_r$，怎么做显然吧。然后这个等价于每次拿出 $\max\{a_i,a_{i+1}\}$ 最小的 $(i,i+
1)$，如果有相等的就要最边上的，不妨以 $i$ 为第二关键词升/降序排序，就有一个暴力做法惹。

现在考虑怎么从全局的合并树上扣出一个区间的答案，$rmq\gets \max\{a_i\}$，不妨想办法求出最后会有多少个（等效的） $rmq$，就是查询对应的合并次数。$dfn_i\in[dfn_l,dfn_r],a'_i\leq rmq$ 的 $i$ 有影响，这部分甩一个二维偏序就可以惹。但是考虑 $l/r$ 的最浅 $a'\leq rmq$ 祖先，$l\to get(l)/r\to get(r)$ 也是有贡献的，考虑这部分的影响有两种，以 $l\to get(l)$ 为例（

+ $p\to x/y$ 其中 $p/y$ 在路径上且右边没有多余的可以合并的，这种情况下不再需要合并 $p$。这种贡献树上前缀和即可解决。
+ $p\to x/y$ 其中 $p/y$ 在路径上且右边有多余的可以合并的，不管就会变成 $o(o_xo_y)_p(oo)o$ 这种东西，好像不是很好算贡献，但只要保证算左路径的时候全局合并优先靠右、算右路径的时候全局合并优先靠左即可，因为 $rmq$ 会天然把中间顶住，不妨建两种树分开处理 $l\to get(l)/r\to get(r)$ 的影响。

最后计算出有多少个等效的 $rmq$，答案就是 $rmq+\log_2 cnt$。

```cpp
#include<bits/stdc++.h>
#define up(i,l,r) for(int i=l; i<=r; ++i)
#define dn(i,r,l) for(int i=r; i>=l; --i) 
#define pii pair<int,int>
#define mp make_pair
#define pb push_back

using namespace std;

const int N=600005, M=22, V=2000005;

int n, m, q, T, a[N], st[N][M], ql[N], qm[N], qr[N], dsu[N], fa[N][M], Ans[N];
int lim, val[N], L[N], R[N], tag[N], ls[N], rs[N], jul[N], jur[N], sum[N], tr[V];
vector<int> con[N];
struct node {
	int ls, rs;
	node(int Ls,int Rs) { ls=Ls, rs=Rs; }
	bool operator<(const node &rhs) const {
		int v=max(val[ls],val[rs]), vv=max(val[rhs.ls],val[rhs.rs]);
		return (v!=vv)?(v>vv):(L[ls]<L[rhs.ls]);
	}
}; priority_queue<node> qwq;

int get(int x) { return x==dsu[x]?x:get(dsu[x]); }
void add(int x,int v) { for( ; x<=lim; x+=x&-x) tr[x]+=v; }
int ask(int x) { int ret=0; for( ; x; x-=x&-x) ret+=tr[x]; return ret; }

void dp(int x,int fad) {
	if(x>n) add(val[x],1);
	for(int u:con[x]) {
		int v=a[jur[abs(u)]];
		if(u>0) Ans[+u]+=ask(v);
		if(u<0) Ans[-u]-=ask(v);
	}
	fa[x][0]=fad, sum[x]=sum[fad]+(ls[fad]==x);
	up(i,1,T) fa[x][i]=fa[fa[x][i-1]][i-1];
	if(ls[x]) dp(ls[x],x);
	if(rs[x]) dp(rs[x],x);
}

void mian() {
	memset(fa,0,sizeof(fa));
	while(m) sum[m]=tag[m]=0, --m;
	up(i,0,lim) tr[i]=0;
	up(i,1,n) val[i]=a[i], dsu[++m]=L[i]=R[i]=i;
	up(i,2,n) qwq.push(node(i-1,i));
	while(qwq.size()) {
		int l=qwq.top().ls, r=qwq.top().rs; qwq.pop();
		if(tag[l]||tag[r]) continue;
		val[++m]=max(val[l],val[r])+1, dsu[m]=m, ls[m]=l, rs[m]=r, L[m]=L[l], R[m]=R[r];
		tag[l]=tag[r]=1, dsu[get(l)]=m, dsu[get(r)]=m;
		if(L[m]>1) qwq.push(node(get(L[m]-1),m));
		if(R[m]<n) qwq.push(node(m,get(R[m]+1)));
	}
	up(i,1,q) if(jul[i]<jur[i]) con[jul[i]].pb(-i), con[jur[i]].pb(i);
	dp(m,0);
	up(i,1,q) {
		if(jul[i]>=jur[i]) continue;
		int p=jul[i];
		dn(j,T,0) if(fa[p][j]&&val[fa[p][j]]<=val[jur[i]]) p=fa[p][j];
		Ans[i]+=sum[jul[i]]-sum[p];
	}
	up(i,1,m) con[i].clear();
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> q, T=log2(n);
	up(i,1,n) cin >> a[i], st[i][0]=i;
	up(j,1,T) up(i,1,n-(1<<j)+1) {
		int x=st[i][j-1], y=st[i+(1<<j-1)][j-1];
		st[i][j]=(a[x]>a[y])?x:y;
	}
	lim=T+max(a[st[1][T]],a[st[n-(1<<T)+1][T]]);
	up(i,1,q) {
		cin >> ql[i] >> qr[i];
		int k=log2(qr[i]-ql[i]+1), x=st[ql[i]][k], y=st[qr[i]-(1<<k)+1][k];
		qm[i]=(a[x]>a[y])?x:y;
	}
	up(i,1,q) jul[i]=ql[i], jur[i]=qm[i];
	mian();
	up(i,1,n/2) swap(a[i],a[n-i+1]);
	up(i,1,q) jul[i]=n-qr[i]+1, jur[i]=n-qm[i]+1;
	mian();
	up(i,1,q) {
		int res=qr[i]-ql[i]+1-Ans[i], ran=0;
		while(res>1) res=(res+1)/2, ++ran;
		cout << a[n-qm[i]+1]+ran << '\n';
	}
	return 0;
}
```
