### 错误思路：区间 dp
根据题意，**只有推算出长度短的子序列所需的最小合并代价，才能推算出长度长的子序列所需的最小合并代价。** 那我们就设 $dp_{l,r}$ 为把第 $l \sim r$ 堆石子合并成一堆石子的最少代价。那么，对于所有的 $1 \le i \le N$，都有 $dp_{i,i}=0$。接着，我们先枚举区间长度 $len$，接着再区间合法的情况下枚举区间的左端点 $l$，根据左端点推算出右端点 $r$。然后，我们枚举位于 $l$ 和 $r-1$ 之间的断点 $k$，表明把第 $l \sim r$ 堆石子合并成的一堆石子是由第 $l \sim k$ 堆石子合并成的一堆石子以及第 $k+1 \sim r$ 堆石子合并成的一堆石子合并而成的。由于把两大堆石子合并的代价为第 $l \sim r$ 堆石子的重量和，所以考虑使用前缀和优化，使得合并代价的时间复杂度为 $O(1)$。

综上所述，区间 dp 的整体时间为 $O(n^3)$，对于 $N \le 10^5$ 的数据在效率方面难以忍受，只能通过本题的弱化版，也就是 [P1775](https://www.luogu.com.cn/problem/P1775) 。所以我们需要换一种做法。
### 正解思路：GarsiaWachs 算法
第一步：在目前的序列中找到第一个满足 $a_{k-1} \le a_{k+1}$ 的 $k$，如果找不到就把 $k$ 设为当前序列的长度。

第二步：将 $a_k$ 和 $a_{k-1}$ 从序列中删除，并将它们合并。

第三步：从 $k$ 开始向前找，找到第一个满足 $a_l>a_k+a_{k-1}$ 的 $l$，将 $a_k+a_{k-1}$ 插到 $a_l$ 的后面。

第四步：若当前序列长度为 $1$，则退出程序，输出答案。否则回到第一步，继续合并操作。

AC code：
```cpp
#include<iostream>
#include<vector>
using namespace std;
#define int long long
const int maxn=4e4;
int n,x,ans;
vector<int>a;
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>x;
		a.push_back(x);
	}
	while(a.size()>1){
		int k=a.size()-2,p=-1;
		for(int i=0;i<a.size()-2;i++){
			if(a[i]<=a[i+2]){
				k=i;
				break;
			}
		}
		int tmp=a[k]+a[k+1];
		a.erase(a.begin()+k);
		a.erase(a.begin()+k);
		for(int i=k-1;i>=0;i--){
			if(a[i]>tmp){
				p=i;
				break;
			}
		}
		a.insert(a.begin()+p+1,tmp);
		ans+=tmp;
	}
	cout<<ans;
	return 0;
}
```
