首先考虑如何判定一个序列是合法的。

第一反应或许是贪心。但是能删就删，和尽可能往远处删的策略都能够容易举出反例。

那么考虑 dp 判定。区间 dp 的方式复杂度会爆炸且不便于优化，于是考虑直接从左往右按顺序 dp，设 $f_i$ 表示以 $i$ 结尾的前缀是否能删完。转移可以找到与 $a_i$ 值相同的位置 $j$，判断 $f_{j-1}$ 是否为 $1$ 即可。

在外层套计数，则需要考虑 dp 套 dp 类似物。你发现我们不关心前面究竟哪个位置是 $1$，只关心对于某个值 $v$，是否存在一个位置 $j$ 使得 $a_j=v$ 且 $f_{j-1}=1$。于是可以设 $f_{i,j,0/1}$ 表示考虑到第 $i$ 个位置，前面有 $j$ 个值满足上述条件，且当前序列是（或不是）合法序列的方案数。转移时讨论当前位置填的是不是 $j$ 个数之中的一个、以及转移来的序列是否合法即可。

第二维显然不超过序列长度，故复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=3002,M=1e6+5,S=(1<<20)+5,inf=2e9+7,mo=1e9+7,base=620071201;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,m;
int dp[N][N][2];
signed main(){
    read(n),read(m);
    dp[0][0][1]=1;
    rep(i,1,n){
        rep(j,0,min(n,m)){
            if(j)dp[i][j][0]+=dp[i-1][j-1][1]*(m-j+1)%mo,dp[i][j][0]%=mo;
            dp[i][j][0]+=dp[i-1][j][0]*(m-j)%mo,dp[i][j][0]%=mo;
            dp[i][j][1]=(dp[i-1][j][0]+dp[i-1][j][1])*j%mo;
        }
    }
    int ans=0;
    rep(i,1,min(n,m))
        ans+=dp[n][i][1],ans%=mo;
    printf("%lld\n",ans);
    return 0;
}
```
