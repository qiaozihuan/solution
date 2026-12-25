[题目传送门](https://www.luogu.com.cn/problem/P6176)
## 思路
~~曾经一致认为数据错了，因为 xyd 的代码过不去。~~

考虑一个问题——如何记录已知信息。容易发现可以将多边形转化为一个长度为 $2n$ 的序列，每个两个元素存一条边的长度和度数。已知的信息一定是该序列的一个子串，数量是 $O(n^2)$ 级的。设这个序列为 $s$，长度为 $m$。

考虑 dp，设 $dp_{l,r,p,0/1}$ 表示已知的信息为 $s_{l\cdots r}$，且在已知信息串的第 $p$ 个开始，最终停在了 $l$ 或者 $r$ 的最小距离。随之而来的，我们遇到一个问题——无法唯一出信息串。即可能存在 $i,j$ 使得 $s_{l_i\cdots r_i}=s_{l_j\cdots r_j}$，显然这是无法区分的。不妨假设 $l_i<l_j$，我们得到 $dp_{l_i,r_i}$，再将其他的 $dp_{l_j,r_j}$ 转移到 $dp_{l_i,r_i}$ 上面去。那么，$(l_i,r_i)$ 就是这些无法分辨串的“代表”。

考虑转移，不难发现决策方式只有 $2$ 种，即向左或向右走。对于每个 $(l,r)$ 的信息串，我们记录 $ll_{l,r},rr_{l,r}$ 表示向左或向右拓展一格可能到达的代表串。那么两种决策代价就是 $\max dp_{ll}$ 和 $\max dp_{rr}$。有转移 $dp_{l,r}=\min\{\max dp_{ll},\max dp_{rr}\}$。

答案计算，$\text{answer}=\displaystyle\max_i dp_{i,i,1,0/1}$。时间复杂度 $O(n^3)$。
## 代码
真的调的很辛苦，不要直接抄啊！
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=1e9+7,base=31;
const int inf=0x3f3f3f3f;
const int N=405;
int n,m,id[N],dis[N],prf[N],str[N],pos[N],fir[N][N],dp[N][N][N][2],ans;
vector <int> ll[N][N],rr[N][N];
struct node{int x,y;}a[N];
int flag(int x){return x>0?-1:-2;}
int pre(int x){return x==1?n:x-1;}
int nxt(int x){return x==n?1:x+1;}
int Dist(int i,int j,int k){return (a[j].x-a[i].x)*(a[k].y-a[i].y)-(a[j].y-a[i].y)*(a[k].x-a[i].x);}
int dist(int i,int j){return abs(a[i].x-a[j].x)+abs(a[i].y-a[j].y);}
signed main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d%d",&a[i].x,&a[i].y);
	for(int i=1;i<=n;i++){
		int p1=pre(i),p2=nxt(i);
		str[++m]=flag(Dist(i,p1,p2));
		str[++m]=dist(i,p2);
		id[i]=m-1,pos[m-1]=i;
		prf[i+1]+=str[m]; 
		prf[i]+=prf[i-1];
	}
	str[1]=str[++m]=0,id[n+1]=m,pos[m]=n+1,prf[n+1]+=prf[n];
	for(int i=1;i<=n;i++) dis[i]=min(prf[i],prf[n+1]-prf[i]);
	for(int len=1;len<=m;len++){
		for(int l=1;l+len-1<=m;l++){
			int r=l+len-1;
			for(int i=1;i<l;i++){
				if(str[r]!=str[i+len-1]) continue;
				if(fir[l][r-1]!=fir[i][i+len-2]) continue;
				fir[l][r]=i;break;
			}
			if(!fir[l][r]) fir[l][r]=l;
		}
	}
	for(int len=3;len<=m;len+=2){
		for(int l=1;l+len-1<=m;l+=2){
			int r=l+len-1;
			if(fir[l][r]!=l) continue;
			ll[pos[fir[l+2][r]]][pos[fir[l+2][r]+len-3]].push_back(pos[l]);
			rr[pos[fir[l][r-2]]][pos[fir[l][r-2]+len-3]].push_back(pos[r]);
		}
	}
	for(int len=n+1;len>=1;len--){
		for(int l=1;l+len-1<=n+1;l++){
			int r=l+len-1;
			if(fir[id[l]][id[r]]!=id[l]) continue;
			int now=prf[r]-prf[l];
			for(int s=1;s<=len;s++){
				for(int x=0;x<=1;x++){
					if(l==1||r==n+1){dp[l][r][s][x]=-dis[l+s-1];continue;}
					int lc=-inf,rc=-inf;
					for(int p:ll[l][r]) lc=max(lc,dp[p][p+len][s+1][0]+str[id[p]+1]);
					for(int p:rr[l][r]) rc=max(rc,dp[p-len][p][s][1]+str[id[p]-1]);
					if(x) lc+=now;
					else rc+=now;
					dp[l][r][s][x]=min(lc,rc);
					if(len==1) ans=max(ans,dp[l][r][s][x]);
				}
			}
		}
	}
	printf("%d",ans);
	return 0;
}
```
撒花！
