妙妙题。本来顺着背包 DP 的 tag 找来的，没想到是个贪心。

本篇题解主体就是题解区[良心WA题人](https://www.luogu.com.cn/user/132424)大佬的思路，但是解释得更详细了一些。

对于一个点 $j$，考虑它的前驱 $i$ 和后继 $k$，对于边 $(i,j)$ 和边 $(j,k)$，可以按照拆掉绝对值后 $b_j$ 和 $a_j$ 的符号将 $j$ 对答案的贡献分成四类：  

1. $(a_i-b_j)+(a_j-b_k)$
2. $(a_i-b_j)+(b_k-a_j)$
3. $(b_j-a_i)+(b_k-a_j)$
4. $(b_j-a_i)+(a_j-b_k)$  

这 $4$ 种情况中，$j$ 对答案的贡献分别是 $a_j-b_j$ ，$-a_j-b_j$，$b_j-a_j$，$a_j+b_j$。  

通过手推可以得到，对于一条边 $(i,j)$，设 $i$ 的贡献类型为 $x$，$j$ 的贡献类型为 $y$，则可能的 $(x,y)$ 只有 $(1,1),(1,2),(2,3),(2,4),(3,3),(3,4),(4,1),(4,2)$ 这 $8$ 种。具体地说，就是 $1$ 和 $3$ 可以成连续的一段，$2$ 和 $4$ 可以交替出现，然后 $1$ 后面可以跟 $2$，$2$ 后面可以跟 $3$，$3$ 后面可以跟 $4$，$4$ 后面可以跟 $1$。除此以外，由于一个绝对值一定会变成一正一负，所以 $2$ 和 $4$ 的个数要相等，且最后一个点要回到第一个点，所以还要满足这两个条件。比如：$11124242333424241$ 就是合法的一个序列。  

接下来分讨答案序列的情况。全 $1$ 和全 $3$ 肯定没问题，直接判掉。只有 $2$ 和 $4$ 的话，只要 $n$ 是偶数就可以直接交替放，再最大化一下即可。在有 $2$ 和 $4$ 的基础上，不难发现 $1$ 和 $3$ 容易加进去，只要把连续的一段 $1$ 放在 $4$ 和 $2$ 之间，把连续的一段 $3$ 放在 $2$ 和 $4$ 之间，就可以了。所以 $1$ 和 $3$ 的条件是容易满足的，只要考虑 $2$ 和 $4$ 就可以了。这里采用反悔贪心，首先每个点的 $1$ 和 $3$ 没有本质区别，直接取较大值加上，然后不断用一对 $2$ 和 $4$ 替换掉两个 $1$ 或 $3$，策略是直接取增量最大的一个 $2$ 和一个 $4$，可以用优先队列简单维护。每个点的 $2$ 和 $4$ 只能取一个。正确性证明大概就是，除了被替换的这两个点外，其余点一定保持不变，因为要是变得更优了，一定不如在之前就换掉，所以只替换两个最优的就是正确的。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define mk make_pair
using namespace std;
const int N=1e5+5;
int n,a[N],b[N],c1[N],c2[N],c3[N],c4[N];
ll ans1,ans3,ans,sum;
bool vis[N];
priority_queue<pii> q2,q4;
int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		c1[i]=a[i]-b[i];
		c2[i]=-a[i]-b[i];
		c3[i]=b[i]-a[i];
		c4[i]=a[i]+b[i];
		ans1+=c1[i],ans3+=c3[i];
		sum+=max(c1[i],c3[i]);
		q2.push(mk(c2[i]-max(c1[i],c3[i]),i));
		q4.push(mk(c4[i]-max(c1[i],c3[i]),i));
	}
	ans=max(ans1,ans3);
	int id,v2,v4;
	for(int i=1;i<=n/2;i++){
		while(!q2.empty()&&vis[q2.top().second]) q2.pop(); // 插入增量
		while(!q4.empty()&&vis[q4.top().second]) q4.pop();
		if(q2.empty()||q4.empty()) break;
		if(q2.top().second==q4.top().second){ // 最大的是同一个 要特判
			id=q2.top().second;
			vis[id]=1;
			v2=q2.top().first,v4=q4.top().first;
			q2.pop(),q4.pop();
			while(!q2.empty()&&vis[q2.top().second]) q2.pop();
			while(!q4.empty()&&vis[q4.top().second]) q4.pop();
			if(q2.empty()&&q4.empty()) break;
			if(q2.empty()||!q2.empty()&&!q4.empty()&&v2+q4.top().first>=v4+q2.top().first){
				vis[q4.top().second]=1;
				sum+=q4.top().first+v2;
				q4.pop();
			}else{
				vis[q2.top().second]=1;
				sum+=q2.top().first+v4;
				q2.pop();
			}
		}else{ // 直接取2和4各自的最大值
			vis[q2.top().second]=1;
			sum+=q2.top().first;
			q2.pop();
			vis[q4.top().second]=1;
			sum+=q4.top().first;
			q4.pop();
		}
		ans=max(ans,sum);
	}
	cout<<ans<<"\n";
	return 0;
}

```
