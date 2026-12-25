这个题应该是 dp of dp 板子题吧。

先回顾经典的 LCS 问题。设计 $f_{i,j}$ 表示 $S$ 截取了前 $i$ 位，$T$ 截取了前 $j$ 位时的 LCS 长度。

+ 从 $f_{i,j}$ 直接推到 $f_{i+1,j}$ 和 $f_{i,j+1}$。
+ 如果 $i+1$ 可以与 $j+1$ 匹配，则 $f_{i+1,j+1}=\max(f_{i+1,j+1},f_{i,j}+1)$。

考虑 dp of dp。设 $F_{i,S}$ 表示对于一个目前推到的 $i$，$S=f_i$ 时的方案数。

考虑显然 $f_{i,j} \in \{ f_{i,j-1},f_{i,j-1}+1\}$ 所以 $f$ 可以被压成一个二进制数。

转移时枚举这一位取什么和上一位的状压掩码。时间复杂度 $O(nm|\Sigma|2^n)$ 足以通过。

```cpp
#include <bits/stdc++.h>
using namespace std;

int n,m,p[17],q[17];
char s[17];
int dp[1007][1<<15],ans[17];
int pre[1<<15][4];
const int mod=1e9+7;
void Add(int &x,int y){
	x+=y;
	if(x>=mod) x-=mod;
}
int DP(int s0,char c){
    if(pre[s0][c-'a']!=-1) return pre[s0][c-'a'];
	for(int i=1;i<=n;i++) p[i]=p[i-1]+((s0>>(i-1))&1);
	for(int i=1;i<=n;i++){
		q[i]=max(p[i],q[i-1]);
		q[i]=max(q[i],p[i-1]+(c==s[i]));
	}
	int s1=0;
	for(int i=1;i<=n;i++){
		if(q[i]-q[i-1]>0) s1|=(1<<(i-1));
	}
	pre[s0][c-'a']=s1;
	return s1;
}
 void Subt(){
	scanf("%s%d",s+1,&m);
	n=strlen(s+1);
	for(int i=1;i<=n;i++){
		if(s[i]=='A') s[i]='a';
		if(s[i]=='C') s[i]='b';
		if(s[i]=='G') s[i]='c';
		if(s[i]=='T') s[i]='d';
	}
	dp[0][0]=1;
	for(int j=0;j<(1<<n);j++) for(int k=0;k<4;k++) pre[j][k]=-1;
	for(int i=0;i<m;i++){
		for(int j=0;j<(1<<n);j++) dp[i+1][j]=0;
		for(char c='a';c<='d';c++){
			for(int j=0;j<(1<<n);j++){
				Add(dp[i+1][DP(j,c)],dp[i][j]);
			}
		}
	}
	for(int i=0;i<=n;i++) ans[i]=0;
	for(int j=0;j<(1<<n);j++){
		//printf("%d %d\n",j,dp[m][j]);
		int w=0;
		for(int i=1;i<=n;i++) w+=((j>>(i-1))&1);
		Add(ans[w],dp[m][j]);
	}
	for(int i=0;i<=n;i++) printf("%d\n",ans[i]);
	return;
}
signed main(){
	int T=1;
	scanf("%d",&T);
	while(T--) Subt();
}
```

附三倍经验。

1. https://www.luogu.com.cn/problem/P10614

2. https://www.luogu.com.cn/problem/AT_abc391_g

3. https://www.luogu.com.cn/problem/P4590
