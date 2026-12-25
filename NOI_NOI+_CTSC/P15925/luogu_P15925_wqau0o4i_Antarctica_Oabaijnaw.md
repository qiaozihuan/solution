题意：你要填 $2n$ 个数，要求 $1-n$ 每个数恰好出现 $2$ 次，且相邻的数不相等。某弯弯神秘出题人已经帮你填了一些，你只需要补全 $x_i=0$ 的部分，求补全的方案数。

显然可以给 $1-n$ 按照给定 $x_i$ 中出现的次数来分类：

- **出现两次**：已经完整，直接跳过，称这种数为 **酱油数**。
- **出现一次**：还差一次，需要找某个空位另填一个，称这种数为**必可数**。
- **未出现**：需要找两个不相邻的空位填，称这种数为**自由数**，设自由数有 $fre$ 个。

我们发现在 $dp$ 时只关心匹配方式数，不关心具体是哪些数匹配了是一种比较有希望的计数方式，因为这样只需要在结尾的时候乘上自由数的填数方案数共 $fre!$ 种就可以了。

我们很容易设计出来一个 $dp$ 状态 $f_{i,j,k,l,op}$ 表示——

- 目前从左至右处理了前 $i$ 个数。
- 共有 $j$ 个自由数目前已经放了一个且是首次出现，正在等待后面的空位匹配。
- 共有 $k$ 个必可数是初始给定且已经被遍历过了，但尚在等待后面的空位匹配。
- 共有 $l$ 个必可数已经在前面某个空位放了（这些数具体是什么需要后面初始给定的位置去确定），需要后面某个初始确定的位置去匹配。
- $op=0$ 表示第 $i$ 个位置放了某个自由数且是首次出现。
- $op=1$ 表示第 $i$ 个位置是一个初始给定的必可数且是首次出现。
- $op=2$ 表示第 $i$ 个位置是空位，且放了某个必可数，这个必可数需要后方某个初始给定的位置去确定。
- $op=3$ 表示第 $i$ 个位置是某个数第二次出现，也就是匹配了之前的数，或者是某个酱油数，只占位不用管。

从 $f_{i,j,k,l,op}$ 出发，转移是简单的——

- 第 $i+1$ 个位置是酱油数，那么 $j,k,l$ 都不变，有 $f_{i+1,j,k,l,3}\leftarrow f_{i,j,k,l,op}$。
- 第 $i+1$ 个位置是空位，放某个自由数，且是首次出现，需要找后方某个空位匹配，有 $f_{i+1,j+1,k,l,0}\leftarrow f_{i,j,k,l,op}$。
- 第 $i+1$ 个位置初始已经填好了，且是首次出现，需要找后方某个空位匹配，有 $f_{i+1,j,k+1,l,1}\leftarrow f_{i,j,k,l,op}$。
- 第 $i+1$ 个位置是空位，且钦定为必可数，需要找后方某个初始已经填好的必可数匹配，有 $f_{i+1,j,k,l+1,2}\leftarrow f_{i,j,k,l,op}$。
- 第 $i+1$ 个位置是空位，且匹配前面某个自由数，当 $op=0$ 时正好前面就放了一个自由数，我们显然不能匹配到相邻的，所以 $f_{i+1,j-1,k,l,3}\leftarrow f_{i,j,k,l,op}\times (j-1)$，否则 $f_{i+1,j-1,k,l,3}\leftarrow f_{i,j,k,l,op}\times j$。
- 第 $i+1$ 个位置是空位，且匹配前面某个初始填好的必可数，同理如果 $op=1$ 则 $f_{i+1,j,k-1,l,3}\leftarrow f_{i,j,k,l,op}\times (k-1)$，否则 $f_{i+1,j,k-1,l,3}\leftarrow f_{i,j,k,l,op}\times k$。
- 第 $i+1$ 个位置初始已经填好了，但之前已经填过，匹配某个前面被钦定为必可数的空位，同理如果 $op=1$ 则 $f_{i+1,j,k,l-1,3}\leftarrow f_{i,j,k,l,op}\times (l-1)$；否则就是 $f_{i+1,j,k,l-1,3}\leftarrow  f_{i,j,k,l,op}\times l$。

但我们发现我们扯了这么多之后这玩意还是 $O(Tn^4)$ 的显然神仙难救，需要考虑优化。

