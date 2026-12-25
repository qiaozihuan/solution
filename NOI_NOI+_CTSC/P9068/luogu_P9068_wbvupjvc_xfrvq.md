upd：过了。于是来填这个一年前的坑。

---

考虑本质不同逆序对 $(i,j)$ 怎么数。

$$\sum_{j=1}^n\sum_{i=P_j}^j[P_i=0][a_i\gt a_j]$$

其中 $P_i$ 代表上一个与 $i$ 相同的位置，如果没有记为 $0$。

考虑把 $p$ 改成了 $x$，此时减去 $a_p$ 的贡献再加上 $x$ 的贡献。

$a_u$ 的贡献可以理解为两部分：$(i_0,u)$ 和 $(u,j_0)$ 两种类型的本质不同逆序对。

---

第一部分：

$$\sum_{j=1}^n\sum_{i=P_j}^{j}[P_i=0][a_i\gt a_j][j=u]$$

化简有

$$\sum_{i=P_u}^{u}[P_i=0][a_i\gt a_u]$$

改成三维偏序形式：

$$[P_u\le i\le u][P_i=0][a_i\gt a_u]$$

---

第二部分：

$$\sum_{j=1}^n\sum_{i=P_j}^{j}[P_i=0][a_i\gt a_j][i=u]$$

化简有

$$\sum_{j=1}^n[P_j\le u\le j][P_u=0][a_u\gt a_j]$$

改成三维偏序形式：

$$[P_u=0][P_j\le u\le j][a_u\gt a_j]$$

---

然后还有一件事，就是 $a_i$ 会有 $O(m)$ 次修改，$P_i$ 也会有 $O(m)$ 次修改，这个参考 CF848C，用值域数量个 `set` 维护每个值所有出现的位置。

---

对于第一部分那个东西，考虑 $n$ 个点 $(i,a_i)$，有权 $v_i=[P_i=0]$，然后就是第一维 $[P_u,u]$，第二维 $(a_u,n]$ 的带权二维数点，带修（修改 $a_i$ 或者 $v_i$）。

对于第二部分那个东西，$[P_u=0]$ 可当作特判，然后考虑转二维数点。然后 $[P_j\le u\le j]$ 这个带区间的限制不是很好解决。考虑做两次。

第一次：$n$ 个点 $(i,a_i)$，做第一维 $(u,n]$ 第二维 $[1,a_u)$ 二维数点，会修改 $a_i$。

第二次：$n$ 个点 $(P_i,a_i)$，做第一维 $[1,u)$ 第二维 $[1,a_u)$ 二维数点，会修改 $P_i,a_i$。

然后 $[P_j,j]$ 就转为了 $[1,n]-[1,P_j)-(j,n]$。

## （2024.2.2）实现

第一步解决空间的问题。首先 `cdq` 里面考虑 `std::inplace_merge` 代替用一个辅助数组来归并。

注意到我们本来点数询问数是 $O(n+m)$，但实际上有几十倍的常数。这里我用同一个结构体存点和询问，点 $\{x,y,0,w\}$ 代表其两维坐标，权值 $w=\pm1$。询问 $\{x,y,i,w\}$ 代表其两维坐标和询问编号，$w=\pm1$ 代表它对这个询问的贡献的正负。

四元组开销实在是太大了。想到把 $w$ 转为 `bool` 存到 $y$ 的第 $29$ 个二进制位上。但三元组仍不够优。

注意到 $x,y,i$ 都是 $[1,2\times10^5]$ 的数，都只有不到 $18$ 个二进制位有用。于是我们将这 $18+18+18+1=54$ 个二进制位压到一个 `long long` 里面。要用里面的值就用二进制操作取出来。

此时空间不再成为瓶颈。`50MB` 甚至能存下 $10^8$ 个 `long long`。

考虑优化时间。首先这不是个卡常题。常规的一些技巧似乎没啥用。

因为我 `cdq` 板子只能做小于等于的。于是大于等于的要拆成全局减去一个前缀。白白增加一个询问实在是太劣了。考虑一个经典策略，将 $i$ 存在 $n-i+1$ 的位置上，就可以小于大于互转。

发现因为空间问题，三类二维数点不得不离线做三次。这部分很慢但难有优化空间。还有大量的建询问，要追求绝对效率代码很难写好看。不过这并非时间瓶颈。

---

代码长度 `5.8k`，调题时长一年。虽然写的很丑但我尽量增强可读性了。

