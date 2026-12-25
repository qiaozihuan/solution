## P7206 [COCI2019-2020#3] Lampice

团队奆神 @居然有个高手 出题的时候帮忙查重才查到的题，标算应该是 $O(n\log^3n)$ 或常数巨大的 $O(n\log^2n)$ 复杂度的，但是奆佬 @clyclycly 和 @居然有个高手 发现算法可以优化到 $O(n\log^2n)$。

#### 题意简述

给定一棵树，每个节点有一个字母，求树上最长回文路径。

#### 分析

- **Subtask1:** 直接暴力即可，枚举起点做 `dfs`，记录对应的正反 `Hash` 值，二者相等时暴力统计即可。复杂度 $O(n^2)$。期望得分 $17pts$。

- **Subtask2:** 显然此时树的形态是一条链，显然可以直接在原串上做 `Manacher`，结合上文，期望得分达到 $42pts$。

- **正解：**（为什么不讲 `Subtask3`？~~因为我也不知道它有什么性质~~）。
首先不难发现，由于回文串的头尾相同，所以当存在长度为 $2k(k\in\N_+)$ 的合法路径时，长度为 $2(k-1), 2(k-2), \dots, 4, 2$ 的合法路径一定存在；同理，当存在长度为 $2k-1$ 的合法路径时，长度为 $2(k-1)-1,2(k-2)-1,\dots,3,1$ 的合法路径也一定存在。于是启发我们进行奇偶分组二分从而将求值问题转化为判定性问题。
于是考虑判定的过程枚举 $lca$，统计从 $lca$ 的每一棵子树到另一棵子树（包含 $lca$ 本身）的路径。统计过程中，不妨定义我们已经统计好的路径为**左链**，则我们可以记录左链的正反 $Hash$ 值，记作 $Hash_l$ 和 $reHash_l$，以及路径长度 $len_l$。与其对应，目前正在统计的则为**右链**，并与**左链**对应分别定义正反 $Hash$ 值与长度 $Hash_r,reHash_r,len_r$。记 $Hash$ 实现中进位制为 $p$ 进制，总的链长度为 $len$，若左右匹配，那么就应该满足 $Hash_l\times p^{len_r}+Hash_r=reHash_r\times p^{len_l}+reHash_l$。移项整理得 $Hash_l\times p^{len_r}-reHash_l=reHash_r\times p^{len_l}-Hash_r$。则等式左右两边只与 $l,r$ 相关，考虑用 `unordered_map` 存储。这样复杂度就为 $O(n^2\log n)$。
这显然是好优化的：用点分治可以控制树高为 $\log n$ 级别，于是复杂度优化为 $O(n\log^2n)$。
然而此题并没有就此结束（因为奆(~~du~~)佬(~~liu~~)出了毒瘤数据卡常数）：考虑 `unordered_map` 常数巨大，于是手写 $Hash Table$ 优化掉这个常数；观察到二分次数较多，直接建出点分树；求出树的直径缩小二分上界；判断当前连通块的直径与 $len$ 的大小进行剪枝；当左右的链长之一超过 $len$ 时，直接剪枝掉。
这样就得到了常数较小的 $O(n\log^2n)$。

PS：经过实验测试，如果此题的数据完全随机且点数 $n$ 为 $1\times10^5$ 量级，回文串长度会稳定于 $9$ 左右，概率稳定于 $50\%$ 左右（~~本题不满足此性质~~）。

此处给出 `COCI` 提供的官方 `std` 和碾爆 `std` 的奆佬 @clyclycly 的 $O(n\log^2n)$ 做法。

