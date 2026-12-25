# 题意

给定 $n$ 个单词 $s_i$ 和 $m$ 个禁忌词语 $t_i$，求满足条件的长度为 $L$ 的字符串数量，使得它由单词连接而成且不包含任何一个禁忌词语。对 $10^9+7$ 取模。

$L\le 10^8$。

# 分析

可以发现题目分成两个部分：一部分是 $L\le100$，另一部分是 $L\le10^8$ 且单词长度最大为 $2$。

第一部分是经典的 AC 自动机上 dp。因为要保证禁忌词语不能被匹配，考虑将禁忌词语建成 AC 自动机。

接下来考虑如何 dp。设 $dp_{i,q}$ 表示当前匹配到第 $i$ 位且此时字符串在 AC 自动机上在 $q$ 状态。转移时枚举下一个单词接什么，将 $q$ 对此单词转移到状态 $q^\prime$。注意如果 $q$ 在转移过程中经过了 AC 自动机的匹配成功状态，那么这个单词是不能被接的。否则进行转移：

$$dp_{i+|s_j|,q^\prime}=dp_{i+|s_j|,q^\prime}+dp_{i,q}$$

表示从这个 dp 状态转移到下一个状态。初始时 $dp_{0,root}=1$，这里 $root$ 是 AC 自动机的根节点状态。答案显然是 $\sum dp_{L,q}$。

这样可以拿到 $60$ 分了，但是这个 dp 的时间复杂度是 $O(nL\cdot\sum|s_i|)$，肯定过不了 $L\le10^8$ 的点。

## 先试试再拿 20 分！

现在来尝试一下 $|s_i|=1$ 的点。

不妨设 AC 自动机的总状态数量为 $p$。考虑一个起始状态 $q$，其经过一个特定字符串的转移结果 $q^\prime$ 是一定的。也就是说可以在 dp 开始之前就求出每一个状态会对哪些状态造成贡献。

概括一下，就是我可以有一个方阵 $a_{q_1,q_2}$ 表示 $q_1$ 会对 $q_2$ 产生贡献。

这不是矩阵吗。

进一步，将每一次的 $dp$ 看做一个 $p$ 维的向量 $(dp_1,dp_2,\dots,dp_p)$，此时这个向量左乘这个矩阵的 $L$ 次幂即可得到最终的 $dp$ 向量。

## $|s_i|\le 2$ 怎么做？

这里注意到状态不只是一种情况了，因为跳长度为 $2$ 与长度为 $1$ 的字符串产生的贡献与对应的情况是不同的，而且此时还需要从上上次的状态上转移到这里。

那么开 $p\times p$ 的矩阵肯定不够用了。可以开 $2p\times2p$ 啊。

类似斐波那契数列的矩阵快速幂递推，构造转移矩阵 $M=\begin{bmatrix}A_{11}&A_{12}\\A_{21}&A_{22}\end{bmatrix}$，分别表示上一次或者上上次转移到这一次或者上一次的 dp 贡献情况，那么可以讨论：

- $A_{11}$ 显然全是 $0$，因为上一个状态转移到这一次的 dp 值已经求出了，无需也不可再求一遍。
- $A_{21}$ 显然为单位矩阵 $I$，因为这一部分的意义在于将上一次的贡献落下来。
- $A_{12},A_{22}$ 需要利用 AC 自动机来构造，方法很简单，只要 $q_1$ 能成功转移到 $q_2$ 就让 $a_{q_1,q_2}$ 加 $1$。

直接求出 $M$ 的 $L$ 次方即可。

一个小问题是构建 AC 自动机时要注意将所有 Fail 指向节点的 tag 全部收集上来否则会错。

