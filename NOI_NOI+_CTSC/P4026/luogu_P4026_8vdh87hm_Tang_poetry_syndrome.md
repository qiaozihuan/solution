# [P4026] 循环的债务
一道很好的思维题，码量也不大。
## 思路
### Part1.化简题意
题目应该不难理解，但还钱时 $a\to b\to c\to a$ 的一个环看起来很难解决，于是我们来简化一下还钱流程，这里我们设 $a,b,c,x,y,z$ 分别为 a 原有的钱，b 原有的钱，c 原有的钱，a 欠 b 的钱，b 欠 c 的钱，c 欠 a 的钱:  
- 将所有的钱放在一张桌子上。
- 每个人少拿欠别人的钱，再多拿回别人欠自己的钱，如 a 最后的钱应为 $a-x+z$，以此类推。

再设 $A,B,C$ 为 a，b，c 最后的钱，那么题目就变成了将 $a,b,c$ 分别改为 $A,B,C$ 的过程。
### Part2.推关系式
从一堆东西里取出两个数，很明显是 DP 或 DFS，因为个人感觉 DFS 好理解，这里就讲 DFS。  
我们考虑设 $ans_{i,j,k,l}$ 为在分面值为 $val_i$ 面值的钱时，a，b，c 分别总共分到 $j,k,l$ 元的最小次数，$q_i,p_i(q_i+p_i\le \sum\limits_{t=1}^3num_{t,i})$ 为 a，b 分别拿了 $q_i,p_i$ 张价值为 $val_i$ 的钱，则 c 拿了 $\sum\limits_{t=1}^3num_{t,i}-q_i-p_i$ 张。  
根据这些前置条件，可以得出 $ans_{i,j,k,l}=\min\limits_{q_i=0}^{\sum\limits_{t=1}^3num_{t,i}}\min\limits_{p_i=0}^{\sum\limits_{t=1}^3num_{t,i}-q_i}ans_{i+1,j+q_i\times val_i,k+p_i \times val_i,l+(\sum\limits_{t=1}^3num_{t,i}-q_i-p_i)}+\left|num_{1,i}-q_i\right|+\left|num_{2,i}-p_i\right|+\left|q_i+p_i-num_{1,i}-num_{2,i}\right|$
### Part3.细节判断
推完深搜主体，我们再来考虑深搜出口与特殊判断。  
首先考虑深搜出口，基础的退出即在 $i>6(val_i<1)$，然后就是不合法情况的剪枝：当一个人拿的钱超过了他该拿的，该方案不合法，返回一个极大值以保证这个数无法被更新。  
接着是特殊判断，仔细思考，可以发现上面的式子中，一张钱从一个人转移到另一个人手中，在出发时计数一次，再收到时计数一次，可见一次转移计数两次，即得到答案是正确答案两倍，输出 $ans_{1,0,0,0}/2$ 即可，具体详见代码。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define f(i,j,k) for(register ll i=j;i<=k;++i)
#define g(i,j,k) for(register ll i=j;i>=k;--i)
#define pb(x) push_back(x)
#define mp(a,b) make_pair(a,b)
#define pii pair<int,int>
#define pll pair<ll,ll>
ll val[7]={0,100,50,20,10,5,1},x[4],a[4][7],mon[4],sum[7],s;
ll dp(int step,ll x,ll y,ll z)
{
	if(x>mon[1]||y>mon[2]||z>mon[3])return 1e9;
	if(step>6)return 0;
	ll minn=LONG_LONG_MAX;
	f(i,0,a[1][step]+a[2][step]+a[3][step])
		f(j,0,a[1][step]+a[2][step]+a[3][step]-i)
			minn=min(minn,dp(step+1,x+i*val[step],y+j*val[step],z+(a[1][step]+a[2][step]+a[3][step]-i-j)*val[step])+abs(a[1][step]-i)+abs(a[2][step]-j)+abs(i+j-a[1][step]-a[2][step]));
	return minn;
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	f(i,1,3)cin>>x[i];
	f(i,1,3)f(j,1,6)cin>>a[i][j],s+=a[i][j],mon[i]+=a[i][j]*val[j],sum[j]+=a[i][j];
	mon[1]+=x[3]-x[1],mon[2]+=x[1]-x[2],mon[3]+=x[2]-x[3];
	ll res=dp(1,0,0,0);
	if(res<1e9)cout<<res/2;
	else cout<<"impossible";
	return 0;
}
```
