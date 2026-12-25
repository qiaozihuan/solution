简单题。

考虑固定 $k$，考察 $\text{lcp}(i,i+k)=x$，则 $s_{[i,i+x-1]}$ 为 $s_{[i,i+k+x-1]}$ 的 $\text{border}$，该串有长度为 $k$ 的周期，也即存在 $\lfloor \frac{k}{x}\rfloor+1$ 的重复。暴力枚举 $k,i$ 复杂度 $O(n^2)$，考虑优化。

字符串非字典序题，无脑上 $\text{SAM}$，现在只需要考虑一个节点上所有等价类之间的贡献，显然 $x$ 直接取节点的 $len_u$，显然需要最小化 $k$，而这样的 $k$ 只会在相邻的 $\text{endpos}$ 中取得。

因此暴力一点，直接 $\text{set}$ 启发式合并维护 $\text{endpos}$，每次在插入的时候检查相邻元素即可，复杂度 $O(n\log^2 n)$。

还可以更优秀一点，注意到瓶颈在于快速提取所有 $\text{endpos}$ 的本质不同相邻元素，可以使用我在 [P7361 「JZOI-1」拜神](https://www.luogu.com.cn/problem/P7361) 中 [题解](https://www.luogu.com.cn/article/bnnnevki) 提到的爆标做法，使用点分治和离线桶排做到 $O(n\log n)$。笔者实现的是较为简单的 $2\log n$ 做法。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <set>
using namespace std;

int n,tot=1,K,L,P;
char c[50005];
int fa[100005];
int len[100005];
int mp[100005][2];
set <int> st[100005];
vector <int> g[100005];

inline int ins(int c,int las){
	if(mp[las][c]){
		int p=las,v=mp[p][c];
		if(len[p]+1==len[v]) return v;
		int x=++tot;
		len[x]=len[p]+1;
		for(int i:{0,1}) mp[x][i]=mp[v][i];
		while(mp[p][c]==v) mp[p][c]=x,p=fa[p];
		fa[x]=fa[v],fa[v]=x;
		return x;
	}
	int x=++tot,p=las;
	len[x]=len[p]+1;
	while(p&&!mp[p][c]) mp[p][c]=x,p=fa[p];
	if(!p) fa[x]=1;
	else{
		int v=mp[p][c];
		if(len[p]+1==len[v]) fa[x]=v;
		else{
			int y=++tot;
			len[y]=len[p]+1;
			for(int i:{0,1}) mp[y][i]=mp[v][i];
			while(mp[p][c]==v) mp[p][c]=y,p=fa[p];
			fa[y]=fa[v],fa[x]=fa[v]=y;
		}
	}
	return x;
}

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline void solve(int u){
	int mn=1e9,pos=0;
	for(int v:g[u]){
		solve(v);
		if(st[u].size()>st[v].size()) swap(st[u],st[v]);
		for(int v:st[v]) st[u].insert(v);
		for(int v:st[v]){
			auto it=st[u].find(v);
			if(it!=st[u].begin()){
				int x=*it-*prev(it);
				if(x<mn) mn=x,pos=*prev(it);
			}
			if(next(it)!=st[u].end()){
				int x=*next(it)-*it;
				if(x<mn) mn=x,pos=*it;
			}
		}
	}
	if(K<len[u]/mn+1){
		K=len[u]/mn+1;
		L=mn;
		P=pos-len[u]+1;
	}
	return ;
}

int main(){
	in(n);
	for(int i=1;i<=n;i++){
		char ch[3];
		scanf("%s",ch+1);
		c[i]=ch[1];
	}
	int las=1;
	for(int i=1;i<=n;i++) las=ins(c[i]-'a',las),st[las].insert(i);
	for(int i=2;i<=tot;i++) g[fa[i]].emplace_back(i);
	solve(1);
	printf("%d\n%d\n%d\n",K,L,P);

	return 0;
}
```