在瞪眼法之后发现貌似 $j,k$ 的转移是类似的，似乎可以统一在一起，于是我们尝试令 $h=j+k$，之前的 $op=0/1$ 对应现在的 $op=0$，$op=2$ 对应现在 $op=1$，$op=3$ 对应现在 $op=2$。于是发现这样转移完全可以！

现在从 $f_{i,h,l,op}$ 出发，我们的 $dp$ 转移是这样的——

- 第 $i+1$ 个位置是酱油数，有 $f_{i+1,h,l,2}\leftarrow f_{i,h,l,op}$。
- 第 $i+1$ 个位置是某数首次出现，且第二次出现的位置是空位，需要找后方某个空位匹配，有 $f_{i+1,h+1,l,0}\leftarrow f_{i,h,l,op}$。
- 第 $i+1$ 个位置是空位，第二次出现的位置初始有数，即钦定这个数是必可数，有 $f_{i+1,h,l+1,1}\leftarrow f_{i,h,l,op}$。
- 第 $i+1$ 个位置是空位，且匹配前面某数，$op=0$ 时有 $f_{i+1,h-1,l,2}\leftarrow f_{i,h,l,op}\times (h-1)$，否则 $f_{i+1,h-1,l,2}\leftarrow f_{i,h,l,op}\times h$。
- 第 $i+1$ 个位置初始已经填好了，匹配某个前面被钦定为必可数的空位，如果 $op=1$ 则 $f_{i+1,h,l-1,2}\leftarrow f_{i,h,l,op}\times (l-1)$；否则就是 $f_{i+1,h,l-1,2}\leftarrow  f_{i,h,l,op}\times l$。

大统一！简洁而唯美！！

时间复杂度 $O(Tn^3)$。

Code:（$O(Tn^4)$ 试图卡常时用了 Barrett，然而并没有卵用）

```cpp
#include<bits/stdc++.h>
#define int  long long
using namespace std;
const int mod=1e9+7;
int T,n,x[205];
int dp[2][105][105][3];
int cnt[105];
bool vis[105];
struct Barrett{
    uint32_t m;uint64_t im;
   	Barrett(uint32_t _m){
    	m=_m;
    	im=~0ULL/_m;
	}
    uint32_t operator()(uint64_t n)const{
        uint64_t q=(uint64_t)((unsigned __int128)n*im>>64);
        uint64_t r=n-q*m;
        if(r>=m)r-=m;
        return r;
    }
};
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	Barrett b(mod);
	cin>>T;
	while(T--){
		cin>>n;
		for(int i=1;i<=n;i++)cnt[i]=0,vis[i]=false;
		for(int i=1;i<=2*n;i++){
			cin>>x[i];
			if(x[i]){
				cnt[x[i]]++;
				if(cnt[x[i]]==2)vis[x[i]]=true;
			}
		}
		memset(dp,0,sizeof dp);
		dp[0][0][0][2]=1;
		for(int i=0;i<2*n;i++){
			int lim=min(i,n);
			for(int h=0;h<=lim;h++){
				for(int l=0;h+l<=lim;l++){
					for(int op=0;op<3;op++){
						if(dp[0][h][l][op]==0)continue;
						if(vis[x[i+1]]==true)dp[1][h][l][2]+=dp[0][h][l][op];
						else if(x[i+1]){
							dp[1][h+1][l][0]+=dp[0][h][l][op];
							if(l)dp[1][h][l-1][2]+=dp[0][h][l][op]*(op==1?l-1:l);
						}else{
							dp[1][h+1][l][0]+=dp[0][h][l][op];
							dp[1][h][l+1][1]+=dp[0][h][l][op];
							if(h)dp[1][h-1][l][2]+=dp[0][h][l][op]*(op==0?h-1:h);
						}
					}
				}
			}
			lim=min(i+1,n);
			for(int h=0;h<=lim;h++){
				for(int l=0;h+l<=lim;l++){
					for(int op=0;op<3;op++){
						dp[0][h][l][op]=(int)b(dp[1][h][l][op]);
						dp[1][h][l][op]=0;
					}
				}
			}
		}
		int fre=0;
		for(int i=1;i<=n;i++){
			if(!cnt[i])fre++;
		}
		for(int i=1;i<=fre;i++)dp[0][0][0][2]*=i,dp[0][0][0][2]=(int)b(dp[0][0][0][2]);
		cout<<dp[0][0][0][2]<<"\n";
	}
}
```