```cpp
#include<bits/stdc++.h>
using namespace std;

using ll = long long;

const int N = 1e5 + 1;
const ll V = (1ll << 18) - 1;

ll make(int a,int b,int c,bool d){
	ll s = 0;
	s += a + 1;
	s += ll(b) << 18;
	s += ll(c) << 36;
	s += ll(d) << 54;
	return s;
}

#define get1(x) ((x & V) - 1)
#define get2(x) ((x >> 18) & V)
#define get3(x) ((x >> 36) & V)
#define get4(x) (x >> 54)

int n,m,a[N],b[N],pre[N],ans[N];
ll sum;
int pnt[N],val[N];
set<int> P[N];
bool cmp(const ll& a,const ll& b){
	return get1(a) != get1(b) ? get1(a) < get1(b) : get2(a) < get2(b);
}

namespace BIT{
	int T[N];
	void upd(int p,int x){ for(;p <= n;p += p & -p) T[p] += x; }
	int qry(int p){ int R = 0; for(;p;p -= p & -p) R += T[p]; return R; }
}

const int sizelimit = 1e8;
int Llim,Rlim,tot;

struct solver{	
	ll Q[sizelimit + 5];
	int Qlen;
	
	void cdq(int l,int r){
		if(l == r) return;
		int mid = (l + r) >> 1,p,q;
		cdq(p = l,mid),cdq(q = mid + 1,r);
		while(p <= mid && q <= r){
			if(get1(Q[p]) < get1(Q[q]) || (get1(Q[p]) == get1(Q[q]) && get2(Q[p]) <= get2(Q[q]))){
				if(!get3(Q[p])) BIT::upd(get2(Q[p]),get4(Q[p]) ? 1 : -1);
				++p;
			} else {
				if(get3(Q[q])) ans[get3(Q[q])] += (get4(Q[q]) ? 1 : -1) * BIT::qry(get2(Q[q]));
				++q;
			}
		}
		while(q <= r){
			if(get3(Q[q])) ans[get3(Q[q])] += (get4(Q[q]) ? 1 : -1) * BIT::qry(get2(Q[q]));
			++q;
		}
		for(int i = l;i < p;++i)
			if(!get3(Q[i])) BIT::upd(get2(Q[i]),get4(Q[i]) ? -1 : 1);
		inplace_merge(Q + l,Q + mid + 1,Q + r + 1,cmp);
	}
	
	void upd(int y,int z,int w){
		if(!w || y <= 0 || !z) return;
		Q[++Qlen] = make(y,z,0,w == 1);
	}
	
	void qry(int y,int z,int _,int v){
		if(!v || y <= 0 || !z) return;
		Q[++Qlen] = make(y,z,_,v == 1);
	}
	
	void pre(){ Qlen = 0; }
	
	void sol(){
		if(Qlen == 0) return;
		memset(BIT::T,0,sizeof BIT::T);
		cdq(1,Qlen);
	}
} s0;

int prv(int x,int v = -1){
	if(v == -1) v = a[x];
	auto i = P[v].lower_bound(x);
	return i == P[v].begin() ? 0 : *--i;
}

int nxt(int x,int v = -1){
	if(v == -1) v = a[x];
	auto i = P[v].upper_bound(x);
	return i == P[v].end() ? 0 : *i;
}

vector<int> _[N];

void calc(){
	for(int i = 1;i <= n;++i) P[a[i]].insert(i);
	for(int i = 1;i <= n;++i)
		if(prv(i) > 1) _[prv(i) - 1].push_back(i);
	for(int i = 1,tot = 0;i <= n;++i){
		sum += tot - BIT::qry(a[i]);
		if(prv(i) == 0) BIT::upd(a[i],1),++tot;
		for(int j : _[i]) sum -= tot - BIT::qry(a[j]);
	}
}

void sol1_Chg(int p,int newpre,int newval){
	int oldw = pre[p] == 0,neww = newpre == 0;
	if(newval != a[p]){
		s0.upd(p,n - a[p] + 1,-oldw);
		s0.upd(p,n - newval + 1,neww);
	} else s0.upd(p,n - a[p] + 1,neww - oldw);
}

void sol1_Qry(int i,int p,int v){
	s0.qry(p,n - a[p],i,v);
	s0.qry(pre[p] - 1,n - a[p],i,-v);
}

void sol2_Chg(int p,int newval){
	s0.upd(n - p + 1,a[p],-1);
	s0.upd(n - p + 1,newval,1);
}

void sol2_Qry(int i,int p,int v){
	s0.qry(n - p + 1,a[p] - 1,i,v);
}

void sol3_Chg(int p,int newpre,int newval){
	s0.upd(n - pre[p] + 1,a[p],-1);
	s0.upd(n - newpre + 1,newval,1);
}

void sol3_Qry(int i,int p,int v){
	s0.qry(n - p,a[p] - 1,i,v);
}

bool flg = 0;

void sol(int id){
	tot = 0;
	for(int i = 1;i <= n;++i) P[a[i]].clear();
	for(int i = 1;i <= n;++i) P[a[i] = b[i]].insert(i);
	for(int i = 1;i <= n;++i) pre[i] = prv(i);
	s0.pre();
	for(int i = 1;i <= n;++i){
		if(id == 1) s0.upd(i,n - a[i] + 1,pre[i] == 0);
		if(id == 2) s0.upd(n - i + 1,a[i],1);
		if(id == 3) s0.upd(n - pre[i] + 1,a[i],1);
	}
	for(int i = 1,p,x;i <= m;++i){
		p = pnt[i],x = val[i];
		
		int u = nxt(p);
		P[a[p]].erase(p);
		P[x].insert(p);
		int v = nxt(p,x);
		
		if(id == 1) sol1_Qry(i,p,-1);
		if(id == 1) if(u) sol1_Qry(i,u,-1);
		if(id == 1) if(v) sol1_Qry(i,v,-1);
		if(id == 2) if(pre[p] == 0) sol2_Qry(i,p,-1);
		if(id == 2) if(u && pre[u] == 0) sol2_Qry(i,u,-1);
		if(id == 2) if(v && pre[v] == 0) sol2_Qry(i,v,-1);
		if(id == 3) if(pre[p] == 0) sol3_Qry(i,p,1);
		if(id == 3) if(u && pre[u] == 0) sol3_Qry(i,u,1);
		if(id == 3) if(v && pre[v] == 0) sol3_Qry(i,v,1);
		
		if(!flg){
			if(u && a[p] > a[u] && pre[p] == 0 && pre[u] <= p) ++ans[i];
			if(v && a[p] > a[v] && pre[p] == 0 && pre[v] <= p) ++ans[i];
			if(u && v && u < v && a[u] > a[v] && pre[u] == 0 && pre[v] <= u) ++ans[i];
			if(u && v && v < u && a[v] > a[u] && pre[v] == 0 && pre[u] <= v) ++ans[i];
		}
		
		if(id == 1){
			sol1_Chg(p,prv(p,x),x);
			if(u) sol1_Chg(u,prv(u),a[u]);
			if(v) sol1_Chg(v,prv(v),a[v]);
		} else if(id == 3){
			sol3_Chg(p,prv(p,x),x);
			if(u) sol3_Chg(u,prv(u),a[u]);
			if(v) sol3_Chg(v,prv(v),a[v]);
		} else if(id == 2) sol2_Chg(p,x);
		
		a[p] = x;
		if(u) pre[u] = prv(u);
		if(v) pre[v] = prv(v);
		pre[p] = prv(p,x);
		
		if(!flg){
			if(u && a[p] > a[u] && pre[p] == 0 && pre[u] <= p) --ans[i];
			if(v && a[p] > a[v] && pre[p] == 0 && pre[v] <= p) --ans[i];
			if(u && v && u < v && a[u] > a[v] && pre[u] == 0 && pre[v] <= u) --ans[i];
			if(u && v && v < u && a[v] > a[u] && pre[v] == 0 && pre[u] <= v) --ans[i];
		}
		
		if(id == 1) sol1_Qry(i,p,1);
		if(id == 1) if(u) sol1_Qry(i,u,1);
		if(id == 1) if(v) sol1_Qry(i,v,1);
		if(id == 2) if(pre[p] == 0) sol2_Qry(i,p,1);
		if(id == 2) if(u && pre[u] == 0) sol2_Qry(i,u,1);
		if(id == 2) if(v && pre[v] == 0) sol2_Qry(i,v,1);
		if(id == 3) if(pre[p] == 0) sol3_Qry(i,p,-1);
		if(id == 3) if(u && pre[u] == 0) sol3_Qry(i,u,-1);
		if(id == 3) if(v && pre[v] == 0) sol3_Qry(i,v,-1);
	}
	s0.sol();
	flg = 1;
}

int main(){
	scanf("%d",&n);
	for(int i = 1;i <= n;++i)
		scanf("%d",a + i),b[i] = a[i];
	calc(); printf("%lld\n",sum);
	scanf("%d",&m);
	for(int i = 1;i <= m;++i)
		scanf("%d%d",pnt + i,val + i);
	sol(1); sol(2); sol(3);
	for(int i = 1;i <= m;++i)
		printf("%lld\n",sum += ans[i]);
	return 0;
}
```
