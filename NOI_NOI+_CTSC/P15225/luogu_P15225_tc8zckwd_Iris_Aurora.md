>给定长度 $n$，要求统计长度恰好为 $n$ 的满足条件的字符串 $S$ 数量，对 $10^7$ 取模。
>
>给定可用字符集合 $\Sigma$，其中字符互不相同，以及一个由字符串 $R$ 给定的规则集合，规则之间用 $\mid$ 隔开，
>
>每条规则形如 $A>B$，即对于 $S$ 中每次出现的连续子串 $A$，都必须存在一个位置在它后面的连续子串 $B$。
>
>$1\le K\le 500,3\le |R|\le 60$。

发现 $|R|\le 60$，发现一条规则最短长度为 $3$，还需要分隔符，所以最多只有 $15$ 条规则，考虑状压。

发现在 $A$ 之后存在 $B$ 处理起来很麻烦，所以考虑反着扫，每次出现 $\mathrm{rev}(A)$ 的时候，必须已经出现了 $\mathrm{rev}(B)$。

于是我们在 AC 自动机上跑，令 $E_{1/2,p}$ 表示以这个点结尾匹配到了哪些 $\mathrm{rev}(A)/\mathrm{rev}(B)$，注意还要和 $fail_p$ 取并因为 $fail_p$ 代表的字符串是 $p$ 代表的串的后缀。

于是设计 dp 状态，令 $f_{S,p}$ 表示已经出现过的 $\mathrm{rev}(B)$ 的集合为 $S$，现在走到 AC 自动机的 $p$ 节点上。

考虑填入字符 $c$，状态转移到 $p'=nxt_{p,c}$，如果此时 $E_{1,p'}\not\sube (S\cup E_{2,p'})$，那么是不合法的，否则转移。

然后可以优化 $p,c$ 的枚举，我们只需要枚举在限制中出现过的 $c$，其余 $cnt$ 种字符只会直接回到根节点 $0$，直接乘然后转移到 $f_{S,0}$ 就行了，然后对于 $p$，我们只保留根节点和原始 Trie 上有儿子的 $p$，如果转移到了没有儿子的节点 $p'$，那么跳 $fail$ 找到她第一个有儿子的祖先继续转移也是等价的，这个跳到的祖先可以预处理。

时间复杂度 $\mathcal{O}(|R|\cdot|\Sigma|+2^m\cdot |R|)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 60 + 5;
const int MR = (1<<15) + 10;
const int mod = 1e7;

int n,m=0,U,K,cnt,len,ans=0;
char t[MAXN],s[MAXN];
unordered_map<char,int>cid;
int Tr[MAXN][MAXN],fail[MAXN],ps[MAXN],tot=0;
int E1[MAXN],E2[MAXN];
int f[MR][MAXN],g[MR][MAXN];
vector<int>V,P;
bool us[MAXN];

int Ins(int l,int r){
	int p=0;
	FR(i,r,l){
		int c=cid[s[i]];
		V.push_back(c);
		if(!Tr[p][c]) Tr[p][c]=++tot;
		p=Tr[p][c];
	}
	return p;
}

void Get_fail(){
	queue<int>q;
	FL(c,1,K)
		if(Tr[0][c]) q.push(Tr[0][c]);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		E1[u]|=E1[fail[u]],E2[u]|=E2[fail[u]];
		FL(c,1,K){
			if(Tr[u][c]) q.push(Tr[u][c]),fail[Tr[u][c]]=Tr[fail[u]][c];
			else Tr[u][c]=Tr[fail[u]][c];
		}
	}
}

int main(){
	scanf("%d%s%s",&n,t+1,s+1),K=strlen(t+1),len=strlen(s+1);
	FL(i,1,K) cid[t[i]]=i;
	FL(l,1,len){
		int r=l;
		while(r+1<=len&&s[r+1]!='|') r++;
		int k=0;
		FL(i,l,r)
			if(s[i]=='>'){
				k=i;break;
			}
		m++,E1[Ins(l,k-1)]|=(1<<m-1),E2[Ins(k+1,r)]|=(1<<m-1);
		l=r+1;
	}
	sort(V.begin(),V.end());
	V.erase(unique(V.begin(),V.end()),V.end());
	cnt=K-(int)V.size();
	us[0]=1,P.push_back(0);
	FL(p,1,tot){
		bool fg=0;
		FL(c,1,K) fg|=Tr[p][c];
		if(fg) us[p]=1,P.push_back(p);
	}
	Get_fail();
	FL(p,1,tot){
		ps[p]=p;
		while(!us[ps[p]]) ps[p]=fail[ps[p]];
	}
	U=(1<<m)-1;
	f[0][0]=1;
	FL(tm,1,n){
		FL(S,0,U){
			for(int p:P){
				if(!f[S][p]) continue;
				for(int c:V){
					int i=Tr[p][c];
					if(((S|E2[i])&E1[i])!=E1[i]) continue;
					g[(S|E2[i])][ps[i]]=(g[(S|E2[i])][ps[i]]+f[S][p])%mod;
				}
				g[S][0]=(g[S][0]+1ll*f[S][p]*cnt%mod)%mod;
			}
		}
		FL(S,0,U) for(int p:P) f[S][p]=g[S][p],g[S][p]=0;
	}
	FL(S,0,U) for(int p:P) ans=(ans+f[S][p])%mod;
	printf("%d\n",ans);
}
```
