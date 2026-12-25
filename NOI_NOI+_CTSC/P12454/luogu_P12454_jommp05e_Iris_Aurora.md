> 给定 $n$ 个小写字母字符串 $s_1\sim s_n$。
>
> 你需要从每个字符串中选取一个**非空子串**，并将这些子串按顺序拼接起来，最终形成一个长度为 $K$ 的字符串，求字典序最小的可能字符串。
>
> $n\le K\le \sum|s_i|\le 4000$。

发现每次选一个子串很难刻画，考虑逐位加入字符，令 $f_{i,j,k}$ 表示选了 $i$ 个字符，最后一个字符在 $s_j$ 的第 $k$ 位是否可行。

我们枚举第 $i+1$ 位填入的字符 $c$，如果 $s_{j,k}=c$，且 $k\not=1$，那么 $f_{i,j,k-1}$ 转移到 $f_{i+1,j,k}$，若 $j\not=1$ 还可以有 $f_{i,j-1,k'}$ 转移到 $f_{i+1,j,k}$。

如果存在 $j,k$ 满足 $n-j\le K-(i+1)\land \sum_{l>j}|s_l|+(|s_j|-k)\ge K-(i+1)$（也就是后续每个子串非空以及字符数量足够），那么填 $c$ 就是可行的，找到最小的 $c$ 并继续填后续位，此时复杂度 $\mathcal{O}(K(\sum |s_i|)|\Sigma|)$，然后发现合法的 $c$ 有单调性，你二分一下可以做到 $\mathcal{O}(K(\sum |s_i|)\log |\Sigma|)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 4000 + 10;

int n,K;
char s[MAXN];
int len[MAXN];
int f[MAXN][MAXN],g[MAXN];

bool check(int p,char mid){
	g[0]=(p==1);
	FL(i,1,n){
		g[i]=0;
		FL(j,len[i-1]+1,len[i]) g[i]|=f[p-1][j];
	}
	FL(i,1,n){
		FL(j,len[i-1]+1,len[i]){
			f[p][j]=0;
			if(j!=len[i-1]+1&&s[j]<=mid) f[p][j]|=f[p-1][j-1];
			if(s[j]<=mid) f[p][j]|=g[i-1];
		}
	}
	FL(i,max(1,n-(K-p)),n)
		FL(j,len[i-1]+1,min(len[i],len[n]-(K-p)))
			if(f[p][j]) return 1;
	return 0;
}

int main(){
	freopen("join.in","r",stdin);
	freopen("join.out","w",stdout);
	scanf("%d%d",&n,&K);
	len[0]=0;
	FL(i,1,n)
		scanf("%s",s+len[i-1]+1),len[i]=strlen(s+1);
	FL(p,1,K){
		char l='a',r='z',c=-1;
		while(l<=r){
			char mid=(l+r)>>1;
			if(check(p,mid)) c=mid,r=mid-1;
			else l=mid+1;
		}
		assert(c!=-1);
		check(p,c),printf("%c",c);
	}
	puts("");
}
```
