### [【MX-X31-T5】「FAOI-R14」noiday2t3 数据](https://www.luogu.com.cn/problem/P17409)

#### solution

赛时特判掉度数小于 $12$ 的点其他暴力做居然能过。

第一次见这个 trick，写篇题解记录一下。

由于平面图 $\left\lvert E \right\rvert \le 3 \left\lvert V \right\rvert - 6$，所以一定存在一个度数不超过 $5$ 的点。

考虑给边定向，每个节点只维护指向它的节点的背包，然后枚举它出边指向的点选或不选来计算答案。

那么每次找到一个度数不超过 $5$ 的点，将它与还未删去节点的连边定向为出边，并删去这个点，剩下的图依然是平面图，所以每个点的出边数量不超过 $5$。

修改时暴力修改出边指向节点的背包，即撤销原来贡献后再加入新的贡献，询问时枚举出边指向的点选或不选计算答案即可。

时间复杂度 $O(nV+q_1 k V+ q_2 2^k)$，其中 $V=5000,k=5$。

:::info[code]

```cpp
#include<cstdio>
#include<algorithm>
#include<queue>
#include<bitset>
using namespace std;
#define ll long long
#define qwq Ff472130
#define f(i,l,r) for (int i=l;i<=r;i++)
#define F(i,l,r) for (int i=l;i>=r;i--)
constexpr int N=5000+10;
constexpr int V=5000;
constexpr int inf=1e9+10;

inline void read(int &x) {
	x=0;
	char ch=getchar();
	while (ch<48) ch=getchar(); 
	while (ch>=48) x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
}

constexpr int mod=998244353;
inline int ad(int x,int y) {return ((x+y>=mod)?(x+y-mod):(x+y));}
inline void add(int &x,int y) {x=ad(x,y);}

int n,m,q1,q2;
int a[N],d[N],num[N];
vector<int> e[N],T[N];
int f[N][N],g[N][N];

inline void mdf(int x) {g[x][0]=f[x][0];f(i,1,V) add(g[x][i]=g[x][i-1],f[x][i]);}
inline void ins(int *F,int x) {F(i,V,x) add(F[i],F[i-x]);}
inline void del(int *F,int x) {f(i,x,V) add(F[i],mod-F[i-x]);}

inline void topu() {
	queue<int> q;
	f(i,1,n) if (d[i]<=5) q.push(i);
	bitset<N> vis;
	while (!q.empty()) {
		int now=q.front();
		q.pop();
		if (vis[now]) continue;
		vis.set(now);
		for (int v:e[now]) if (!vis[v]) {
			d[v]--;
			if (d[v]<=5) q.push(v);
			T[now].push_back(v);
		}
	}
}

inline int query(int x,int y) {
	static int w[12];
	int cnt=0;ll ret=0;
	for (int v:T[x]) w[cnt++]=a[v];cnt--;
	for (int S=(1<<(cnt+1)),s=0;s<S;s++) {
		int sum=0,now=s;
		while (now) {
			int lb=(now&-now);
			sum+=w[num[lb]];
			now^=lb;
		}
		if (sum<=y) ret+=g[x][y-sum];
	}
	return ret%mod;
}

int main() {
	read(n);read(m);read(q1);read(q2);q1+=q2;
	f(i,1,n) {
		int L;read(L);d[i]=L;
		while (L--) {
			int v;read(v);
			e[i].push_back(v);
		}
	}
	topu();
	f(i,0,4) num[1<<i]=i;
	f(i,1,n) read(a[i]),f[i][0]=1;
	f(i,1,n) for (int v:T[i]) ins(f[v],a[i]);
	f(i,1,n) mdf(i);
	while (q1--) {
		int op,x,y;
		read(op);read(x);read(y);
		if (op==1) {
			for (int v:T[x]) del(f[v],a[x]);
			a[x]=y;
			for (int v:T[x]) ins(f[v],a[x]),mdf(v);
		}
		else printf("%d\n",query(x,y));
	}
	return 0;
}
```

:::
