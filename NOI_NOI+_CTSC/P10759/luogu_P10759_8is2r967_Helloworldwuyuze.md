## P10759 [BalticOI 2024] Jobs

### Des

给定一个森林，点有点权，你有初始权值，每次进入一个点可以让权值加上点权，一个点能被到达当且仅当所有的父亲都被到达，问拓展完子树后的最大价值是多少。

### Sol

~~模拟赛场上看成了 $\text{DAG}$，导致连 $n^2$ 都不会/kk~~。

首先想想 $n^2$ 暴力。

贪心的考虑这个问题。如果进入一个点在当前持有的权值下是可以盈利的，那么我们就可以进入这个点。因此我们想知道所有的点当你持有多少权值的时候它才能盈利。

设 $f_u$ 代表上述含义。首先，如果 $a_u\ge 0$，那么显然不需要任何代价就可以让他盈利，因此此时 $f_u = 0$。

现在假设所有的 $f_v, v\in son_u$ 已经求出来了，考虑通过儿子处理父亲。显然，进入 $u$ 的入场费就必须是 $-a_u$，因此设 $f_u$ 的初值是 $-a_u$，然后现在可以扩展所有的儿子了，因此把儿子以 $f_v$ 为第一关键字，$v$ 为第二关键字进入优先队列。

设 $cur$ 表示你持有的权值，初始为 $0$。如果此时队首的第一关键字，也就是此时的 $f_v$ 要小于 $cur$，表示你可以扩展该点，直接把 $v$ 扩展即可。注意，此时不需要管 $v$ 的子树内情况，因为贪心策略会自动地让你访问 $v$ 的儿子直到你盈利。当 $cur \ge f_u$ 时即可退出循环。

于是，你每次都有可能把所有的儿子都遍历一遍，复杂度 $O(n^2\log n)$。

我们考虑一个很重要的事实：对于 $f_v$ 已经处理过一遍直到盈利的点了，那么我们是不是可以记录一下 $f_v$ 内的点那些没有被扩展过。也就是将剩余的 `priority_queue` 数组不丢掉而是存下来。当 $f_u$ 扩展 $f_v$ 的时候直接把 $v$ 内已经扩展的都扩展掉并让 $cur$ 加上这一些带来的贡献，然后合并当前节点的队列和 $v$ 的队列。这里使用启发式合并可以做到 $O(n\log^2 n)$。

```
#define endl '\n'

using namespace std;

#define int long long
const int INF = 0x3f3f3f3f3f3f3f3f;
typedef pair<int,int> PII;
typedef pair<int,PII> PIII;
const int N = 3e5 + 10;
const int MOD = 1e9 + 7;
inline int max(int x,int y){ return x<y ? y:x; }
inline int min(int x,int y){ return x<y ? x:y; }

int val[N], f[N], fa[N], root[N], a[N];
int n, s;
vector<int> g[N];
priority_queue<PII, vector<PII>, greater<PII> > q[N];

inline int merge(int x,int y){
	if(q[x].size() < q[y].size())	swap(x, y);
	while(q[y].size())	q[x].push(q[y].top()), q[y].pop();
	return x;
}

void dfs(int x){
	for(int y:g[x])	dfs(y);
	q[root[x]].push(mk(f[x], x));
	int cur = 0;
	while(q[root[x]].size()){
		int p = q[root[x]].top().se, cost = q[root[x]].top().fi; q[root[x]].pop();
		if(cur < cost)	f[x] += cost - cur, cur = cost;
		if(x == p){
			cur += val[x];
			for(int y:g[x])	q[root[x]].push(mk(f[y], y));
		}else{
			cur += val[p];
			root[x] = merge(root[x], root[p]);	
		}
		if(cur >= f[x])	return val[x] = cur - f[x], void();
	}
	f[x] = INF;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin>>n>>s;
	for(int i=1;i<=n;++i)	cin>>val[i]>>fa[i], g[fa[i]].pb(i), a[i] = val[i], root[i] = i;
	dfs(0);
	static priority_queue<PII, vector<PII>, greater<PII> > Q;
	priority_queue<PII, vector<PII>, greater<PII> >().swap(Q);
	Q.push(mk(f[0], 0)); int cur = s;
	while(Q.size()){
		int p = Q.top().se; Q.pop();
		if(cur < f[p])	break;
		cur += a[p];
		for(int y:g[p])	Q.push(mk(f[y], y));
	}
	cout<<cur-s<<endl;
	return 0;
}
```
