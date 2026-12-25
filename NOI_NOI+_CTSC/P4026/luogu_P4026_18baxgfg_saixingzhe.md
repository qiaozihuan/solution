# 分析
首先我们可以进行题意转化，我们假设三个人先把自己所有的钱拿出来放在一张桌上，然后第一个人和第二个人在上面选钱，剩下的就是第三个人的。

很明显每人最后的钱数可以算出，所有我们设计 dp，$f_{i,j,k}$ 表示算到第 $i$ 种面值，第一个人有 $j$ 元钱，第二个人有 $k$ 元钱的最小交换数。

转移时枚举此种面值给第一个人的钱数和给第二个人的钱数，并可以计算出需要的交换数量，转移即可。

看起来复杂度很高，其实进行一些减枝去掉不存在的情况跑很飞快，足以通过。
# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int f[10][1005][1005],x1,x2,x3,s[7]={0,100,50,20,10,5,1},a[4][7],na,nb,nc;
int main(){
	memset(f,0x3f,sizeof(f));
	scanf("%d%d%d",&x1,&x2,&x3);
	for(int i=1;i<=3;i++)
		for(int j=1;j<=6;j++)	scanf("%d",&a[i][j]);
	for(int i=1;i<=6;i++)	na+=a[1][i]*s[i];
	for(int i=1;i<=6;i++)	nb+=a[2][i]*s[i];
	for(int i=1;i<=6;i++)	nc+=a[3][i]*s[i];
	na+=x3-x1;
	nb+=x1-x2;
	nc+=x2-x3;
	f[0][0][0]=0;
	for(int i=1;i<=6;i++)
	for(int j=0;j<=na;j++)
	for(int k=0;k<=nb;k++)
	for(int p=0;p<=a[1][i]+a[2][i]+a[3][i];p++)
	for(int q=0;q+p<=a[1][i]+a[2][i]+a[3][i];q++){
		if(j<p*s[i]||k<q*s[i])	continue;
		f[i][j][k]=min(f[i][j][k],f[i-1][j-p*s[i]][k-q*s[i]]+(abs(a[1][i]-p)+abs(a[2][i]-q)+abs(a[1][i]+a[2][i]-p-q))/2); 
	}
	if(f[6][na][nb]>1000000000)	printf("impossible"); 
	else	printf("%d",f[6][na][nb]);
    return 0;
}
```
