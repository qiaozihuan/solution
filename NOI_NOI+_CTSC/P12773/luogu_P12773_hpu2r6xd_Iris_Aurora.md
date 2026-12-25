> 给定 $S,T$，$|S|=n,|T|=m$。
>
> 求 $S,T$ 的一个公共子序列 $W$，
>
> 使得不存在 $W'$ 满足 $|W'|>|W|$，$W'$ 是 $S,T$ 的公共子序列且 $W$ 是 $W'$ 的子序列。
>
> $S,T$ 的字符集 $\Sigma=\{A,T,C,G\}$。
>
> $n,m\le 10^6$。

我们令 $W=w_1w_2\cdots w_k$，我们要求 $W$ 的每一个间隙里，都不存在一个字符可以同时插入原串的对应位置。

直接贪心匹配显然是不对的，eg：
$$
S=ACA,T=CA
$$
贪心会选择 $W=A$，但是可以选择将 $C$ 插在 $A$ 前面形成 $W'=CA$。

考虑将最后的答案串从某个空隙分为前缀和后缀 $W=P+Q$。

若想在中间插入字符 $c$，那么需要在两个字符串中都找到 $P+c+Q$。

那么我们希望前缀 $P$ 的匹配尽量靠左，后缀 $Q$ 的匹配尽量靠右。

我们预处理 $nxt_{1,p,c}/nxt_{2,p,c}$ 表示 $S/T$ 的 $>p$ 的位置中第一个 $=c$ 的位置，来处理前缀匹配，然后从后往前确定答案，假设当前确定的答案后缀最右的匹配在 $S[mx_1+1,n],T[mx_2+1,m]$ 区间。

我们维护一个栈，维护两个串匹配到的位置 $(p_1,p_2)$，显然 $S_{p_1}=T_{p_2}$，

若当前栈顶后面还能加字符 $c$（即 $nxt_{1,p_1,c}\le mx_1,nxt_{2,p_2,c}\le mx_2$，显然这是最靠左的匹配），那就把 $(nxt_{1,p_1,c},nxt_{2,p_2,c})$ 加入栈中，继续拓展。

当无法拓展时，把栈顶的 $(p_1,p_2)$ 代表的字符 $c$ 拿出来加入答案后缀前，弹栈，让 $mx_1,mx_2$ 往前找最大的 $S_{p_1'}=c,T_{p_2'}=c$，然后 $mx_1\to p_1'-1,mx_2\to p_2'-1$，然后继续拓展栈。

（此时显然 $S[p_1+1,mx_1-1],T[p_2+1,mx_2-1]$ 中无法加入任意新字符（否则栈可以继续拓展），然后把 $c$ 加入答案，把 $c$ 匹配到尽量靠右的位置，栈中未弹出的栈顶 $(q_1,q_2)(q_1<p_1,q_2<p_2)$一定也满足新的 $mx_1,mx_2$ 的限制，因为新的 $mx_1,mx_2$ 一定满足 $p_1\le mx_1,p_2\le mx_2$）。

时间复杂度 $\mathcal{O}(n+m)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 1e6 + 10;

int n,m,top=0;
char s[MAXN],t[MAXN];
int nxt1[MAXN][4],nxt2[MAXN][4];
PII st[MAXN];
string ans;

int Get(char c){
	if(c=='A') return 0;
	if(c=='C') return 1;
	if(c=='G') return 2;
	if(c=='T') return 3;
	return -1;
}

int main(){
	freopen("nonchalance.in","r",stdin);
	freopen("nonchalance.out","w",stdout);
	scanf("%s%s",s+1,t+1),n=strlen(s+1),m=strlen(t+1);
	FL(c,0,3) nxt1[n][c]=n+1;
	FR(i,n-1,0){
		FL(c,0,3) nxt1[i][c]=nxt1[i+1][c];
		nxt1[i][Get(s[i+1])]=i+1;
	}
	FL(c,0,3) nxt2[m][c]=m+1;
	FR(i,m-1,0){
		FL(c,0,3) nxt2[i][c]=nxt2[i+1][c];
		nxt2[i][Get(t[i+1])]=i+1;
	}
	int mx1=n,mx2=m;
	st[++top]={0,0};
	while(1){
		bool fg=0;
		FL(c,0,3){
			int p1=nxt1[st[top].first][c],p2=nxt2[st[top].second][c];
			if(p1>mx1||p2>mx2) continue;
			fg=1,st[++top]={p1,p2};
			break;
		}
		if(!fg){
			if(top==1) break;
			ans+=s[st[top].first];
			while(s[mx1]!=s[st[top].first]) mx1--;
			while(t[mx2]!=t[st[top].second]) mx2--;
			mx1--,mx2--,top--;
		}
	}
	reverse(ans.begin(),ans.end());
	cout<<ans<<'\n';
}
```
