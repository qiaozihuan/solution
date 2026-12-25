### Solution
首先有一个结论：可合并为一个数的区间数只有 $O(n\log n)$ 个。

证明的话可以感性理解一下，显然所有数都相等时可合并区间数最大，这时候是 $O(n\log n)$ 的。

然后我们假设我们已经找出了所有可合并区间，那么定义 $dp_i$ 为只考虑前 $i$ 个城市，可以合并成几个城市，那么设 $S$ 为所有可合并区间构成的集合，则有：
$$
dp_{i}=\max_{[j,i]\in S}dp_{j-1}+1
$$
枚举量为 $O(n\log n)$ 的，可以接受。

下面考虑怎么求出所有合法区间，我们使用类似于倍增的思想，令 $pos_{i,j}$ 为使得 $[i,pos_{i,j}]$ 可合并出 $a_i+j$ 的右端点。那么这个有两个性质：
- $pos_{i,j}$ 存在 $\to pos_{i,j-1}$ 存在，因为最后肯定是左右两个 $j-1$ 合并。
- $pos_{i,j}=pos_{pos_{i,j-1}+1,k}$，其中 $k=a_i+j-1-a_{pos_{i,j-1}+1}$。这个很显然，先找到凑出前一半的左端点，再在此基础上找一个右端点。

我们倒序枚举 $i$，正序枚举 $j$，直接计算，如果发现不存在就退出循环（由第一条性质易知是对的），用 ```vector``` 存合法右端点。时间复杂度 $O(n\log n)$，因为求一个区间是 $O(1)$ 的。

### Code
```cpp
#include<iostream>
#include<vector>
#include<cstdio>
#include<unordered_map>
using namespace std;
const int N=1e6+5;
int a[N],n;
vector<int> pos[N];
vector<int> r[N];
int dp[N];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
        a[i]++;
		pos[i].push_back(i);
		r[i].push_back(i);
        
	}
	for(int i=n;i>=1;i--){
		for(int j=1;;j++){
			int ntx=pos[i][j-1]+1;
            if(ntx>n) break;
			int k=a[i]+j-1-a[ntx];
			if(k<0) break;
            if(pos[ntx].size()<=k) break;
			pos[i].push_back(pos[ntx][k]);
			r[pos[i][j]].push_back(i);
		//	cout<<i<<' '<<j<<" "<<k<<' '<<ntx<<" "<<pos[2][25]<<":"<<pos[i][j]<<endl;
		}
	}
    fill(dp+1,dp+n+1,0x7f7f7f7f);
	for(int i=1;i<=n;i++){
		for(int j=0;j<r[i].size();j++){
			int la=r[i][j];
			dp[i]=min(dp[i],dp[la-1]+1);
		}
	}
	cout<<dp[n];
	return 0;
} 
```
