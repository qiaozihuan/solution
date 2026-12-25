唐诗了，模拟赛出了这道题，也许只有我这种 nt 才能想到用线段树分治去做。   
前面的和大家一样，有用的答案只存在于最小生成树上。因此先建出最小生成树，然后考虑怎么维护异色树边最小值。   
我们考虑一个经典的 trick：当一个点同时对父亲和儿子有贡献的时候，我们将贡献拆为对父亲的，和对儿子的，这样每次就能 $O(1)$ 修改。  
由于询问异色边权最小值，我们要对每个节点记录：当前最小的边权；最小边另一端的颜色；与最小边另一端颜色不同的最小边。  
这三个信息在加入的时候容易维护，但修改颜色的时候不好维护。  
有一个瞬间线段树分治出现在我的脑海里，我们不放考虑线段树分治。  
套路地，原来的 $\mathcal O(n)$ 个修改，放在线段树上变成了 $\mathcal O(n\log n)$ 个加入。  
现在在分治过后的树上维护以上的三个信息，用栈存下修改信息，回溯的时候回退即可。  
时间复杂度 $\mathcal O(n\log n)$


```cpp
#include<bits/stdc++.h>
using namespace std;
namespace slowIO
{
	const int _Pu = 1 << 23;
	const int _d = 32;
	char buf[_Pu];
	char obuf[_Pu];
	char *p1 = buf + _Pu;
	char *p2 = buf + _Pu;
	char *p3 = obuf, *p4 = obuf + _Pu - _d;
	inline void flushin()
	{
		memmove(buf, p1, p2 - p1);
		int rlen = fread(buf + (p2 - p1), 1, p1 - buf, stdin);
		if (p1 - rlen > buf) { buf[p2 - p1 + rlen] = EOF; }
		p1 = buf;
	}
	inline void flushout() { fwrite(obuf, p3 - obuf, 1, stdout), p3 = obuf; }
	template <typename T> inline void read(T &x)
	{
		if (p1 + _d > p2) { flushin(); }
		int isne = 0;
		for (; !isdigit(*p1); ++p1) { isne = (*p1 == '-'); }
		x = (*p1++ - '0');
	    for (; isdigit(*p1); ++p1) { x = x * 10 + (*p1 - '0'); }
		if (isne) { x = -x; }
	}
	template <typename T> inline void write(T x, char end = '\n')
	{
		if (p3 > p4) { flushout(); }
		if (x < 0) { *p3++ = '-'; x = -x; }
		char sta[20];
		char *top = sta;
		do { *top++ = (x % 10) + '0'; x /= 10; } while (x);
		do { *p3++ = *--top; } while (top != sta);
		(*p3++) = end;
	}
} using namespace slowIO;
const int N=2e5+5;
int n, m, k, q;
struct E{
	int u, v, w;
} e[N*4];
vector<pair<int, int> > g[N];
bool cmp(E a, E b) {
	return a.w<b.w;
}
int fa[N];
int find(int x) {
	return fa[x]==x?x:fa[x]=find(fa[x]);
} 
int col[N], tc[N], lst[N], ft[N], lt[N];
void dfs(int u, int fa) {
	ft[u]=fa;
	for(auto t:g[u]) {
		int v=t.first;
		if(v==fa) continue ;
		lt[v]=t.second; dfs(v, u);
	}
}
int mn1[N], cc1[N], mn2[N];

vector<pair<int, int> > t[N*4];
void update(int u, int l, int r, int L, int R, pair<int, int> v) {
	if(L>R) return ;
	if(L<=l&&r<=R) return void(t[u].push_back(v));
	int mid=l+r>>1;
	if(L<=mid) update(u<<1, l, mid, L, R, v);
	if(R>mid) update(u<<1|1, mid+1, r, L, R, v);
}
struct MM{
	int x, m1, c1, m2;
} st[N*4];
int top;
void mk(int x) {
	st[++top]={x, mn1[x], cc1[x], mn2[x]};
}

void solve(int u, int l, int r, int mn) {
	int prmn=mn, lst=top;
	for(auto v:t[u]) {
		int x=v.first, c=v.second;
		tc[x]=c;
		if(tc[ft[x]]&&tc[ft[x]]!=tc[x])
			mn=min(mn, lt[x]);
		int f=ft[x];
		
		if(lt[x]<mn1[f]) {
			mk(f);
			if(tc[x]!=cc1[f]) mn2[f]=mn1[f], mn1[f]=lt[x], cc1[f]=tc[x];
			else mn1[f]=lt[x];
		} else if(lt[x]<mn2[f]&&tc[x]!=cc1[f]) {
			mk(f);
			mn2[f]=lt[x];
		}
		
		if(tc[x]!=cc1[x]) mn=min(mn, mn1[x]);
		else mn=min(mn, mn2[x]);
		 
	}
	if(l==r) {
		printf("%d\n", mn);
	} else {
		int mid=l+r>>1;
		solve(u<<1, l, mid, mn);
		solve(u<<1|1, mid+1, r, mn);
	}
	for(auto v:t[u]) {
		int x=v.first, c=v.second;
		tc[x]=0;
	}
	while(top>lst) {
		int x=st[top].x, m1=st[top].m1, c1=st[top].c1, m2=st[top].m2;
		top--;
		mn1[x]=m1;
		cc1[x]=c1;
		mn2[x]=m2;
	}
	mn=prmn;
}
int main() {
//	freopen("cup.in", "r", stdin);
//	freopen("cup.out","w",stdout);
	memset(mn1, 0x3f, sizeof(mn1));
	memset(mn2, 0x3f, sizeof(mn2));
	read(n); read(m); read(k); read(q);
	for(int i=1; i<=m; i++) {
		int u, v, w;
		read(u); read(v); read(w);
		e[i]={u, v, w};
	}
	sort(e+1, e+1+m, cmp);
	int tot=0;
	for(int i=1; i<=n; i++) fa[i]=i;
	for(int i=1; i<=m; i++) {
		int u=find(e[i].u), v=find(e[i].v), w=e[i].w;
		int x=e[i].u, y=e[i].v;
		if(u==v) continue ;
		fa[u]=v; tot++;
		g[x].push_back({y, w});
		g[y].push_back({x, w});
		if(tot==n-1) break ;
	}
	dfs(1, 0);
	for(int i=1; i<=n; i++) 
		read(col[i]), lst[i]=1;
	for(int i=1; i<=q; i++) {
		int x, c;
		read(x); read(c);
		update(1, 1, q, lst[x], i-1, {x, col[x]});
		lst[x]=i; col[x]=c;
	} 
	for(int i=1; i<=n; i++) {
		update(1, 1, q, lst[i], q, {i, col[i]});
	}
	solve(1, 1, q, 1e9);
	return 0;
}
```
