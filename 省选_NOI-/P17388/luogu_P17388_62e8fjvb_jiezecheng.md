# 题意简述

给定一个 $r\times c$ 的方格，其中每个格子有 $0,1,2$ 三种数，我们要在其中放服务器。

- $0$ 代表这个格子不能放服务器；
- $1$ 代表这个格子可以放也可以不放服务器；
- $2$ 代表这个格子一定要放服务器。

特别的，**所有的服务器一定不能相邻**。

求最多能放多少个服务器和放最多个服务器的方案数。

其中 $r\times c \le 400$。

# 思路简述

由于 $r\times c \le 400$，可知 $\min (r,c) \le 20$，那我们先转过来，让 $r$ 变成更小的那个，则 $r\le 20$。

对于 $20$ 以内的数据，一般是 $O(n2^n)$ 或 $O(n^22^n)$ 的，不难联想到状压 dp（况且这道题和互不侵犯有点像）。

由于我们放一个服务器只和其上下左右的格子有关，我们可以使用**轮廓线 dp**，具体来说，设计 $dp[i][j][s]$ 表示第 $i$ 行第 $j$ 列的状态，其中 $s$ 记录如下**蓝色格子**有没有放服务器。

![](https://cdn.luogu.com.cn/upload/image_hosting/apixysuz.webp)

也就是 $(i,1),(i,2),\dots (i,j-1),(i-1,j),(i-1,j+1)\dots (i-1,r)$ 格子有没有放服务器。

现在同行的转移就比较明显了：

定义 $\text{up,lft}$ 为 $(i-1,j),(i,j-1)$ 有没有服务器。

则当 $a_{i,j} \neq 2$ 时，不填入，将 $s$ 第 $j$ 位置为 $0$，向 $(i,j+1)$ 转移（特别的，当 $j=r$，向 $(i+1,1)$ 转移）。

则当 $a_{i,j} \neq 0$ 且 $\text{up}=0,\text{lft}=0$ 时，填入，将 $s$ 第 $j$ 位置为 $1$，向 $(i,j+1)$ 转移（特别的，当 $j=r$，向 $(i+1,1)$ 转移）。

最终答案是第 $c+1$ 行的所有 $s$ 的 $dp[c+1][1][s]$ 之和。

注意，为了统计方案数，我们要同时记录值和方案数，建议开一个结构体。

还有一点，情况不合法时将该 dp 值记为 $-1$ 而不是 $0$，谁能想到竟然真的能构造出答案为 $0$ 的数据。

# 代码

时间复杂度在 dp 上，为 $O(rc \times 2^{\min(r,c)})$，实际由于有大量无效状态，跑不满。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=405;
const int M=21;
const int S=(1<<20)+5;
const int Mod=998244353;
int a[N][N];
int tmp[N][N];
struct Value{
	int val;
	int cnt;
}dp[2][M][S];
void upd(Value &dp1,Value &dp2,int del){
	if(dp2.cnt==-1) return;
	if(dp1.cnt==-1 or dp1.val<dp2.val+del){
		dp1.val=dp2.val+del;
		dp1.cnt=0;
	}
	if(dp1.val==dp2.val+del) (dp1.cnt+=dp2.cnt)%=Mod;
}
signed main(){
	int r,c;
	cin>>r>>c;
	for(int i=1;i<=r;i++){
		for(int j=1;j<=c;j++){
			char ch;cin>>ch;
			a[i][j]=ch-'0';
		}
	}
	if(r>c){
		for(int i=1;i<=r;i++){
			for(int j=1;j<=c;j++){
				tmp[j][i]=a[i][j];
				a[i][j]=0;
			}
		}
		swap(r,c);
		for(int i=1;i<=r;i++){
			for(int j=1;j<=c;j++){
				a[i][j]=tmp[i][j];
			}
		}
	}
	assert(r<=20);
	for(int j=1; j<=r; j++){
		for(int s=0; s<(1<<r); s++){
			dp[0][j][s]=dp[1][j][s]={0, -1};
		}
	}
	dp[1][1][0] = {0, 1};
	for(int t=1;t<=c;t++){
		int now=t&1;
		int nxt=(!now);
		for(int j=1;j<=r;j++){
			for(int s=0;s<(1<<r);s++){
				dp[nxt][j][s]={0,-1};
				if(j>1) dp[now][j][s]={0,-1};
			}
		}
		
		for(int i=1;i<=r;i++){
			for(int s=0;s<(1<<r);s++){
				int up=((s>>(i-1))&1);
				int lft=(i==1 ? 0 : (s>>(i-2))&1);
				//不填入
				if(a[i][t]!=2){
					int nxts=(up ? s^(1<<(i-1)) : s);
					if(i<r){
						upd(dp[now][i+1][nxts],dp[now][i][s],0);
					}else{
						upd(dp[nxt][1][nxts],dp[now][i][s],0);
					}
				}
				//填入
				if(a[i][t]!=0 and !up and !lft){
					int nxts=(up ? s : s^(1<<(i-1)));
					if(i<r){
						upd(dp[now][i+1][nxts],dp[now][i][s],(a[i][t]!=2));
					}else{
						upd(dp[nxt][1][nxts],dp[now][i][s],(a[i][t]!=2));
					}
				}
			}
		}
	}
	Value ans={0,0};
	for(int s=0;s<(1<<r);s++){
		if(dp[!(c&1)][1][s].cnt==-1) continue; 
		upd(ans,dp[!(c&1)][1][s],0);
	}
	cout<<ans.val<<" "<<ans.cnt<<"\n";
}
```
