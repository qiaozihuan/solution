#### 思路分析


DAG 可达性问题，考虑 bitset，我们发现直接计算 $f_{i,j}$ 表示询问 $i$ 能否到达颜色 $j$ 基本不可行，换种角度我们计算 $f_{i,j}$ 为颜色 $i$ 是否能被询问 $j$ 走到。

考虑怎么计算 $f$，则我们设 $g_{i,j}$ 为点 $i$ 能否被询问 $j$ 走到，这是好处理的，我们先赋值 $g_{x_j,j}=1$ 然后拓扑排序即可，我们发现所有出现过的颜色可以被刻画为 $n+q$ 个四元组 $(l,r,c,d)$ 表示在时间线 $[l,r]$ 一段区间上 $d$ 的颜色为 $c$，则设 $d_{i,j}$ 为四元组 $i$ 能否被询问 $j$ 走到，则有 $d=g\land [l,r]$，即既要满足点能走过去也要满足时间线对上，则有 $f\lor d\rightarrow f'$，故 $f$ 被计算出来。

由于空间原因，考虑分块处理，设块长为 $B$，这样复杂度是 $\mathcal{O}(\frac{n^2}{w}+nB+nq)$ 的，瓶颈在统计答案，我们发现答案相当于求出 $f_{*,j}$ 的和，即一列的和，考虑分治，用 $\log(len)$ 个 bitset 维护现在区间 $[l,r]$ 每一个地方 $w$ 位的值，则复杂度为 $\mathcal{O}(\frac{nq\log w}{w})$。


取 $B=2000$ 时跑的最快，可以通过，总复杂度为 $\mathcal{O}(\frac{nq\log w}{w})$。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ull unsigned long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=4.5e5+10;
const int M=2010; 
const int mod=998244353;
const int inf=1e12;
bitset<M>F[N],D[N];
int n,m,a,b,Q,cnt1,op,tot;
int col[N];
int l[N],r[N],c[N],d[N];
int lst[N];
int qu[N];
vector<int>vec[N];
queue<int>q;
int pw[N];
int ans[N];
int deg[N];
void topo(){
	F(i,1,n) deg[i]=0;
	F(i,1,n) F(j,0,(int)vec[i].size()-1) deg[vec[i][j]]++;
	F(i,1,n){
		if (!deg[i]) q.push(i);
	}
	while (q.size()){
		int u=q.front();q.pop();
		F(i,0,(int)vec[u].size()-1){
			int v=vec[u][i];
			deg[v]--;
			F[v]|=F[u];
			if (!deg[v]) q.push(v);
		}
	}
}
bitset<M> gt(int l,int r){
	bitset<M>x;
	x.set();
	int len=r-l+1;
	x>>=(M-len);
	x<<=(l);
	return x;
}
bitset<M> rev(bitset<M>x){
	x.flip();
	return x;
}
vector<bitset<M> > calc(int l,int r){
	if (l==r){
		vector<bitset<M> > x;
		x.pu(D[l]);
		return x;
	}
	int mid=(l+r)>>1;
	vector<bitset<M> >ls,rs,now;
	ls=calc(l,mid);
	rs=calc(mid+1,r);
	if ((int)ls.size()>(int)rs.size()) swap(ls,rs);
	int llen=(int)ls.size();
	int rlen=(int)rs.size();
	bitset<M>jin;
	jin.reset();
	F(i,0,rlen-1){
		if (i<llen){
			now.pu(ls[i]^jin^rs[i]);
			jin=(jin|ls[i]|rs[i])&(rev(jin^ls[i]^rs[i])|(ls[i]&rs[i]&jin));
		}
		else{
			now.pu(rs[i]^jin);
			jin=(jin&rs[i]);
		}
	}
	if (!jin.none()) now.pu(jin);
	return now;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	F(i,1,n) cin>>col[i],lst[i]=1;
	F(i,1,m) cin>>a>>b,vec[a].pu(b);
	pw[0]=1;
	F(i,1,40) pw[i]=pw[i-1]*2ll;
	cin>>Q;
	while (Q--){
		cin>>op;
		if (op==1){
			cin>>a>>b;
			if (cnt1>=lst[a]){
				tot++;
				l[tot]=lst[a];
				r[tot]=cnt1;
				c[tot]=col[a];
				d[tot]=a;
			}
			lst[a]=cnt1+1;
			col[a]=b;
		}
		else{
			cnt1++;
			cin>>a;
			qu[cnt1]=a;
		}
	}
	F(i,1,n){
		if (cnt1>=lst[i]){
			tot++;
			l[tot]=lst[i];
			r[tot]=cnt1;
			c[tot]=col[i];
			d[tot]=i;
		}
	}
//	F(i,1,tot){
//		cout<<l[i]<<' '<<r[i]<<' '<<c[i]<<' '<<d[i]<<'\n';
//	} 
	int B=min(2000.0,4*sqrt(cnt1));
//	cout<<B<<'\n'
	for (int i=1;i<=cnt1/B+10;i++){
		int L=(i-1)*B+1,R=min(cnt1,i*B);
		if (L>R) break;
//		cout<<L<<' '<<R<'\n';
		F(j,1,n){
			F[j].reset();
			D[j].reset();
		}
		F(j,L,R){
			F[qu[j]][j-L+1]=1;
		}
		topo();
		F(j,1,tot){
			int fl=max(L,l[j]);
			int fr=min(R,r[j]);
			if (fl>fr) continue;
			fl=fl-L+1;
			fr=fr-L+1;
			D[c[j]]|=(F[d[j]]&gt(fl,fr));
		}
		vector<bitset<M> >s=calc(1,n);
		F(k,L,R){
			F(j,0,(int)s.size()-1){
				if (s[j][k-L+1]) ans[k]+=pw[j];
			}
		}
//		F(j,1,n){
//			F(k,L,R){
//				if (D[j][k-L+1]) ans[k]++;
//			}
//		}
	}
	F(i,1,cnt1) cout<<ans[i]<<'\n';
	return 0;
}


```
