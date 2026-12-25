[题目传送门](https://www.luogu.com.cn/problem/P2160)。

[提交记录](https://www.luogu.com.cn/record/295984399)。

# 题目思路

首先注意到题目书架只有三层，考虑将书架厚度或高度作为状态进行转移。题目高度相较于厚度更大，所以考虑将三层的厚度作为状态。

此时仍然无法用数组存下，因为转移只考虑上一行的状态，所以直接滚动数组优化掉第一维。注意到三层所有书本的当前厚度之和等于一个定值，即前 $i$ 本书的厚度和，又可以优化掉一行。

现在考虑高度问题，可以先对数组从大到小排序，然后每一层加入的第一本书就是本层的高度。

设 $dp_{i,j,k}$ 为已处理前 $i$ 本书的情况，第一层有 $j$ 本书，第二层有 $k$ 本书，第三层有 $\text{sum}_{i}-j-k$ 本书，其中 $\text{sum}_i$ 表示前 $i$ 本书的厚度之和。状态转移方程也很好想出来，直接枚举当前书本在第几层即可。

# AC CODE:

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=75,maxSumt=2105;
int dp[2][maxSumt][maxSumt],sumt[maxn];
struct Book{int h,t;}book[maxn];
bool cmp(Book A,Book B){return A.h>B.h;}
signed main(){
	int n;cin>>n;
    for(int i=1;i<=n;i++)cin>>book[i].h>>book[i].t;
    sort(book+1,book+n+1,cmp);
    for(int i=1;i<=n;i++)sumt[i]=sumt[i-1]+book[i].t;
    memset(dp[0],0x3f,sizeof(dp[0]));
    dp[0][0][0]=0;
    for(int i=1;i<=n;i++){
        memset(dp[i%2],0x3f,sizeof(dp[i%2]));
        for(int j=0;j<=sumt[i-1];j++){
            for(int k=0;k<=sumt[i-1];k++){
                int l=sumt[i-1]-j-k;
                dp[i%2][j+book[i].t][k]=min(dp[i%2][j+book[i].t][k],dp[(i-1)%2][j][k]+(!j)*book[i].h);
                dp[i%2][j][k+book[i].t]=min(dp[i%2][j][k+book[i].t],dp[(i-1)%2][j][k]+(!k)*book[i].h);
                dp[i%2][j][k]=min(dp[i%2][j][k],dp[(i-1)%2][j][k]+(!l)*book[i].h);
            }
        }
    }
    long long Min=9e18;
    for(int i=1;i<=sumt[n];i++){
        for(int j=1;i+j<=sumt[n];j++){
            int k=sumt[n]-i-j;
            if(!k)continue;
            Min=min(Min,1ll*max({i,j,k})*dp[n%2][i][j]);
        }
    }
    cout<<Min<<"\n";
	return 0;
} 
```
