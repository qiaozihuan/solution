为方便讨论，本文将 $t\neq 0$ 的卡牌称作 $T$ 卡牌，将 $t=0$ 的卡牌按 $c$ 称作 $C_0$，$C_1$
 和 $C_2$ 卡牌。

对于 $T$ 卡牌肯定是能打就打，因为这样回合数一定不会减少，且卡牌和得分收益一定非负。

对于 $C_0$ 卡牌，因为不产生得分外的贡献，所以这些卡牌放在最后打出一定不劣。

对于 $C_1$ 卡牌，确定一个可行的操作序列后，将这些卡牌按下标从小到大重新排列位置后可行性和答案都不会发生变化，因为标号大的在前面可以打，换到后面就一定还可以打。$C_2$ 卡牌具有相同的性质，这启发我们这两种卡牌可以分别按下标从小到大考虑是否打出。

根据以上性质，我们令 $dp_{i,j,k,u,v}$ 表示现在前 $i$ 张卡牌可以使用，剩余 $j$ 个回合，已经打完了前 $k$ 张 $T$ 卡牌，未打出 $C_0$ 卡牌，已经确定前 $u-1$ 张 $C_1$ 卡牌的打出状态，已经确定前 $v-1$ 张 $C_2$ 卡牌的打出状态的最优答案，因为能打 $T$ 卡牌一定会打，所以 $k$ 这一维实际上可以通过预处理这些卡牌的贡献去掉，但是为了方便实现我还是放进了状态里。

令 $pt_i$，$p1_i$，$p2_i$，分别表示第 $i$ 张 $T$ 卡牌的下标，第 $i$ 张 $C_1$ 卡牌的下标，第 $i$ 张 $C_2$ 卡牌的下标。

当 $pt_k\leq i$ 时有转移：$dp_{i,j,k,u,v}+s_{pt_k}\to dp_{i+c_{pt_k},j+t_{pt_k}-1,k+1,u,v}$。

$p1_u\leq i$ 且选取第 $u$ 张 $C_1$ 卡牌和 $p2_v\leq i$ 且选取第 $v$ 张 $C_2$ 卡牌的转移类似。

不选取第 $u$ 张 $C_1$ 卡牌时有转移：$dp_{i,j,k,u,v}\to dp_{i,j,k,u+1,v}$。不选取第 $v$ 张 $C_2$ 卡牌时的转移类似。

统计答案枚举所有的可行 DP 状态，答案即为 $dp_{i,j,k,u,v}$ 加上前 $i$ 张卡牌里 $s$ 最大的 $j$ 张 $C_0$ 卡牌的和的最大值，直接转移时间复杂度 $O(T(N+M)^5)$ 理论上会爆，不过因为自带一个小于 $\frac{1}{27}$ 的常数，卡卡就过了，将 $T$ 卡牌的贡献预处理掉可以做到 $O(T(N+M)^4)$，不过我懒得写了。空间复杂度为 $O((N+M)^5)$ 也会爆，不过因为每次转移卡牌数至多加 $2$，所以 $i$ 可以滚动数组滚掉。

值得注意的是当 $i=n+m$ 时因为 $i$ 不会增加，且 $T$ 卡牌和 $C$ 卡牌一个会增加回合，一个会减少回合，所以这个时候要先处理掉所有的 $T$ 卡牌，再处理 $C$ 卡牌，需要单独处理。

