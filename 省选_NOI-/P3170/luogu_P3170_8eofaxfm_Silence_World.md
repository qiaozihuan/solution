# 思路

题意简单明了，不多赘述，看到题的第一眼想的就是搜索，毕竟是要构成 L   形，搜起来还是比较容易的，写个搜索试一下发现好像不太对，看了眼标签发现 dp 也有，就想了想 dp 的思路，本来想写五维的看了看题解的大佬一堆插头 dp，就有点慌，又看了看其他大佬的思路，突然发现这题四维 dp   也能写，不需要滚动，就是枚举列就可以了，而且思路比较简洁，没什么太大的难度，我们用这一位三个数字表示状态：

0：此列未开始填。

1：此列已经开始填且未填完。

2：此列已经填完。

知道这几点思路就比较清晰了，很显然如果从 $1$ 开始，最后答案应加上 $dp_{m+1,2,2,2}$，写边界时要注意对于每个 L 每状态最多为 $2$，枚举时如果第一层为 $2$ 那第四层在进行枚举时就会判断到 $2$，特判便可，统计每一个列的前缀和形式，当此列还可以继续填时且下一个还能填且不重叠时，就可以统计方案了，注意你枚举的三个列是需要先排序的，一方面为了去重，一方面方便做题，方案数显然是从当前这个位置到上一个 L 形的位置列位置相减（没有则为 $0$），结果一定是累乘的，乘法原理谁都学过，最后对于每个 $dp_{i+1,j,k,x}$ （称其所在枚举的三个状态为 $x1$,$y1$,$y2$）他的结果便是由 $dp_{i,x1,y1,z1}$ *方案数转移得到的，最后结果累加，加个记忆化是必定的，然后为了保证不重复，最后除个 $P^3_3$ 去重，完美结束（调了一天的题做出来也挺感慨的）。

# 代码

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
char s[1005][1005];
bool fl[1005][1005];
int sum[1005][1005];
int r[5];
int jiyi[105][105][105];
int dp[40][3][3][3];
int n,m;
int dpfs(int x,int y,int z){
	r[0]=x;
	r[1]=y;
	r[2]=z;
	sort(r,r+3);
	x=r[0];
	y=r[1];
	z=r[2];
	if(jiyi[x][y][z])return jiyi[x][y][z];//记忆化 
	memset(dp, 0, sizeof(dp));
	dp[1][0][0][0]=1;
	for(int i=1;i<=m;i++){
		for(int x1=0;x1<=2;x1++){
			for(int y1=0;y1<=2;y1++){
				for(int z1=0;z1<=2;z1++){
					if(!dp[i][x1][y1][z1])continue;
					for(int x2=x1;x2<=min((long long)2,x1+1);x2++){//最大状态为2，推状态时别忘了。 
						for(int y2=y1;y2<=min((long long)2,y1+1);y2++){
							for(int z2=z1;z2<=min((long long)2,z1+1);z2++){
								int ans=1;
								int xian=0;
								if(x1==1 or x2==1){//正在建 
									if(fl[x][i] or x==xian){//有L遮挡或者不能建 
										continue;
									}
									else{
										if(x1==0)ans*=min(sum[x][i],x-xian)-1;//方案数累乘 
										xian=x;//更改上一个L位置 
									}
								}
								if(y1==1 or y2==1){//同理 
									if(fl[y][i] or y==xian){
										continue;
									}
									else{
										if(y1==0)ans*=min(sum[y][i],y-xian)-1;
										xian=y;
									}
								}
								if(z1==1 or z2==1){//同理 
									if(fl[z][i] or z==xian){
										continue;
									}
									else{
										if(z1==0)ans*=min(sum[z][i],z-xian)-1;
										xian=z;
									}
								}
								dp[i+1][x2][y2][z2]+=dp[i][x1][y1][z1]*ans;
							}
						}
					}
				}
			}
		}
	}
	jiyi[x][y][z]=dp[m+1][2][2][2];
	return dp[m+1][2][2][2];
}
main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>s[i][j];
			if(s[i][j]=='#'){
				fl[i][j]=1;
				sum[i][j]=0;
			}
			else{//每列前缀和 
				sum[i][j]=sum[i-1][j]+1;
			}
		}
	} 
	
	int cnt=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			for(int t=1;t<=n;t++){
				cnt+=dpfs(i,j,t);//枚举每列 
			}
		}
	}
	cout<<cnt/6;//去重 
}
```
