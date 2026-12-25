调整法构造。

由于鸟、食物、操作次数都相等，每次操作必须让一个鸟匹配上一个食物。每个鸟只能与初始局面中四个方向上的第一个食物匹配，于是鸟向食物连边可以得到一个点数边数都是 $O(n)$ 的二分图，我们就是要找到一组二分图的完美匹配，使得存在一种操作顺序保证每只鸟都能准确吃掉食物。

不妨假设我们已经找到了这样一组匹配，考虑这对操作顺序带来的限制，就是每只鸟到他要吃的食物之间的所有鸟都要晚于这只鸟起飞，于是每只鸟向这些鸟连边，容易发现，每个点在一个方向上至多被匹配边跨越一次，也就是说每个点的入度至多只有 $4$，这样建图得到的图 $G$ 仍然是点数边数均为 $O(n)$ 的。如果 $G$ 中无环，说明这组匹配就是可行的，图的拓扑序就是一组可行解，否则导出了矛盾，说明方案不可行。

问题在于我们只能用流 / 匈牙利算法得到这个二分图的一组完美匹配，无法保证其合法性。考虑调整法，假设出现了一组环：

![](https://cdn.luogu.com.cn/upload/image_hosting/6cgy0iow.webp)

我们发现，只需要将每个红点的匹配点循环移位一位就可以把这个环解掉，设原来环上点的匹配点分别为 $[C_1,C_2,\dots,C_k]$，将其调整为 $[C_k,C_1,C_2,\dots,C_{k-1}]$。考虑证明其正确性，对于环上相邻点 $u,v$，存在边 $u\to v$ 的意义就是有食物 $w$ 使得 $u,v$ 同时可达，那么把 $v$ 的匹配点调整为 $w$ 是可行的，这样 $u$ 失配了再沿着环往前调整即可。因此调整之后仍然满足完美匹配，并且把环解掉了。因此直接暴力重复这个过程：找环、把环上点的匹配点循环移位，重新建图并重复上述过程直到不存在环。这样消环的过程只会进行 $O(n)$ 次，因此总时间复杂度 $O(n^2)$。

:::success[代码]
```cpp
#include <bits/stdc++.h>
#define psb push_back

using namespace std;

typedef long long ll;
const int mod=1e9+7;
inline int Mod(int x) { return x<0 ? x+mod : (x>=mod ? x-mod : x); }
inline void adm(int &x,int y) { x=Mod(x+y); }
inline int qmi(ll a,int b) { ll res=1; for (;b;b>>=1,a=a*a%mod) if (b&1) res=res*a%mod; return res; }
const int N=5010;
int n; int r1[N], c1[N], r2[N], c2[N];
int idx1[N][N],idx2[N][N]; vector<int> GGBond[N]; 

int match[N], inv[N];
int vis[N], ti;
bool dfs_match(int u)
{
	for (int v : GGBond[u])
	{
		v-=n;
		if (vis[v]!=ti)
		{
			vis[v]=ti;
			if (!match[v] || dfs_match(match[v]))
			{
				match[v]=u;
				return true;
			}
		}
	}
	return false;
}

vector<int> G[N];
void build()
{
	for (int i=1;i<=n;i++) G[i].clear();
	auto add = [&](int x,int y) { if (y) G[x].psb(y); };
	for (int i=1;i<=n;i++)
	{
		int o=match[i];
		if (r2[o]<r1[i] && c2[o]==c1[i]) { for (int x=r1[i]-1;x>r2[o];x--) add(i,idx1[x][c2[o]]); }
		else if (r2[o]>r1[i] && c2[o]==c1[i]) { for (int x=r1[i]+1;x<r2[o];x++) add(i,idx1[x][c2[o]]); }
		else if (r2[o]==r1[i] && c2[o]<c1[i]) { for (int y=c1[i]-1;y>c2[o];y--) add(i,idx1[r2[o]][y]); }
		else if (r2[o]==r1[i] && c2[o]>c1[i]) { for (int y=c1[i]+1;y<c2[o];y++) add(i,idx1[r2[o]][y]); }
		else { cout << "???\n"; }
	}
}

int pre[N]; bool flag; bool in_stk[N];
void dfs(int u)
{
	if (flag) return; 
	vis[u]=ti; in_stk[u]=true;
	for (int v : G[u])
	{
		if (vis[v]!=ti) pre[v]=u, dfs(v);
		else if (in_stk[v] && !flag)
		{
			flag=true; int p=u;
			vector<int> cyc; cyc.psb(v);
			while (p!=v) cyc.psb(p), p=pre[p]; cyc.psb(v);
			reverse(cyc.begin(), cyc.end());
			int lst=match[cyc[0]]; for (int i=1;i<(int)cyc.size();i++) swap(lst,match[cyc[i]]);
		}
	}
	in_stk[u]=false;
}

int q[N], deg[N]; int order[N];
void toposort()
{
	for (int i=1;i<=n;i++) deg[i]=0;
	for (int i=1;i<=n;i++) for (int v : G[i]) deg[v]++;
	int hh=0, tt=-1, tot=0; for (int i=1;i<=n;i++) if (!deg[i]) q[++tt]=i;
	while (hh<=tt)
	{
		int u=q[hh++]; order[++tot]=u;
		for (int v : G[u]) if (!--deg[v]) q[++tt]=v;
	}
}

void solve()
{
	cin >> n; int LXX=0, LXY=0;
	for (int i=1;i<=n;i++) cin >> r1[i] >> c1[i], LXX=max(LXX,r1[i]), LXY=max(LXY,c1[i]);
	for (int i=1;i<=n;i++) cin >> r2[i] >> c2[i], LXX=max(LXX,r2[i]), LXY=max(LXY,c2[i]);
	for (int i=1;i<=n;i++) idx1[r1[i]][c1[i]]=i, idx2[r2[i]][c2[i]]=i;
	for (int i=1;i<=n;i++) GGBond[i].clear();
	auto add = [&](int x,int y) { if (y) GGBond[x].psb(y+n); };
	for (int i=1;i<=n;i++)
	{
		int x=r1[i], y=c1[i]; while (x>=1 && idx1[x][y]) x--; add(i,idx2[x][y]);
		x=r1[i], y=c1[i]; while (x<=LXX && idx1[x][y]) x++; add(i,idx2[x][y]);
		x=r1[i], y=c1[i]; while (y>=1 && idx1[x][y]) y--; add(i,idx2[x][y]);
		x=r1[i], y=c1[i]; while (y<=LXY && idx1[x][y]) y++; add(i,idx2[x][y]);
	}
	for (int i=1;i<=n;i++) match[i]=0, vis[i]=0; ti=0; int mcnt=0;
	for (int i=1;i<=n;i++) ++ti, mcnt+=dfs_match(i);
	if (mcnt<n) cout << "No\n"; 
	else
	{
		for (int i=1;i<=n;i++) inv[match[i]]=i;
		for (int i=1;i<=n;i++) match[i]=inv[i];
		//for (int i=1;i<=n;i++) cout << i << " " << match[i] << "\n"; return;
		for (int i=1;i<=n;i++) vis[i]=0;
		while (true)
		{
			build();
			flag=false; ++ti;
			for (int i=1;i<=n;i++) if (vis[i]!=ti) dfs(i);
			if (!flag) break;
		}
		toposort(); cout << "Yes\n";
		for (int i=1;i<=n;i++)
		{
			int u=order[i], o=match[u];
			if (r2[o]<r1[u] && c2[o]==c1[u]) cout << u << " U\n";
			else if (r2[o]>r1[u] && c2[o]==c1[u]) cout << u << " D\n";
			else if (r2[o]==r1[u] && c2[o]<c1[u]) cout << u << " L\n";
			else if (r2[o]==r1[u] && c2[o]>c1[u]) cout << u << " R\n";
			else { cout << "???\n"; }
		}
	}
	for (int i=1;i<=n;i++) idx1[r1[i]][c1[i]]=0, idx2[r2[i]][c2[i]]=0; 
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int T; cin >> T; while (T--) solve();
	
	return 0;
}
```
:::
