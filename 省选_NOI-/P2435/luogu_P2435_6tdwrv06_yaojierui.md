# 轮廓线 DP + 滚动数组
~~我做第~~一道蓝~~滚动~~题。

如果没学过轮廓线 DP 的，先看 [P10975](https://www.luogu.com.cn/problem/P10975)。

思路很简单：
首先，第一眼望去，裸的轮廓线 DP。（$n=6,m=6,k=4$）
```
123021
21#***
******
******
******
******
```
`#` 代表当前查询的点，题目要求**没有两个相邻点颜色相同**，也就是上下左右数字（颜色编号）不相同，那就显然易见了。

定义 $dp_{i,j,k}$ 为查询到第 $i$ 行、第 
$j$ 列，目前最下面一层每个位置的值状压后为 $k$ 的方案数，状态转移方程：只要（$i-1,j$）与（$i,j-1$）不相等就行了。（`#` 填 $0$ 或 $2$）

然后，就开开心心地写代码去了，就获得了 $70$ 的高分。

MLE 了。

空间大小 $262$MB 明显爆了。

那只能请出**滚动数组**，优化掉第一维与第二维，因为转移只跟上一行与本行已经填的数据有关。

然后由于第二个子任务 $m$ 达到 $10^5$，所以 $k=2$ 的数据单独处理：因为第一行和最后一行已经给出，所以只需要判断这两行是否合理即可，详见代码。

# code
```cpp
#include <bits/stdc++.h>
#define fastio ios::sync_with_stdio(0),cin.tie(0),cout.tie(0)
using namespace std;
const int mod=376544743;
int n,k,m,a[100005],b[100005],poww[10],dp[2][2<<20],now,maxx,ans;
int s,s2;
bool check(int id1,int id2)
{
    for(int i=1;i<=m;i++)
    {
        if(id1%k==id2%k)//检查
        {
            return 0;
        }
        id1/=k;
        id2/=k;
    }
    return 1;
}
signed main()
{
	fastio;//关闭同步流
    cin>>n>>m>>k;
    for(int i=1;i<=m;i++)cin>>a[i];
    for(int i=1;i<=m;i++)cin>>b[i];
    for(int i=1;i<m;i++){
        if(a[i]==a[i+1]||b[i]==b[i+1]){
            cout<<0;
            return 0;
        }
    }
    if(n==1){//特判 n=1 的情况
        int ans=1;
        for(int i=1;i<=m;i++){
            if(a[i]!=b[i]){//因为只有一行，所以不相同就为 0
                ans=0;
            }
        }
        cout<<ans;
        return 0;
    }
    if(k==2){//预处理 k=2 的情况
		int ans=1;
		for(int i=1;i<=m;i++){
		    if((a[i]+n)%2==b[i]){//判断是否相同
                ans=0;
                break;
            }
		}
		cout<<ans;
		return 0;    
	}
    poww[0]=1;
    for(int i=1;i<=9;i++){//处理出每一位
        poww[i]=poww[i-1]*k;
    }
    maxx=poww[m]-1;
    for(int i=1;i<=m;i++){//第一行与最后一行的状态
        s=s*k+a[i];
        s2=s2*k+b[i];
    }
    dp[0][s]=1;
    now=0;//初始化滚动数组
    for(int i=1;i<n;i++){
        for(int j=1;j<=m;j++){
	    	if(i==1&&j!=m)continue;
            now=1^now;//滚动
            memset(dp[now],0,sizeof dp[now]);//清空
            for(int idx=0;idx<=maxx;idx++){
                if(!dp[1^now][idx])continue;
                for(int p=0;p<k;p++){
                    if(idx/poww[m-1]!=p&&(idx%k!=p||j==m)){
                        dp[now][(idx*k+p)%poww[m]]=(dp[now][(idx*k+p)%poww[m]]+dp[now^1][idx])%mod;//状态转移
                    }
                }
            }
		}
    }
	for(int i=0;i<=maxx;i++){
        if(dp[now^1][i]&&check(i,s2)){//检查倒数第二行是否与倒数第一行匹配
            ans=(ans+dp[now^1][i])%mod;
        }
    }
    cout<<ans;
	
	return 0;
}   
```
