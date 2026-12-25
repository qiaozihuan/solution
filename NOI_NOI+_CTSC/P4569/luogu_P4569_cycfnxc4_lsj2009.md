### Solution

对于这种字符串匹配的问题很自然地会想到先建一个 AC 自动机出来，考虑将 AC 自动机看成一个图，则我们每次在当前字符串末尾添加一个字符 $ch$，就相当于在这个图上行走，也就是一条边 $u\to trie_{u,ch}$；特别地，对于每个某个单词的结尾在完成匹配后需要回到根节点，也就是 $ed_p\to rt$，然后会对答案产生贡献，我们不妨额外开一个虚点 $t$，然后同样连边 $ed_p\to t$，也就是虚点 $t$ 保存了答案。

那么现在我们相当于建出了一张图，由于每个点恰有 $\alpha$ 条出边，且每个出边选择概率相等，所以每条边有一个权值 $\frac{1}{\alpha}$，则问题就变成了，给定一张图，求恰经过 $len$ 条边的路径上权值之积的和，矩阵快速幂即可。

考虑到该 AC 自动机节点数 $m\le 5\times 15=75$ 个节点，复杂度为 $\Theta(m^3\log{len})$。

### Code

```cpp
#include<bits/stdc++.h>
//#define int long long
#define ll long long
#define ull unsigned long long
#define ld long double
#define PII pair<int,int>
#define INF 0x3f3f3f3f
#define INFLL 0x3f3f3f3f3f3f3f3f
#define chkmax(a,b) a=max(a,b)
#define chkmin(a,b) a=min(a,b)
#define rep(k,l,r) for(int k=l;k<=r;++k)
#define per(k,r,l) for(int k=r;k>=l;--k)
#define cl(f,x) memset(f,x,sizeof(f))
using namespace std;
const int N=1e2+5,M=26;
int trie[N][M],fail[N],cnt,alpha,n,len;
bool ed[N];
struct matrix {
	ld c[N][N];
	matrix() {
		cl(c,0);
	}
	void init() {
		rep(i,0,cnt+1)
			c[i][i]=1;
	}
	matrix operator * (const matrix &tmp) const {
		matrix res;
		rep(i,0,cnt+1) {
			rep(j,0,cnt+1) {
				rep(k,0,cnt+1)
					res.c[i][j]+=c[i][k]*tmp.c[k][j];
			}
		}
		return res;
	}
}; matrix g;
matrix qpow(matrix a,int b) {
	matrix res,base=a; 
	res.init();
	while(b) {
		if(b&1)
			res=res*base;
		base=base*base; b>>=1;
	}
	return res;
}
void ins(char s[]) {
	int len=strlen(s+1),p=0;
	rep(i,1,len) {
		int ch=s[i]-'a';
		if(!trie[p][ch])
			trie[p][ch]=++cnt;
		p=trie[p][ch];
	}
	ed[p]=true;
}
void build() {
	queue<int> q;
	rep(i,0,alpha-1) {
		if(trie[0][i])
			q.push(trie[0][i]);
	}
	while(!q.empty()) {
		int u=q.front(); q.pop();
		rep(i,0,alpha-1) {
			if(trie[u][i]) {
				fail[trie[u][i]]=trie[fail[u]][i];
				q.push(trie[u][i]);
			} else
				trie[u][i]=trie[fail[u]][i];
		}
		ed[u]|=ed[fail[u]];
	}
}
char s[N];
void solve() {
	scanf("%d%d%d",&n,&len,&alpha);
	rep(i,1,n) {
		scanf("%s",s+1);
		ins(s);
	}
	build();
	ld p=1.0/alpha;
	g.c[cnt+1][cnt+1]=1.0;
	rep(u,0,cnt) {
		rep(i,0,alpha-1) {
			int v=trie[u][i];
			if(ed[v])
				g.c[u][0]+=p,g.c[u][cnt+1]+=p;
			else
				g.c[u][v]+=p;
		}
	}
	printf("%.9Lf\n",qpow(g,len).c[0][cnt+1]);
}
signed main() {
    int testcase=1;
    while(testcase--)
        solve();
    return 0;
}
```
