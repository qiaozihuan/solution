[题目传送门](https://www.luogu.com.cn/problem/P14538)
### 思路
我们发现我们可以用 $O(v)$ 的次数查询出一个区间内的元素个数 $v$ 为值域。

然后我们就可分讨：

我们先将区间分为两部分：$l,r$，定义 $len(a)$ 为 $a$ 的长度，$calc(a)$ 为 $a$ 的个数。

- 若 $calc(l)=len(l)-1$ 则重复元素一定在 $l$ 中，递归查找即可。
- 若 $calc(l)=len(l)$ 则有两种情况
- 第一种，$calc(r)=calc(r)-1$，重复元素在 $r$ 中，但我们这要用 $O(calc(r+l)-calc(l))$ 的次数。
- 第二种，$calc(r)=calc(r)$，重复元素在 $l$ 中，且我们很易获得，我们要用 $O(calc(r+l)-calc(l))$ 的次数。

所以对于大的分割点我们取 $0.61$，小的我们我们按 $0.5$ 走，复杂度是 $O(v)=160+62+14+15+3+4=258$。

此题结。

### 代码
```cpp
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
using pii=pair<int,int>;
using pll=pair<long long,long long>;
using ll=long long;
using ull=unsigned long long;
using ld=long double;
using i128=__int128;
#define fi first
#define se second
bool chiedi(vector<int> S,int x);
vector<int>pos,num,cur,npos;
int delibera(int N){
	int L=0,R=N,ans=-1;
	pos.clear();
	num.clear();
	cur.clear();
	npos.clear();
	for(int i=0;i<N;i++)num.push_back(i);
	while(R-L+1>2){
		int len=R-L+1;
		int mid=L+len*0.61;
		if(len<=10)mid=L+len/2;
		pos.clear();
		cur.clear();
		for(int i=L;i<=mid;i++)pos.push_back(i);
		for(auto v:num){
			if(chiedi(pos,v))cur.push_back(v);
		}
		if((int)cur.size()<mid-L+1){
			R=mid;
			num.swap(cur);
		}else{
			npos.clear();
			for(int i=mid+1;i<=R;i++)npos.push_back(i);
			for(auto v:cur){
				if(chiedi(npos,v))return v;
			}
			vector<char>vis(N);
			for(auto v:cur)vis[v]=1;
			vector<int>ncur;
			for(auto v:num){
				if(!vis[v])ncur.push_back(v);
			}
			num.swap(ncur);
			L=mid+1;
		}
	}
	return num[0];
}
```