# 代码

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<vector>
#include<algorithm>
#include<string>
#include<queue>
using namespace std;
#define ll long long
#define il inline
#define mod 1000000007
il ll read() {
	ll x=0,f=1;char c=getchar();
	while(c<'0'||c>'9') {if(c=='-') {f=-1;} c=getchar();}
	while(c>='0'&&c<='9') {x=(x<<3)+(x<<1)+(c^48);c=getchar();}
	return x*f;
}
struct node {
	int ch[26],fail;
	bool tag;
};
struct Matrix {
	int n,a[201][201];
	Matrix(){}
	Matrix(int _n) {
		n=_n;
		for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) a[i][j]=0;
	}
	void operator =(Matrix A) {
		n=A.n;
		for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) a[i][j]=A.a[i][j];
	}
};
node trie[405];
int n,m,L,root,tot;
string ss[55];
char s[105];
il void insert() {
	if(!root) root=++tot;
	int u=root,l=strlen(s+1);
	for(int i=1;i<=l;i++) {
		if(!trie[u].ch[s[i]-'a']) trie[u].ch[s[i]-'a']=++tot;
		u=trie[u].ch[s[i]-'a'];
	}
	trie[u].tag=1;
}
il void build() {
	queue<int> q;
	for(int i=0;i<26;i++) {
		if(trie[root].ch[i]) {
			q.push(trie[root].ch[i]);
			trie[trie[root].ch[i]].fail=root;
		}
		else trie[root].ch[i]=root;
	}
	while(!q.empty()) {
		int u=q.front();
		q.pop();
		for(int i=0;i<26;i++) {
			if(trie[u].ch[i]) {
				trie[trie[u].ch[i]].fail=trie[trie[u].fail].ch[i];
				q.push(trie[u].ch[i]);
			}
			else trie[u].ch[i]=trie[trie[u].fail].ch[i];
			trie[trie[u].ch[i]].tag|=trie[trie[trie[u].ch[i]].fail].tag;
		}
	}
}
Matrix dp,mov,I,Ans,Ans2;
bool vis[105][105];
ll dp_tmp[105][105];
Matrix operator +(Matrix A,Matrix B) {
	Ans2.n=A.n;
	for(int i=1;i<=A.n;i++) for(int j=1;j<=A.n;j++) Ans2.a[i][j]=(A.a[i][j]+B.a[i][j])%mod;
	return Ans2;
}
Matrix operator *(Matrix A,Matrix B) {
	Ans2.n=A.n;
	for(int i=1;i<=A.n;i++) {
		for(int j=1;j<=A.n;j++) {
			Ans2.a[i][j]=0;
			for(int k=1;k<=A.n;k++) Ans2.a[i][j]=(Ans2.a[i][j]+1ll*A.a[i][k]*B.a[k][j])%mod;
		}
	}
	return Ans2;
}
il Matrix qpow(Matrix A,int b) {
	Ans=I;
	while(b) {
		if(b&1) Ans=Ans*A;
		A=A*A;
		b>>=1;
	}
	return Ans;
}
int main() {
	n=read(),m=read(),L=read();
	for(int i=1,x=0,y=0;i<=n;i++) cin>>ss[i];
	for(int i=1;i<=m;i++) {
		scanf("%s",s+1);
		insert();
	}
	build();
	if(L<=100) {
		vis[0][1]=1,dp_tmp[0][1]=1;
		for(int i=0;i<L;i++) {
			for(int j=1;j<=tot;j++) {
				if(!vis[i][j]) continue;
				for(int k=1;k<=n;k++) {
					if(i+ss[k].length()>L) continue;
					int jj=j,ok=1;
					for(int id=0;id<ss[k].length();id++) {
						jj=trie[jj].ch[ss[k][id]-'a'];
						if(trie[jj].tag) ok=0;
					}
					if(!ok) continue;
					vis[i+ss[k].length()][jj]=1;
					dp_tmp[i+ss[k].length()][jj]=(dp_tmp[i+ss[k].length()][jj]+dp_tmp[i][j])%mod;
				}
			}
		}
		ll ans=0;
		for(int i=1;i<=tot;i++) ans=(ans+dp_tmp[L][i])%mod;
		printf("%lld\n",ans);
	}
	else {
		I.n=2*tot;
		for(int i=1;i<=2*tot;i++) I.a[i][i]=1;
		for(int i=1;i<=tot;i++) {
			for(int j=1;j<=n;j++) {
				int ii=i,ok=trie[i].tag^1;
				for(int k=0;k<ss[j].length();k++) {
					ii=trie[ii].ch[ss[j][k]-'a'];
					if(trie[ii].tag) ok=0;
				}
				if(!ok) continue;
				mov.a[tot*(2-ss[j].length())+i][ii+tot]=(mov.a[tot*(2-ss[j].length())+i][ii+tot]+1)%mod;
			}
		}
		mov.n=2*tot;
		for(int i=1;i<=tot;i++) mov.a[i+tot][i]=1;
		dp.n=2*tot;
		dp.a[1][tot+1]=1;
		dp=dp*qpow(mov,L);
		ll ans=0;
		for(int i=tot+1;i<=2*tot;i++) ans=(ans+dp.a[1][i])%mod;
		printf("%lld\n",ans);
	}
	return 0;
}

```
