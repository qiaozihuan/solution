沃太菜了，题解都看不懂。
### 思路
接下来假设第 $i$ 个人的人物清单为 ${l_i}$。

容易发现，对于 $n=13$ 发现有一组合法的答案是 $S = \{0,1,2,3\ldots,12\},\forall i,l_i = S\setminus\{i\}$。即每个人清单上为除了自己编号外的所有零到十二号的巢穴。

为什么这么是对的呢？因为如果存在两个人将要平局，而能使他们平局最后的巢穴为第 $k$ 个，那么说明去过的巢穴已经包含除了 $k$ 之外的集合 $S$ 中的所有。而一定存在某个清单是只没有 $k$ 的，此时它早已经胜利了。

用这种方法能解决 $13 \mid n$ 此时每个人只去掉了一个巢穴，那么如果我们去掉多个巢穴呢？

试着把多个巢穴分为数量相同的组，每次去掉一组巢穴，其中每组数量为 $12$ 的因数。例如按 $\{0,1\},\{1,2\},\ldots,\{14,15\}$ 分组，每个人分配 $6$ 组，那么每人相当于从中去掉一组，可以分给 $7$ 人，正确性同上。

拓展一下，想到每次可以去掉多组也能满足条件。假如有 $m$ 个组，每个人是全集去掉 $k$ 个组，则有 $\binom{m}{k}$ 种方法，可以给这么多人。并且要满足 $d(m-k)=12$ 的条件，其中 $d$ 为每组的个数。

如此想到符合条件的清单分为两种类型，第一种是互不相交的独立集，第二种是每个独立集内是形如上述全集去掉子集的形式。

我们可以暴力求出所有的第二种形式，覆盖 $i$ 个人至少用互不相同的 $j$ 个数，然后用背包把不同的第二种形式拼在一起直到刚好覆盖 $n$ 个人就做完了。（注意每种分配方法可以用多次，只要编号不同即可，所以不要用 $01$ 背包。）

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 105;
#define ll long long
int n,m,k,f[N],h[N],mn[N];
ll c[N][N];
vector<int>gd = {1,2,3,4,6,12},dp[N];
vector<vector<int>>g[N];
ll num;
int cnt;
void dfs(int las,int dep,vector<int>&b){
	if(dep==k){
		g[num].push_back(b);
		//枚举，存的是去掉哪些组 
		return;
	}
	for(int i = las;i <= m-k+dep+1;++i){
		b[dep]=i;
		dfs(i+1,dep+1,b);
	}
}
void make(){
	vector<int>b(k);
	cnt=-1;
	//暴力求出每组d个数，总共m组，去掉其中k组的所有方案
	dfs(1,0,b);
}

int main(){
	c[0][0] = 1;
	for(int k = 1;k <= 50;++k){
		//初始化+预处理组合数 
		h[k]=f[k]=51;
		mn[k]=51*51;
		c[k][0] = 1;
		for(int i = 1;i <= k;++i){
			c[k][i] = c[k-1][i-1]+c[k-1][i];
		}
	}
	for(int d : gd){
		for(k = 1;k <= 50;++k){
			m=12/d+k;
			if(m*d>50)break;
			//num为组合数，也就是可以覆盖的人数 
			num = c[m][k];
			if(num>50)continue;
			//m*d即为集合数乘每个集合多少数，得到的是占用数字的数量 
			if(m*d<f[num]*h[num]){
				f[num]=m;
				h[num]=d;
				g[num].clear();
				make();
			}
		}
	}
	//无穷背包 
	for(int j = 1;j <= 50;++j){
		for(int i = j;i <= 50;++i){
			//mn[i]即为i个人至少需要几个数 
			if(f[j]*h[j]+mn[i-j]<mn[i]){
				//为防止数字不够用，所以要取最少几个数能覆盖i个人 
				mn[i]=f[j]*h[j]+mn[i-j];
				dp[i].clear();
				if(i-j)dp[i]=dp[i-j];
				dp[i].push_back(j);
			}
		}
	}
	cin >> n;
  //容易发现n=1时无合法方案，要特判
	if(n==1){
		for(int i = 0;i < 12;++i)printf("%d ",i);
		return 0;
	}
	int tag = -1;
	//我下标从1开始所以这里要-1 
	for(auto now:dp[n]){
		for(auto p:g[now]){
			int cnt=0;
			for(int i = 0;i < f[now];++i){ 
				if(cnt<p.size()&&i+1==p[cnt]){
					++cnt;continue;
				}
				for(int j = 1;j <= h[now];++j)printf("%d ",i*h[now]+j+tag);
			}
			printf("\n");
		}
		tag+=f[now]*h[now];
		//每个独立集包含数字互不相同，直接从小到大使用即可 
	}
	return 0;
}
```