```cpp
/*
COCI 的官方 std，很有 C++ 风格的代码。
由于大量使用 STL 容器，常数巨大，但足以通过本题。
*/
#include <bits/stdc++.h>
using namespace std;

const int maxn = 5e4 + 5;

struct Tree {
	vector<int> nodes;  // original mapping
	vector<int> adj[maxn];
};

class Decompositor {
public:
	Decompositor(const Tree &tree) : tree_(tree), next_label_(0) {
		size_.resize(tree.nodes.size());
		done_.resize(tree.nodes.size());
		queue_.push(0);
	}

	// vraca sljedece dekomponirano stablo
	bool NextTree(Tree &decomposed_tree) {
		int node = GetQueuedNode();
		if (node == -1) return false;

		CalculateSize(node);
		int centroid = FindCentroid(node, size_[node]);
		assert(centroid != -1);

		// build tree
		next_label_ = 0;
		BuildTree(decomposed_tree, centroid);

		// mark labels
		done_[centroid] = true;
		for (int y : tree_.adj[centroid])
			queue_.push(y);
		return true;
	}

private:
	const Tree &tree_;
	queue<int> queue_;
	vector<int> size_;
	vector<bool> done_;
	int next_label_;

	int GetQueuedNode() {
		for (; !queue_.empty(); queue_.pop()) {
			int x = queue_.front();
			if (!done_[x]) return x;
		}
		return -1;
	}

	void CalculateSize(int x, int prev = -1) {
		size_[x] = 1;
		for (int y : tree_.adj[x]) {
			if (y == prev || done_[y]) continue;
			CalculateSize(y, x);
			size_[x] += size_[y];
		}
	}

	int FindCentroid(int x, int tot_size, int prev = -1) {
		if (IsCentroid(x, tot_size)) return x;
		for (int y : tree_.adj[x]) {
			if (y == prev || done_[y]) continue;
			int q = FindCentroid(y, tot_size, x);
			if (q != -1) return q;
		}
		return -1;
	}

	bool IsCentroid(int x, int tot_size) {
		bool flag = false;
		if (2 * (tot_size - size_[x]) > tot_size) return false;
		for (int y : tree_.adj[x]) {
			if (done_[x] || size_[y] > size_[x]) continue;
			if (2 * size_[y] > tot_size) return false;
		}
		return true;
	}

	void BuildTree(Tree &target, int x, int prev = -1, int prev_label = -1) {
		int label = next_label_++;
		target.nodes[label] = x;
		if (prev_label != -1)
			target.adj[prev_label].push_back(label);
		for (int y : tree_.adj[x]) {
			if (y == prev || done_[y]) continue;
			BuildTree(target, y, x, label);
		}
	}
};

const int MAXN = 100100;
char input[MAXN];

class TreeSolver {
public:
	TreeSolver(const Tree &tree): tree_(tree) {
		hash_down_.resize(tree.nodes.size());
		hash_up_.resize(tree.nodes.size());
		hash_set_.resize(tree.nodes.size());
		stack_.reserve(tree.nodes.size());
	}

	void Build(int x = 0, int dep = 0, long long hdown = 0, long long hup = 0) {
		const char c = input[tree_.nodes[x]];
		hash_down_[x] = hdown * BASE + c;
		hash_up_[x] = hup + power_[dep] * c;
		for (int y : tree_.adj[x]) {
			Build(y, dep + 1, hash_down_[x], hash_up_[x]);
		}
	}

	int Solve() {
		return max(2 * Run(0) + 1, 2 * Run(1));
	}

	int Run(int k) {
		int lo = 0, hi = (int)tree_.nodes.size();
		while (lo < hi) {
			int mid = (lo + hi + 1) / 2;
			if (Check(mid, k)) lo = mid;
			else hi = mid - 1;
		}
		return lo;
	}

	static void InitPowers() {
		power_[0] = 1;
		for (int i = 1; i < MAXN; ++i)
			power_[i] = power_[i - 1] * BASE;
	}

private:
	static const int BASE = 31337;
	static long long power_[MAXN];
	Tree tree_;
	vector<long long> hash_down_;
	vector<long long> hash_up_;
	vector<unordered_set<long long>> hash_set_;
	vector<int> stack_;

	void SetHashes(int x, int dep) {
		hash_set_[dep].insert(hash_down_[x]);
		for (int y : tree_.adj[x])
			SetHashes(y, dep + 1);
	}

	void ResetHashes() {
		for (auto &it : hash_set_)
			it.clear();
	}

	// k 0 za neparno, 1 za parno
	bool Check(int len, int k) {
		// pazi na prazni string
		if (len == 0 && k == 1) return true;
		stack_.clear();
		stack_.push_back(0);
		const int n = (int)tree_.adj[0].size();
		for (int step = 0; step < 2; ++step) {
			ResetHashes();
			for (int i = 0; i < n; ++i) {
				const int node = tree_.adj[0][i];
				if (i > 0 && CheckSubtree(len, node, k)) return true;
				if (i + 1 != n) SetHashes(node, 1);
			}
			reverse(tree_.adj[0].begin(), tree_.adj[0].end());
		}
		return false;
	}

	bool CheckSubtree(int len, int x, int k) {
		const int dep = (int)stack_.size();
		stack_.push_back(x);
		bool ret = false;
		if (dep >= len) {
			if (CheckChain(len, dep, k)) {
				stack_.pop_back();
				return true;
			}
		}
		for (int y : tree_.adj[x]) {
			if (CheckSubtree(len, y, k)) {
				stack_.pop_back();
				return true;
			}
		}
		stack_.pop_back();
		return false;
	}

	bool CheckChain(int len, int dep, int k) {
		int tot_len = 2 * len - k;
		if (dep >= tot_len) {
			long long hdown = hash_down_[stack_.back()];
			long long hup = hash_up_[stack_.back()];
			int i = dep - tot_len;
			if (i > 0) {
				hdown -= power_[tot_len + 1] * hash_down_[stack_[i - 1]];
				hup -= hash_up_[stack_[i - 1]];
			}
			return hdown * power_[i] == hup;
		}
		int tail = tot_len - dep;
		int head = dep - tail;
		if (hash_down_[stack_[head]] != hash_up_[stack_[head]])
			return false;
		long long hdown = hash_down_[stack_.back()];
		if (head > 0) hdown -= power_[tail + 1] * hash_down_[stack_[head - 1]];
		return hash_set_[tail].find(hdown) != hash_set_[tail].end();
	}
};

long long TreeSolver::power_[MAXN];

void LoadTree(Tree &tree) {
	int n;
	scanf("%d", &n);
	scanf("%s", input);
	for (int i = 0; i < n - 1; ++i) {
		int u, v;
		scanf("%d%d", &u, &v);
		u--;
		v--;
		tree.adj[u].push_back(v);
		tree.adj[v].push_back(u);
	}
}

int main(void) {
	TreeSolver::InitPowers();

	Tree tree;
	LoadTree(tree);
	Decompositor decomp(tree);

	// border case :/
	if (tree.nodes.size() == 2 && input[0] == input[1]) {
		printf("2\n");
		return 0;
	}

	int ans = 0;
	for (Tree decomp_tree; decomp.NextTree(decomp_tree);) {
		TreeSolver solver(decomp_tree);
		solver.Build();
		ans = max(ans, solver.Solve());
	}

	printf("%d\n", ans);

	return 0;
}

```

