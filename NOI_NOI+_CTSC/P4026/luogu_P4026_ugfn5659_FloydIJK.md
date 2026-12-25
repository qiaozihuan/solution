~~大水题~~ 。

我们容易发现，可以直接大力 dp ，但是写起来比较复杂，而且边界的处理也有点多，所以建议使用记忆化搜索。

定义状态 $(step,A,B,C)$ 表示考虑第 $step$ 个面额，第一个人 $A$ 元，第二个人 $B$ 元，第三个人 $C$ 元时的最小交换次数，因为面值是固定的，所以状态只用存前三个。

然后大力枚举，就做完了，题目本身难度不大，可能代码细节有点多。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int a1,b1,c1;
int a[10],b[10],c[10],w[10];//第 1，2，3 个人面额数量和所有面额
int cnt=0;
int dp[8][1001][1001];//状态存储
int aneed,bneed,cneed;//需要达到的
int dfs(int step,int A,int B,int C){
	if(A>aneed||B>bneed||C>cneed)return 1145141919810;//因为 aneed+bneed+cneed 等于总钱数，所以当有一个大于的时候一定不合法
	if(step==7)return 0;
	if(dp[step][A][B]!=-1)return dp[step][A][B];
	int res=1145141919810;for(int i=0;i<=a[step]+b[step]+c[step];i++){
		for(int j=0;i+j<=a[step]+b[step]+c[step];j++){//大力枚举
			res=min(res,dfs(step+1,A+i*w[step],B+j*w[step],C+(a[step]+b[step]+c[step]-i-j)*w[step])+(abs(i-a[step])+abs(j-b[step])+abs(a[step]+b[step]-i-j)));//大力转移，很好理解
		}
	}return dp[step][A][B]=res;
}
signed main(){
	memset(dp,-1,sizeof(dp));//初始化
	cin>>a1>>b1>>c1;w[1]=100,w[2]=50,w[3]=20,w[4]=10,w[5]=5,w[6]=1;
	for(int i=1;i<=6;i++)cin>>a[i];
	for(int i=1;i<=6;i++)cin>>b[i];
	for(int i=1;i<=6;i++)cin>>c[i];
	aneed=100*a[1]+50*a[2]+20*a[3]+10*a[4]+5*a[5]+a[6]-a1+c1;
	bneed=100*b[1]+50*b[2]+20*b[3]+10*b[4]+5*b[5]+b[6]+a1-b1;
	cneed=100*c[1]+50*c[2]+20*c[3]+10*c[4]+5*c[5]+c[6]+b1-c1;
	int res=dfs(1,0,0,0);if(res==1145141919810)cout<<"impossible";//判断无解
	else cout<<res/2;//因为每次转移的时候，它的操作次数都会多算 2 倍，所以这里直接除回去
}
```
