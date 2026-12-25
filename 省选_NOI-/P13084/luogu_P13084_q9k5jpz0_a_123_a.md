题目要我们求从一个点开始，可以到达哪些点并且将他们的权值放入集合，求集合大小。考虑[Kruskal 重构树](https://oi-wiki.org/graph/mst/#kruskal-%E9%87%8D%E6%9E%84%E6%A0%91) 我们将 $L$ 升序排序后，检查周围的是不是小于等于它，用并查集维护并同时连边。然后我们再跑dfs序将树上子树数颜色转化为区间数颜色。问题就变成区间带修数颜色，用[带修莫队](https://oi-wiki.org/misc/modifiable-mo-algo/)维护即可，复杂度 $O(n^{\frac{5}{3}})$ 其中 $n = r \times c$。     

[带修莫队模版 P1903](https://www.luogu.com.cn/problem/P1903)
#### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 100005
#define intl long long
#define Id(x,y) ((x-1)*c+y)
#define For(i,a,b) for(intl i=a;i<=b;i++)
#define deo(i,a,b) for(intl i=a;i>=b;i--)
intl read() {
	intl x=0,k=1;char ch=getchar();
	while(!isdigit(ch)) {if(ch == '-') k=-1;ch=getchar();}
	while(isdigit(ch)) {x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return x*k;
}
const intl dx[]={0,0,-1,1};
const intl dy[]={1,-1,0,0};
intl n, a[N], p[N], fa[N], pr[N][25], id[N], idx, sz[N], w[N];
vector<intl> g[N];
pair<intl,intl> rrr[N];
intl get(intl x) {return x^fa[x]?fa[x]=get(fa[x]):x;}
void dfs(intl u,intl fath) {
	pr[u][0] = fath;id[u] = ++idx;sz[u] = 1;w[idx] = p[u];
	For(i,1,20) pr[u][i] = pr[pr[u][i-1]][i-1];
	for(auto v:g[u]) dfs(v,u), sz[u] += sz[v];
}
intl bol[N], B, cnt[N], ans, Ans[N];
struct Query {
	intl id, l, r, t;
	bool operator < (const Query&a) const {
		return bol[l]^bol[a.l]?l<a.l:(bol[r]^bol[a.r]?r<a.r:t<a.t);
	}
}q[N<<1];
struct XC{
	intl p, c;
}ch[N<<1];
intl cntq, cntch;
intl Kage(intl x,intl lim) {
	deo(i,20,0) if(a[pr[x][i]] <= lim) x = pr[x][i];
	return x;
} 
int main() {
	intl r = read(), c = read(), Q = read();
	n = r*c;
	For(i,1,r) For(j,1,c) rrr[Id(i,j)] = {i,j};a[0] = 0x7fffffff;
	vector<pair<intl,intl>> vec;
	For(i,1,n) a[i] = read(), vec.push_back({a[i],i}), fa[i] = i;
	For(i,1,n) p[i] = read();
	sort(vec.begin(), vec.end());
	for(auto [qwe,x]:vec) {
		For(i,0,3) {
			intl xx = rrr[x].first + dx[i], yy = rrr[x].second + dy[i];
			if(1 <= xx && xx <= r && 1 <= yy && yy <= c && a[Id(xx,yy)] < qwe) {
				if(get(Id(xx,yy)) == get(x)) continue;
				g[get(x)].push_back(get(Id(xx,yy)));				
				fa[get(Id(xx,yy))] = get(x);
			} 
		}
	}
	intl rt = 0;
	For(i,1,n) if(get(i) == i) rt = i;
	dfs(rt,0);
	memset(Ans,-1,sizeof Ans);
	For(i,1,Q) {
		intl op = read(), y = read(),x = read(), w = read();
		if(op == 1) ch[++cntch] = {id[Id(x,y)],w};
		if(op == 2) {
			if(a[Id(x,y)] > w) {
				q[++cntq] = {cntq,n+1,n+1,cntch};				
				Ans[cntq] = 0;continue;
			}
			intl Haruhi = Kage(Id(x,y), w);
			q[++cntq] = {cntq,id[Haruhi],id[Haruhi]+sz[Haruhi]-1,cntch};
		}
	}
	B = pow(n,1.0/2.0);
	For(i,1,n) bol[i] = (i-1)/B+1;
	intl i = 0, j = 1, t = 0;
	sort(q+1,q+cntq+1);
	For(k,1,cntq) {
		intl id=q[k].id,l=q[k].l,r=q[k].r,time=q[k].t;
		if(Ans[id] != -1) continue;
		while(i < r) ans += !cnt[w[++i]]++;
		while(i > r) ans -= !--cnt[w[i--]];
		while(j < l) ans -= !--cnt[w[j++]];
		while(j > l) ans += !cnt[w[--j]]++;
		while(t < time){
			intl p=ch[++t].p;
			if(p <= i && p >= j){
				ans -= !--cnt[w[p]];
				ans += !cnt[ch[t].c]++;
			}
			swap(w[p],ch[t].c);
		}
		while(t > time) {
			intl p=ch[t].p;
			if(p <= i && p >= j){
				ans -= !--cnt[w[p]];
				ans += !cnt[ch[t].c]++;
			}
			swap(w[p],ch[t--].c);
		}
		Ans[id] = ans;
	}
	For(i,1,cntq) printf("%lld\n", Ans[i]);
	return 0;
}
```
updata:带修莫队复杂度修改（2026.3.24）。