```cpp
/*
@clyclycly 奆神的代码，最优解排行榜一。
*/
#include <bits/stdc++.h>
using namespace std;
namespace FastIO {
char buf[1 << 10], buf2[1 << 21], a[21], *p1 = buf, *p2 = buf, hh = '\n';
int p, p3 = -1;
void read() {}
void print() {}
inline int getc() {
	return p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 10, stdin), p1 == p2) ? EOF : *p1++;
}
inline void read(int &x) {
	x = 0;
	char ch = getc();
	while (!isdigit(ch)) {
		ch = getc();
	}
	while (isdigit(ch)) {
		x = (x << 1) + (x << 3) + (ch ^ '0');
		ch = getc();
	}
}
inline void print(int x) {
	do {
		a[++p] = x % 10 + 48;
	} while (x /= 10);
	do {
		buf2[++p3] = a[p];
	} while (--p);
	buf2[++p3] = hh;
	fwrite(buf2, 1, p3 + 1, stdout), p3 = -1;
}
}
#define read FastIO::read
#define print FastIO::print
int sum;
const int N=2e5+5,p=13331;
unsigned long long Pow[N],cd[N/2],cu[N/2];
int n,head[N],tot,sz[N],mx,rot,ans,mxdep,mxl[N],st[N],cs[N],top,len,fr,g,root[N],tp,sT,ed;
pair<int,int> q[N];
char s[N];
bool bz[N],Pd;
struct Vint {
	int head[N],tot,rt[N];
	struct node {
		int nex,y;
	} e[N];
	inline void add(int p,int x) {
		e[++tot]= {rt[p],x};
		rt[p]=tot;
	}
} mxd;
struct Vun {
	int head[N],tot,rt[N];
	struct node {
		int nex;
		unsigned long long y;
	} e[N];
	inline void add(int p,unsigned long long x) {
		e[++tot]= {rt[p],x};
		rt[p]=tot;
	}
} v;
struct edge {
	int nex,y;
} e[N<<1];
inline void add(int x,int y) {
	e[++tot]= {head[x],y};
	head[x]=tot;
}
const int mod=199999;
struct Hash {
	int head[mod],tot,del[N];
	struct edge {
		int nex,c;
		unsigned long long y;
	} e[N];
	inline void clear() {
		while(del[0]) head[del[del[0]--]]=0;
		tot=0;
	}
	inline void insert(unsigned long long x) {
		int t=x%mod;
		for(register int i=head[t]; i; i=e[i].nex) {
			if(e[i].y==x) {
				e[i].c++;
				return;
			}
		}
		if(!head[t]) del[++del[0]]=t;
		e[++tot]= {head[t],1,x};
		head[t]=tot;
	}
	inline void erase(unsigned long long x) {
		int t=x%mod;
		for(register int i=head[t]; i; i=e[i].nex) {
			if(e[i].y==x) {
				e[i].c--;
				return;
			}
		}
	}
	inline int ask(unsigned long long x) {
		int t=x%mod;
		for(register int i=head[t]; i; i=e[i].nex) if(e[i].y==x) return e[i].c;
		return 0;
	}
} hd;
inline void dfs(int x,int f,int Sz,int d) {
	sz[x]=1;
	mxdep=max(mxdep,d++);
	int t=-1;
	for(register int i=head[x]; i; i=e[i].nex) {
		int y=e[i].y;
		if((y^f)&&!bz[y]) dfs(y,x,Sz,d),sz[x]+=sz[y],t=max(t,sz[y]);
	}
	t=max(t,Sz-sz[x]);
	if(t<mx) mx=t,rot=x;
}
inline void dfs1(int x,int f,int d,unsigned long long dis1,unsigned long long dis2) {
	if(Pd||d>=len) return;
	dis1=dis1*p+s[x],dis2=dis2+Pow[d++]*s[x];
	cd[d]=dis1;
	cu[d]=dis2;
	if((len>>1)<=d) {
		int t=len>>1;
		unsigned long long t1=dis1-Pow[t]*cd[d-t];
		if(d==t) {
			if(len&1) {
				if(hd.ask(t1+s[fr]*Pow[d])) {
					Pd=1;
					return;
				}
			} else if(hd.ask(t1)) {
				Pd=1;
				return;
			}
		} else if(hd.ask(t1-cu[d-t-(len&1)]*Pow[len-d])) {
			Pd=1;
			return;
		}
	}
	for(register int i=head[x]; i; i=e[i].nex) if((e[i].y^f)&&!bz[e[i].y]) dfs1(e[i].y,x,d,dis1,dis2);
}
inline void dfs2(int x,int f,int d,unsigned long long dis1) {
	dis1=dis1*p+s[x];
	v.add(g,dis1);
	hd.insert(dis1);
	if(d>=(len+1>>1)) return;
	for(register int i=head[x]; i; i=e[i].nex) if((e[i].y^f)&&!bz[e[i].y]) dfs2(e[i].y,x,d+1,dis1);
}
inline void calc(int x) {
	if(mxl[x]<len) return;
	top=0;
	for(register int i=head[x]; i; i=e[i].nex) if(!bz[e[i].y]) st[++top]=e[i].y;
	hd.clear(),hd.insert(s[x]),fr=x,g=v.tot=0;
	for(register int i=1; i<=top; ++i) g++,v.rt[g]=0,dfs2(st[i],x,2,s[x]);
	for(register int i=top,j=mxd.rt[x]; i>=1; --i,j=mxd.e[j].nex) {
		if(mxd.e[j].y>=(len>>1)) {
			for(register int k=v.rt[i]; k; k=v.e[k].nex) hd.erase(v.e[k].y);
			dfs1(st[i],x,0,0,0);
			for(register int k=v.rt[i]; k; k=v.e[k].nex) hd.insert(v.e[k].y);
			if(Pd) return;
		}
	}
//	cout<<x<<": "; for(register int i=1;i<=top;++i) cout<<st[i]<<" "; cout<<" -> "<<ans<<"\n";
}
inline void Solve(int x,int sum) {
	root[++tp]=x;
	bz[x]=1;
	int t1,t2;
	t1=t2=0;
	for(register int i=head[x],y; i; i=e[i].nex) {
		y=e[i].y;
		if(!bz[y]) {
			int cnt=sz[x]>sz[y]?sz[y]:sum-sz[x];
			mxdep=-1e9,mx=1e9,dfs(y,0,cnt,1);
			mxd.add(x,mxdep);
			cs[x]++;
			if(mxdep>=t1) t2=t1,t1=mxdep;
			else t2=max(t2,mxdep);
			Solve(rot,cnt);
		}
	}
	mxl[x]=t1+t2+1;
}
inline void solve(int x) {
	if(Pd) return;
	bz[x]=1;
	calc(x);
	for(register int i=1; i<=cs[x]; ++i) solve(root[++tp]);
}
inline bool check(int mid) {
	len=mid,Pd=0;
	while(tp) bz[root[tp--]]=0;
	solve(root[++tp]);
	return Pd;
}
inline pair<int,int> BFS(int t) {
	sT=0,ed=-1;
	q[++ed]= {0,t};
	int mx,mx2=-1;
	while(sT<=ed) {
		int x=q[sT].second,c=q[sT++].first;
		bz[x]=1;
		if(c>mx2) mx2=c,mx=x;
		for(register int i=head[x]; i; i=e[i].nex) if(!bz[e[i].y]) q[++ed]= {c+1,e[i].y};
	}
	for(register int i=1; i<=n; ++i) bz[i]=0;
	return {mx2,mx};
}
int main() {
//	freopen("path17.in","r",stdin);
//	freopen("t1.out","w",stdout);
	ans=1,scanf("%d%s",&n,s+1);
	Pow[0]=1;
	for(register int i=1; i<=n; ++i) Pow[i]=Pow[i-1]*p;
	for(register int i=1,x,y; i<n; ++i) {
		read(x),read(y);
		add(x,y),add(y,x);
	}
	mx=1e9,dfs(1,0,n,0);
	Solve(rot,n);
	for(register int i=1; i<=n; ++i) bz[i]=0;
	tp=0;
	pair<int,int> t=BFS(1),t2=BFS(t.second);
	int l=1,r=t2.first+2>>1,mid;
	while(l<=r) {
		mid=l+r>>1;
		if(check(mid<<1)) l=mid+1;
		else r=mid-1;
	}
	ans=max(ans,r<<1);
	l=r,r=t2.first>>1;
	if(l<=r) {
		while(l<=r) {
			mid=l+r>>1;
			if(check(mid<<1|1)) l=mid+1;
			else r=mid-1;
		}
		ans=max(ans,r<<1|1);
	}
	print(ans);
	return 0;
}
```