::::info[时间复杂度 $O(T(N+M)^5)$，空间复杂度 $O((N+M)^4)$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=85,INF=0x3f3f3f3f;
#define chkmax(x,y) (x)=max((x),(y))
vector<int> vt,now,vc[3];
int n,m,ans,pos,sz[3],c[N],s[N],t[N],sum[N],dp[3][N][N][N][N];
void solveed(int i=n+m){
	while(vc[0][pos]<=i)  now.push_back(vc[0][pos++]);
	sort(now.begin(),now.end(),[&](int x,int y){return s[x]>s[y];});
	for(int j=1;j<=now.size();j++)  sum[j]=sum[j-1]+s[now[j-1]];
	for(int j=0;j<=n+m;j++)  for(int k=0;k<vt.size();k++)
	for(int u=0;u<sz[1];u++)  for(int v=0,tmp;v<sz[2];v++){
		chkmax(ans,(tmp=dp[0][j][k][u][v])+sum[min(j,(int)now.size())]);
		if(tmp<0||j==0)  continue;
		if(vt[k]<=i){
			int ni=min(i+c[vt[k]],n+m)-i,nj=min(j+t[vt[k]]-1,n+m);
			chkmax(dp[ni][nj][k+1][u][v],tmp+s[vt[k]]);
			continue;
		}
	}
	for(int j=n+m;j>=0;j--)  for(int k=0;k<vt.size();k++)
	for(int u=0;u<sz[1];u++)  for(int v=0,tmp;v<sz[2];v++){
		chkmax(ans,(tmp=dp[0][j][k][u][v])+sum[min(j,(int)now.size())]);
		if(tmp<0||j==0)  continue;
		if(vc[1][u]<=i){
			chkmax(dp[0][j][k][u+1][v],tmp);
			chkmax(dp[min(i+1,n+m)-i][j-1][k][u+1][v],tmp+s[vc[1][u]]);
		}
		if(vc[2][v]<=i){
			chkmax(dp[0][j][k][u][v+1],tmp);
			chkmax(dp[min(i+2,n+m)-i][j-1][k][u][v+1],tmp+s[vc[2][v]]);
		}
	}
}
void solve(){
	cin>>n,vt.clear(),vc[0].clear(),vc[1].clear(),vc[2].clear();
	for(int i=1;i<=n;i++)
		cin>>c[i]>>s[i]>>t[i],t[i]?vt.push_back(i):vc[c[i]].push_back(i);
	cin>>m;
	for(int i=n+1;i<=n+m;i++)
		cin>>c[i]>>s[i]>>t[i],t[i]?vt.push_back(i):vc[c[i]].push_back(i);
	vt.push_back(n+m+1),dp[0][1][0][0][0]=0;
	for(int i=0;i<3;i++)  vc[i].push_back(n+m+1),sz[i]=vc[i].size();
	for(int i=n;i<n+m;i++){
		while(vc[0][pos]<=i)  now.push_back(vc[0][pos++]);
		sort(now.begin(),now.end(),[&](int x,int y){return s[x]>s[y];});
		for(int j=1;j<=now.size();j++)  sum[j]=sum[j-1]+s[now[j-1]];
		for(int j=0;j<=n+m;j++)  for(int k=0;k<vt.size();k++)
		for(int u=0;u<sz[1];u++)  for(int v=0,tmp;v<sz[2];v++){
			chkmax(ans,(tmp=dp[0][j][k][u][v])+sum[min(j,(int)now.size())]);
			if(tmp<0||j==0)  continue;
			if(vt[k]<=i){
				int ni=min(i+c[vt[k]],n+m)-i,nj=min(j+t[vt[k]]-1,n+m);
				chkmax(dp[ni][nj][k+1][u][v],tmp+s[vt[k]]);
				continue;
			}
			if(vc[1][u]<=i){
				chkmax(dp[0][j][k][u+1][v],tmp);
				chkmax(dp[min(i+1,n+m)-i][j-1][k][u+1][v],tmp+s[vc[1][u]]);
			}
			if(vc[2][v]<=i){
				chkmax(dp[0][j][k][u][v+1],tmp);
				chkmax(dp[min(i+2,n+m)-i][j-1][k][u][v+1],tmp+s[vc[2][v]]);
			}
		}
		for(int j=0;j<=n+m;j++)  for(int k=0;k<vt.size();k++)
		for(int u=0;u<sz[1];u++)  for(int v=0,tmp;v<sz[2];v++){
			dp[0][j][k][u][v]=dp[1][j][k][u][v];
			dp[1][j][k][u][v]=dp[2][j][k][u][v],dp[2][j][k][u][v]=-INF;
		}
	}
	solveed(),cout<<ans<<"\n",ans=pos=0,now.clear();
	for(int j=0;j<=n+m;j++)  for(int k=0;k<vt.size();k++)
	for(int u=0;u<sz[1];u++)  for(int v=0,tmp;v<sz[2];v++)
		dp[0][j][k][u][v]=dp[1][j][k][u][v]=-INF;
}
int main(){
	ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
	memset(dp,-0x3f,sizeof dp);
	int t;cin>>t;for(int i=1;i<=t;i++)  cout<<"Case #"<<i<<": ",solve();
}
```
::::
