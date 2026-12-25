### 前言：  
感觉好妙啊。  
### 思路：  
考虑当 $a$ 确定时，判断是否能构造一个排列 $p$，使其生成出 $a$（下文称一个能被生成的数组 $a$ 是“合法的”）。  

显然生成数组 $a$ 时如果是按 $a_1,a_2,a_3,\dots,a_n$ 这样的顺序填入是最好的，不难发现 $a$ 合法时，一定存在一个 $p$ 是按这样的顺序填充的。于是我们不考虑 $p$ 的内容，从左到右扫 $a$ 数组，$a$ 合法时，当且仅当对于每个位置 $i$，$x_{a_i} \le i$ 或 $\max_{j=1}^{i-1} a_j \ge y_{a_i}$。  

不妨大胆一点，直接定义 $dp_{i,j}$ 为填充到第 $i$ 个，$\max_{k=1}^{i} a_k=j$ 时的方案数，如果算重了另说。然后，你会惊人的发现：这个定义是不会算重的！为什么？因为如果 $\max_{j=1}^{i-1} a_j$ 确定的情况下，数字 $v$ 可以被填充在 $a_i$ 时，也一定可以被填充在 $a_{i+1},a_{i+2},\dots,a_{n}$。换个说法，设当 $\max_{k=1}^{i-1} a_k=j$ 时，可以被填充进 $a_i$ 的数集合为 $S_{i,j}$。则在 $S_{i,j}$ 中，定有 $i-1$ 个数在之前被填过。也就是说，实际上只有 $siz_{i,j}-i+1 \text{（}  siz_{i,j} \text{ 为 } S_{i,j} \text{ 的大小）}$ 种方案能填在 $a_i$。并且，如果 $v \in S_{i,j} \text{ 且 } v>j$，则 $v$ 一定在之前没有被填过，正确性显然。  

现在考虑如何转移。若填充 $a_i$ 后 $j$ 的值没有改变，则 $dp_{i,j}$ 要加上 $dp_{i-1,j} \times (\sum_{v=1}^{j}[x_v \le i \text{ 或 } j \ge y_v]-i+1)$。否则枚举 $v$，$dp_{i,v}$ 加上 $\sum_{j=1}^{v-1} (dp_{i-1,j}\times [x_v \le i \text{ 或 } j \ge y_v])$。实现时用滚动数组，前缀和，差分优化。时间复杂度 $O(n^2)$，空间复杂度 $O(n)$。  

### 代码：  
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
int T,n,dp[5005][2],pre[5005],ans,cha[5005];
struct Node{int x,y,ID;}node[5005];
inline bool cmp(Node A,Node B){return A.x<B.x;}
signed main(){
	cin>>T;while(T--){
		cin>>n;ans=0;
		memset(dp,0,sizeof(dp));
		for(int i=1;i<=n;i++) cin>>node[i].x;
		for(int i=1;i<=n;i++) cin>>node[i].y,node[i].ID=i;
		//sort(node+1,node+1+n,cmp);
		dp[0][0]=1;
		for(int i=1;i<=n;i++){
			int d=i&1,ld=(i-1)&1;
			pre[0]=dp[0][ld];
			for(int j=0;j<=n;j++){
				dp[j][d]=0;cha[j]=0;
				if(j>=1) pre[j]=(pre[j-1]+dp[j][ld])%mod;
			}
			for(int j=1;j<=n;j++){
				int gao=0;
				if(node[j].x<=i){
					gao=node[j].ID;
					dp[node[j].ID][d]=(dp[node[j].ID][d]+pre[node[j].ID-1])%mod;
				}
				else{
					gao=max(node[j].ID,node[j].y);
					if(node[j].y<node[j].ID){
						dp[node[j].ID][d]=(dp[node[j].ID][d]+pre[node[j].ID-1]-pre[node[j].y-1]+mod)%mod;
					}
				}
				cha[gao]++;
				
			}
			for(int j=1;j<=n;j++) cha[j]=cha[j-1]+cha[j];
			for(int j=0;j<=n;j++){
				dp[j][d]=(dp[j][d]+dp[j][ld]*(cha[j]-i+1))%mod;
				//cout<<dp[j][d]<<" "<<pre[j]<<"     ";
			}
			//cout<<"\n";
		}
		for(int i=0;i<=n;i++) ans=(ans+dp[i][n&1])%mod;
		cout<<ans<<"\n";
	}
}
```
