# Solution

一道简单题。

显然两边同时取对数。（我见过若干到道对数的题目，但是实际上做法的精度误差相当大，但是这是无奈之举。），转化为 $0/1$ 分数规划问题。

二分答案的时候，每个串的权值变成了 $val_s - \Delta$。很容易想到建立出每个串的 $\rm AC$ 自动机，在 $\rm AC$ 自动机上 $\rm DP$ 即可。

不过有一个小问题：实际上一个串都不出现，会得到 $0$。所以在 $\rm DP$ 的过程中，我们或者记录是否一个串都没有出现，或者选择一个极小量 $\epsilon$ 进行比较。

复杂度 $O(s \Sigma \log V)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1600+10;
int n,m,v[MAXN],tot,cnt[MAXN],tr[MAXN][10],fail[MAXN];
double lgv[MAXN],sum[MAXN];
string T,S[MAXN];
void insert(string S,double v) {
	int u=0;
	for(auto ch:S) {
		if(!tr[u][ch-'0']) tr[u][ch-'0']=++tot;
		u=tr[u][ch-'0'];	
	}
	return sum[u]+=v,cnt[u]++,void();
}
void build(void) {
	queue<int> q;
	ffor(i,0,9) if(tr[0][i]) q.push(tr[0][i]);
	while(!q.empty()) {
		int u=q.front(); q.pop();
		sum[u]+=sum[fail[u]],cnt[u]+=cnt[fail[u]];
		ffor(i,0,9) if(tr[u][i]) fail[tr[u][i]]=tr[fail[u]][i],q.push(tr[u][i]);
		else tr[u][i]=tr[fail[u]][i];
	}
	return ;
}
double dp[MAXN][2][MAXN];
short frm[MAXN][2][MAXN],opt[MAXN][2][MAXN];
bool psl[MAXN][2][MAXN];
int solve(double del) {
	ffor(i,0,n) ffor(j,0,tot) dp[i][0][j]=dp[i][1][j]=-1000000000000;	
	dp[0][0][0]=0;
	ffor(i,1,n) {
		ffor(lst,0,tot) ffor(ppp,0,1) {
			if(dp[i-1][ppp][lst]+10000000000<0) continue ;
			ffor(op,0,9) {
				if(T[i]!='.'&&op!=T[i]-'0') continue ;
				int to=tr[lst][op],tp=ppp;
				double getval=sum[to]-del*cnt[to];
				if(cnt[to]) tp=1;
				if(dp[i-1][ppp][lst]+getval>dp[i][tp][to]) dp[i][tp][to]=dp[i-1][ppp][lst]+getval,frm[i][tp][to]=lst,opt[i][tp][to]=op,psl[i][tp][to]=ppp;
			}
		}
	}
	return *max_element(dp[n][1],dp[n][1]+tot+1)>=-1e-10;
}	
double bfind(double l,double r) {
	while(r-l>=1e-10) {
		double mid=(l+r)/2.0;
		if(solve(mid)) l=mid;
		else r=mid;
	}
	return l;
}
void output(int dep,int st,int ooo) {
	if(dep==0) return ;
	output(dep-1,frm[dep][ooo][st],psl[dep][ooo][st]);
	cout<<opt[dep][ooo][st];	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>T,T="&"+T;
	ffor(i,1,m) cin>>S[i]>>v[i],lgv[i]=log2((double)1.0*v[i]),insert(S[i],lgv[i]);
	build();
	double res=bfind(0,log2(1000000000.00));
	solve(res);
	double maxval=*max_element(dp[n][1],dp[n][1]+tot+1);
	ffor(i,0,tot) if(abs(dp[n][1][i]-maxval)<=1e-10) {
		output(n,i,1);
		return 0;	
	}
	return 0;
}
```

常数好像有点大。
