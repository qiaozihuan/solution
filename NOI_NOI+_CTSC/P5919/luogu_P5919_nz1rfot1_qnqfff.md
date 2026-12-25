### 思路

容易发现一个排列的 ```order``` 等于置换环大小的 $\operatorname{lcm}$，所以相当于把 $n$ 分成若干个正整数使得他们的的 $\operatorname{lcm}$ 最大，首先质数很优，所以考虑拆成很多 $p^k$ 一定最优，不足可以拆若干个 $1$，于是设 $dp_{i,j}$ 表示考虑到第 $i$ 个质数，和为 $j$ 的最大 $\operatorname{lcm}$，但是你发现无法比较大小，$\ln$ 一下就行了，因为要构造方案，于是还要记录一下最优决策中当前质数选了多少个，但是还有个问题，空间暴了，猜测用到的最大质数不大，打个表发现最多用到第 $70$ 个质数，然后就做完了。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int T,n,flg[10010],pr[10010],cnt,pre[1310][10010];double dp[75][10010];
void P(){
	for(int i=2;i<=1e4;i++){if(!flg[i]) pr[++cnt]=i;for(int j=1;j<=cnt&&i*pr[j]<=1e4;j++){flg[i*pr[j]]=1;if(!(i%pr[j])) break;}}
	for(int i=1;i<=70;i++) for(int j=0;j<=1e4;j++){
		if(dp[i-1][j]>dp[i][j]) dp[i][j]=dp[i-1][j],pre[i][j]=0;
		for(int k=pr[i],l=1;j+k<=1e4;k*=pr[i],l++) if(dp[i-1][j]+1.*log(pr[i])*l>dp[i][j+k]) dp[i][j+k]=dp[i-1][j]+1.*log(pr[i])*l,pre[i][j+k]=l;
	}
}
void solve(){
	n=read();vector<int>use;for(int i=70;i;i--) if(pre[i][n]){int mul=1;for(int j=1;j<=pre[i][n];j++) mul*=pr[i];use.push_back(mul);n-=mul;}while(n) use.push_back(1),n--;
	sort(use.begin(),use.end());int now=0;for(auto i:use){for(int j=now+2;j<=now+i;j++) cout<<j<<' ';cout<<now+1<<' ';now+=i;}cout<<'\n';
}
signed main(){
	P();cout<<pr[70];T=read();while(T--) solve();
	return 0;
}
```
