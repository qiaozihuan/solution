# Solution

一个很明显的 $O(n^4m)$ 做法：每次建立超级源点 $s$ 和超级汇点 $t$，保留原图中的所有边，$s$ 向所有起点连 $+ \infty$ 的边，$v$ 向 $t$ 连 $+ \infty$ 的边，跑最大流。能拿 $15$ 分欸。（其实感觉可以多拿一点，基本跑不满，但是没有去尝试）。

很容易想到转化为最小割问题。把 $\{1,2,3,\dots,n\}$ 划分为两个集合 $S$ 和 $T$，使得 $S$ 包含题目给的起点集合，$T$ 包含 $\{v\}$，并最小化 $\sum_{u \in S} \sum_{v \in T} w_{u,v}$。

以上都只需要有 CCF 的 $3$ 级水平就能看出来。

-------

进一步挖掘性质。容易发现，题目中“两两有连边”的性质并没有利用（事实上，这是一张竞赛图），也就是 $w_{u,v} + w_{v,u} = 1$。所以 $\sum_{u \in S} \sum_{v \in T} (w_{u,v} + w_{v,u})$ 是确定的。设 $c(S,T) = \sum_{u \in S} \sum_{v \in T} w_{u,v}$。所以我们知道 $c(S,T) + c(T,S) = |S||T|$。我们想最小化 $c(S,T)$，只需要最大化 $c(T,S)$。

但是这个问题还是没有发生实质性的转变。考虑还是不要把两个组合量分开，最小化 $c(S,T) - c(T,S)$。考虑把所有的边 $u \to v$ 按照 $[u \in S]$ 和 $[v \in T]$ 分成四组，并且考虑贡献：

- $00$，贡献为 $-1$。
- $01$，贡献为 $0$。
- $10$，贡献为 $0$。
- $11$，贡献为 $1$。

发现了什么？如果我认为这条边射向 $S$，贡献增加 $-1$；从 $S$ 射出，贡献增加 $1$，恰好负荷这些情况。因此，$c(S,T) - c(T,S) = \sum_{u \in S} (\deg_{\text{out},u} - \deg_{\text{in},u})$。

考虑到 $|S|$ 一定的时候，我们可以确定所有的 $u$。对于所有可能的 $|S|$ 取 $\min$ 即可。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3000+10;
int n,m,deg[MAXN],flg[MAXN];
pair<int,int> pr[MAXN];
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,n) {
		string S; cin>>S;
		ffor(j,1,n) if(S[j-1]=='1') deg[i]++,deg[j]--;	
	}
	ffor(i,1,n) pr[i]={deg[i],i};
	sort(pr+1,pr+n+1);
	ffor(i,1,m) {
		int t,cnt,id,val=0,ans=n*n,pos=1;
		cin>>t>>cnt,flg[t]=1;
		ffor(j,1,cnt) cin>>id,flg[id]=1,val+=deg[id];
		ffor(s,cnt,n-1) {
			if(s!=cnt) {
				while(flg[pr[pos].second]) pos++;
				val+=pr[pos].first,pos++;
			}
			ans=min(ans,(s*(n-s)+val)/2);
		}
		ffor(j,1,n) flg[j]=0;
		cout<<ans<<'\n';
	}
	return 0;
}
```
