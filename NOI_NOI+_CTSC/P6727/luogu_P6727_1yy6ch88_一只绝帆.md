尝试用 AC 自动机。

AC 自动机肯定是要把原问题变成简单的匹配问题。

我们发现询问形如 `前缀*后缀`，那我们把他前后换一下，变成 `后缀*前缀`，再把原串变成 `原串*原串`，对询问建立 ACAM，即可用普通字符串匹配来做。

但是发现 `a*a` 会把 `a` 匹配上，所以需要对匹配串长度进行限制。

需要对 $\text{Fail}$ 树上那些长度小于原串（$len\leq \frac{|s|-1}{2}$）的进行权值 +1。

所以我们不断跳 $\text{Fail}$，直到长度符合要求，然后对这些符合要求的点到根的链的并 +1 即可。

求到根的链的并可以按 $\text{Fail}$ 上的 dfs 序排序然后树上前缀和。

有没有更简单一点的做法？

其实不需要到根的链的并，直接加就好，因为本题每个串里都有一个只出现一次的特殊字符，从而不会有一个串包含多次另一个串的情况，也就不需要并起来。

所以不断跳 $\text{Fail}$ 直到符合要求，然后直接对这个点权值 `+1`，最后做树上前缀和即可。

Code：
```cpp
#include<bits/stdc++.h>
#define gc getchar
#define UF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define G(i,x) for(int i=start[x];i;i=Next[i])
#define id(c) (c=='*'?26:(c-'a'))
using namespace std;
int read() {
	int s=0,w=0;char c=gc();
	while(c<'0'||c>'9') w|=c=='-',c=gc();
	while(c>='0'&&c<='9') s=s*10+(c^48),c=gc();
	return w?-s:s;
}
bool is(char c) {return c=='*'||c>='a'&&c<='z';} 
void instr(string &s) {
	s.clear();char c=gc();while(!is(c)) c=gc();
	while(is(c)) s+=c,c=gc();
} const int N=3e6+5,M=1e5+5;string s[N],t,t1,t2;int ans[M],n,Q,nxt[N][27],cnt,bfn[N],bfx[N],tot,fa[N],sum[N],len[N],snt,id[M];
vector<int> qu[N];
void buildf() {
	queue<int,list<int>> q;
	F(i,0,26) if(nxt[0][i]) q.push(nxt[0][i]);
	while(!q.empty()) {
		int x=q.front();q.pop();bfx[++tot]=x;
		F(i,0,26) {
			int &id=nxt[x][i],&idf=nxt[fa[x]][i];
			if(id) fa[id]=idf,q.push(id);
			else id=idf;
		}
	}
}
void q(string &s) {
	int now=0,l=s.size();for(char c:s) {
		now=nxt[now][id(c)];
		while(len[now]-1>l/2) now=fa[now];
		sum[now]++; 
	}
}
int main() {
	n=read();Q=read();
	F(i,1,n) instr(s[i]),s[i]=s[i]+'*'+s[i];
	F(i,1,Q) {
		instr(t);t1.clear();t2.clear();
		int now=0,fl=0;for(char c:t) {
			if(c=='*') {fl=1;continue;}
			fl?t1+=c:t2+=c; 
		} t=t1+'*'+t2;for(char c:t) {
			if(!nxt[now][id(c)]) nxt[now][id(c)]=++snt,len[nxt[now][id(c)]]=len[now]+1;
			now=nxt[now][id(c)];
		} id[i]=now;
	} buildf();F(i,1,n) q(s[i]);
	UF(i,tot,1) sum[fa[bfx[i]]]+=sum[bfx[i]];
	F(i,1,Q) printf("%d\n",sum[id[i]]);
	return 0;
}
```
