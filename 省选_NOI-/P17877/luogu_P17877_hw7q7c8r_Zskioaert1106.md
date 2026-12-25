题目传送门：[P17877 糖葫芦 / tanghulu](https://www.luogu.com.cn/problem/P17877)

大脑没开机，被同学疯狂嘲讽？？？

### 题目分析

感性地研究一个贪心策略，我们有**合并尽可能合大锅、浸糖尽可能浸小锅**（且只在无锅可用的时候才合并）。

证明：前者能使这锅更能用，等糖量我们希望最大锅尽量大；后者使没那么能用的被用了，显然不劣。

由此我们升序维护锅的序列，依次遍历浸糖序列，可以二分找到第一个能浸的位置，从这里开始往后浸。

发现对许多同样的糖葫芦浸糖会使序列许多位置变成 $b_i-1$，因此将其刻画成一个连续段推平操作，使用 `map` 维护。

***

补个策略一相对严谨的证明。

考虑我们有四个锅 $a_1 < a_2 < a_3 < a_4 < b_i$。如果不合并 $a_3+a_4$ 而是合并 $a_1+a_2$ 会怎样？

在 $a_1+a_2>b_i>a_4$ 的框架下进行，考虑一个有代表性的 $b_{i+1}=a_3$，则选 $a_1+a_2$ 的自由量为 $(a_4-a_3)+(a_1+a_2-a_3)$，选 $a_3+a_4$ 的自由量为 $(a_3+a_4-a_3)$。

移项，如果前者更优就会得到 $a_1+a_2>2a_3$。

### 代码实现

实现细节较多，若 $c_i$ 没到 $0$ 则重复流程：

- 用 `map.lower_bound` 找到第一个 $\geqslant b_i$ 的位置。

- 若不存在这样的位置，则：

- - 若最大的一个连续段 $cnt$ 不止一个，则将其 $cnt$ 减 $2$，添加合并后的段；
 
  - 否则将最大的连续段（单点）与次大的连续段挑出的 $1$ 个合并，添加合并后的段（若没有次大的连续段，无解）；
 
  - 若参与合并的段长有 $\leqslant k$ 的，无解。
 
- 计算以该连续段的大小，一个锅能用几次（才变成 $b_i-1$），由此计算该连续段会不会用完：

- - 若用完，将连续段删除，将大小 $b_i-1$ 的连续段增加；
 
  - 若用不完，分为变成 $b_i-1$ 和没减到 $b_i-1$ 两类，其中第二类至多一个。

注意到合并次数、增加段数都是 $O(n)$ 的，所以总时间复杂度是 $O(n \log n)$ 的。同学咋被卡飞了。

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=100005;
int id,T,n,m;
long long k,a[N],b[N],c[N];
int solve(){
	int cnt=0;
	map<long long,int>mp;
	for(int i=1;i<=n;i++)mp[a[i]]++;
	for(int i=1;i<=m;i++){
		while(c[i]){
			auto it=mp.lower_bound(b[i]);
			while(it==mp.end()){
				it--;
				if((*it).second>1){
					if((*it).first<=k)return -1;
					long long x=(*it).first*2-k;
					if(!----(*it).second)mp.erase(it);
					mp[x]++;
				}
				else{
					if(it==mp.begin())return -1;
					long long x=(*it).first;
					it--;
					if((*it).first<=k)return -1;
					x+=(*it).first-k;
					if(!--(*it).second)mp.erase(it++);
					else it++;
					if(!--(*it).second)mp.erase(it);
					mp[x]++;
				}
				cnt++;
				it=mp.lower_bound(b[i]);
			}
			long long d=((*it).first-b[i]+1);
			if((*it).second<=c[i]/d){
				mp[b[i]-1]+=(*it).second;
				c[i]-=(*it).second*d;
				mp.erase(it);
			}
			else{
				if(c[i]/d)mp[b[i]-1]+=c[i]/d,(*it).second-=c[i]/d;
				if(c[i]%d)mp[(*it).first-c[i]%d]++,(*it).second--;
				if(!(*it).second)mp.erase(it);
				c[i]=0;
			}
		}
	}
	return cnt;
}
```

[AC 记录](https://www.luogu.com.cn/record/309793707)。
