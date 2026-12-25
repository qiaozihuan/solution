[题目传送门](https://www.luogu.com.cn/problem/P13544)

---
## 思路
令
$$
ps_{i,j}=\sum_{x=1}^j a_{i,x} \\
val1_i=ps_{1,i}-ps_{2,i-1} \\
val2_i=ps_{2,i}+(ps_{3,n}-ps_{3,i-1})
$$
都可以 $O(n)$ 求出。

转换为求最大的 $val1_l+val2_r-d_{l,r}$，其中 $d_{l,r}$ 表示将 $[l,r]$ 这段区间全部解锁的最小代价。

经典套路是对于每一对 $(l,r,k)$，将所有满足 $l-1\le x < y\le r$ 的 $x$ 向 $y$ 连一条权值为 $k$ 的有向边，那么 $d_{l,r}$ 就等于从 $l-1$ 走到 $r$ 的最短路。

容易发现这张图是 DAG，我们假设每个点 $i$ 都往汇点 $T$ 连了一条权值为 $-val2_i$ 的边，那么只需对每个点求出从 $i$ 到 $T$ 的最短路 $d_i$，答案即为 $\max -d_i+val1_{i+1}$。

考虑维护一颗线段树，从 $n$ 到 $0$ 枚举 $i$，区间 $[j,j]$ 的叶子上维护的信息为 $d_j+\min\limits_{l_x-1\le i<j\le r_x} k_x$，区间 $[l,r]$ 的节点上维护的信息为整个区间的 $\min$。

~~好像可以直接维护，但还是太需要脑力了。~~

发现如果线段树维护的信息改为 $d_j+\min\limits_{l_x\le i+1,j\le r_x} k_x$，且将 $j<i$ 的 $d_j$ 置为 $+\infin$ 后并没有任何影响，反正我们仍然只会取 $(i,n]$ 的 $\min$ 更新答案。

令 $t_{i,j}=\min\limits_{l_x\le i+1,j\le r_x} k_x$，容易发现 $t_i$ 单调不降。稍稍手玩一下就会发现，从 $t_{i-1}$ 变成 $t_i$ 只是经过了若干区间 $\operatorname{chkmin}$，甚至由于单调性，它其实是若干区间减。定义势能为极长连续段数量，发现每次加入 $(l_x=i+1,r_x,k_x)$ 都只会让势能最多加一。故从 $t_0$ 变成 $t_n$ 最多只有 $O(n)$ 次区间减。

不过事实上我们想要从 $t_n$ 倒推至 $t_0$，这只需要正着推一遍，然后倒序进行 $O(n)$ 次区间加即可。

最后我们的线段树只需要维护区间加和区间最小值，常数比较优秀。

## AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace cs{
	#define LL long long
	#define fir first
	#define sec second
	typedef pair<int,LL> PIL;
	const int N=5e5;
	const LL INF=1e18;
	int n,m,a[4][N+5];
	LL ans=-INF,dist[N+5];
	LL ps[4][N+5],val1[N+5],val2[N+5];
	struct idk{
		int l,r;
		LL v;
		inline bool operator <(const idk& A)const{
			return l<A.l;
		}
	}b[N+5];
	set<PIL> st;
	struct idk2{
		int l,r;
		LL v1,v2;
	};
	vector<idk2> h[N+5];
	struct Segment{
		int l,r;
		LL ma,lzy;
		inline void add(LL x){
			ma+=x;
			lzy+=x;
		}
	}Tree[4*N+5];
	inline void Pushup(int id){
		Tree[id].ma=max(Tree[id<<1].ma,Tree[id<<1|1].ma);
	}
	inline void Pushdown(int id){
		if(Tree[id].lzy){
			Tree[id<<1].add(Tree[id].lzy);
			Tree[id<<1|1].add(Tree[id].lzy);
			Tree[id].lzy=0;
		}
	}
	void Add(int id,int L,int R,LL d){
		if(Tree[id].l>=L&&Tree[id].r<=R){
			Tree[id].add(d);
			return;
		}
		Pushdown(id);
		if(Tree[id<<1].r>=L) Add(id<<1,L,R,d);
		if(Tree[id<<1|1].l<=R) Add(id<<1|1,L,R,d);
		Pushup(id);
	}
	void Build(int id,int L,int R){
		Tree[id].l=L;
		Tree[id].r=R;
		Tree[id].ma=-INF;
		if(L==R) return;
		int mid=L+R>>1;
		Build(id<<1,L,mid);
		Build(id<<1|1,mid+1,R);
	}
	int main(){
		ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
		cin>>n>>m;
		for(int i=1;i<=3;i++){
			for(int j=1;j<=n;j++){
				cin>>a[i][j];
				ps[i][j]=ps[i][j-1]+a[i][j];
			}
		}
		for(int i=1;i<=m;i++){
			cin>>b[i].l>>b[i].r>>b[i].v;
		}
		sort(b+1,b+m+1);
		st.insert({n,INF});
		set<PIL>::iterator it,it2;
		for(int i=1,pt=1;i<=n;i++){
			val1[i]=ps[1][i]-ps[2][i-1];
			val2[i]=ps[2][i]+(ps[3][n]-ps[3][i-1]);
			while(pt<=m&&b[pt].l==i){
				it=st.lower_bound({b[pt].r,0});
				if((*it).sec<=b[pt].v){
					pt++;
					continue;
				}
				if((*it).fir>b[pt].r){
					it=st.insert({b[pt].r,(*it).sec}).fir;
				}
				while(1){
					if(it==st.begin()){
						h[i].push_back({1,(*it).fir,(*it).sec,b[pt].v});
						st.erase(it);
						break;
					}
					it2=it;
					it2--;
					h[i].push_back({(*it2).fir+1,(*it).fir,(*it).sec,b[pt].v});
					st.erase(it);
					if((*it2).sec<=b[pt].v) break;
					it=it2;
				}
				st.insert({b[pt].r,b[pt].v});
				pt++;
			}
		}
		Build(1,1,n);
		int lst=0;
		for(auto u:st){
			Add(1,lst+1,u.fir,-u.sec);
			lst=u.fir;
		}
		dist[n]=val2[n];
		Add(1,n,n,INF+dist[n]);
		for(int i=n-1;i>=0;i--){
			ans=max(ans,val1[i+1]+Tree[1].ma);
			dist[i]=max(i==0?-INF:val2[i],Tree[1].ma);
			Add(1,i,i,INF+dist[i]);
			for(auto u:h[i+1]){
				Add(1,u.l,u.r,u.v2-u.v1);
			}
		}
		cout<<ans<<"\n";
		return 0;
	}
}
int main(){
	cs::main();
	return 0;
}
```
