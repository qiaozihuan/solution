考虑分治：每次处理一个数值区间 $[l, r]$，且已知其中当前待定位的数值集合恰好为 $e$。当 $l = r$ 时递归结束。

具体步骤如下：
1. 取区间中点 $mid = \lfloor \frac{l + r}{2} \rfloor$。
2. 每次从还没确定在哪侧的集合中随机选择两个数 $x, y$，构造如下序列进行询问：
   - 位置 $1$ 到 $mid$ 填充 $x$
   - 位置 $mid+1$ 到 $n$ 填充 $y$
   - 因为确定了 $x,y$ 是在 $[l,r]$ 中出现的，所以 $[1,l),(r,n]$ 不会对询问的答案产生影响。
3. 根据询问结果的三种情况进行分析：
   - 若返回 $2$ 或 $0$：可以确定 $x$ 和 $y$ 在 $mid$ 两侧的具体分布，一次性确定两个数的位置。
   - 若返回 $1$：可知 $x$ 和 $y$ 位于 $mid$ 的同一侧，但不知道具体是哪一侧。此时将它们的等价类合并，后续再一起确定。
   - 不可能返回 $2$ 以上的答案，因为询问序列的元素种类只有 $2$ 种，而题目的序列是排列，一个数只会匹配一次。

**询问次数分析**

考虑两个数有 $50\%$ 的概率出现在同一边，也就是说每次询问操作有 $50\%$ 的概率减少一个数，$50\%$ 的概率减少两个数，期望减少 $\frac{3}{2}$ 个数。将问题划分为两个子问题的期望询问次数为 $\frac{2|e|}{3}$。所有子问题的区间长度总和为 $O(n \log n)$，因此总期望询问次数约为：
$$
\frac{2}{3}n \log n \approx \frac{2 \times 1000 \times \log_2 1000}{3} \approx 6644
$$

考虑到 $l = r$ 时无需询问，且一段内只需要确定除一个等价类的其他元素关于 $mid$ 的位置，就可以确定这个等价类关于 $mid$ 的位置，实际次数可减少约 $600$ 次，剩余约 $6044$ 次。本地测试 $20$ 次结果显示，询问次数在 $6100$ 左右波动，最大值不超过 $6150$，在题目限制内可以通过。

代码实现不是本题难点，在此不过多阐述。
::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define in cin
#define out cout
int ans[1003];
mt19937 rd(time(0));
vector<int>s[1003];//等价类，存储和此项在同侧的数有哪些
int n;
void solve(int l,int r,vector<int>e){// 已经确定了 [l,r] 区间内的数的集合是 e，目的：通过分治确定 [l,r] 中每个元素具体是多少。
	if(l==r){
		ans[l]=e[0];
		return;
	}
	int mid=l+r>>1;
	for(auto i:e)s[i].clear(),s[i].push_back(i);
	for(int i=1;i<e.size();i++)
		swap(e[i],e[rd()%e.size()]);//完美洗牌，方便之后随机取 x,y。
	vector<int>L,R;int ll=0,rr=e.size()-1;
	//L,R：接下来的左边和右边的数集
	//双指针一直取最后一个和第一个，因为序列已经完美洗牌了
	for(;ll<rr;){
		out<<"0 ";
		for(int i=1;i<=mid;i++)out<<e[ll]<<" ";
		for(int i=mid+1;i<=n;i++)out<<e[rr]<<" \n"[i==n];
		cout.flush();
		int x;in>>x;
		assert(x<=2);
		if(x==2){//则e[ll]在左边，e[rr]在右边
			for(auto i:s[e[ll]])L.push_back(i);
			for(auto i:s[e[rr]])R.push_back(i);
			ll++,rr--;
		}else if(x==0){//则e[ll]在右边，e[rr]在左边
			for(auto i:s[e[ll]])R.push_back(i);
			for(auto i:s[e[rr]])L.push_back(i);
			ll++,rr--;
		}else if(rd()&1){//随机哪个合并到哪个，不加无所谓，因为数据范围小。
			for(auto i:s[e[ll]])s[e[rr]].push_back(i);
			ll++;
		}else{//同上
			for(auto i:s[e[rr]])s[e[ll]].push_back(i);
			rr--;
		}
	}
	if(ll==rr){//小优化：还有一个没确定，直接知道该家在哪边了
		if(L.size()!=mid-l+1)
			for(auto i:s[e[ll]])L.push_back(i);
		else for(auto i:s[e[ll]])R.push_back(i);
	}
	solve(l,mid,L);
	solve(mid+1,r,R);
}
signed main() {
	in>>n;
	vector<int>e;
	for(int i=1;i<=n;i++)e.push_back(i);
	solve(1,n,e);
	out<<"1 ";
	for(int i=1;i<=n;i++){
		out<<ans[i]<<" \n"[i==n];
	}
	cout.flush();
	return 0;
}
```
::::

[提交记录](https://www.luogu.com.cn/record/240677165)

::::info[AI 使用说明]
本文在写作完成后使用 DeepSeek-R1 进行了润色，并经过复查，[原稿在此](https://www.luogu.com.cn/paste/nhub46wm)。
::::

upd 26/9/23 因为专项赛做到了这题进行了一些细节的修缮
